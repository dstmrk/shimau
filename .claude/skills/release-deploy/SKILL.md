---
name: release-deploy
description: Use when changing how shimau is built, shipped or self-hosted — the Dockerfile, the CI and publish workflow in .github/workflows/ci.yml, the pinned Docker CLI and Compose plugin versions, multi-architecture builds, the example compose.yaml, or the environment variables an operator sets. Covers why the Rust build cross-compiles while the runtime stage uses QEMU, how images are tagged on GHCR, the identical-path deployment requirement, and why the container runs as root.
---

# release-deploy — one image, two architectures

## What ships

`ghcr.io/dstmrk/shimau`, linux/amd64 and linux/arm64, containing the Rust
binary, the built React assets, and a **pinned** Docker CLI and Compose
plugin. Pinning is deliberate: an image whose job is managing Compose projects
should not silently change Compose version on a rebuild (spec §9.2). Bumping
`DOCKER_CLI_VERSION` / `DOCKER_COMPOSE_VERSION` in the Dockerfile is a
reviewed change.

To find the current package versions:

```bash
curl -s https://download.docker.com/linux/debian/dists/trixie/stable/binary-amd64/Packages \
  | grep -E '^(Package|Version):' | paste - - \
  | grep -E 'docker-ce-cli|docker-compose-plugin' | tail -4
```

Check `binary-arm64` too — both architectures must have the same version, or
the arm64 build fails on an exact-version pin. The suite in that URL has to
match the Dockerfile's base, and the package version string carries it
(`…-1~debian.13~trixie`), so a base bump and a version bump are the same edit.

## The image says which commit it is

CI passes `BUILD_SHA` as a build argument; the Dockerfile turns it into
`SHIMAU_BUILD_SHA`, and `Config` reads it so the startup line carries
`commit=…`. It is the only variable in `config.rs` an operator never sets, and
the only way to tell two `:latest` pulls apart in a support thread. A binary
built outside the image logs `commit=unknown`, which is the honest answer.

## Two versions that must not drift apart

**The Node major in the Dockerfile and in `.github/workflows/ci.yml` are the
same number.** CI lints, type-checks and tests the frontend on one Node; the
image builds the shipped bundle with another. Let those diverge and the suite
is green on a runtime nobody ships. Dependabot bumps the Dockerfile (docker
ecosystem) without touching the workflow pin, so this pair needs a human on
every Node bump.

**Never cancel a run on main.** `cancel-in-progress` is scoped to
`github.ref != 'refs/heads/main'`. Every push to main shares
`refs/heads/main`, so a blanket cancel lets a quick series of merges kill each
other's run. That is not theoretical: five Dependabot PRs merged a minute
apart cancelled the build in flight. Main no longer publishes, but the `image`
job is the only thing that proves a merged commit builds and starts, so
cancelling it leaves a commit nobody ever built — and the next merge tests its
own tree, not that one. Superseded pull-request pushes are still cancelled,
which is where the saving actually is.

## The base: Debian stable, and all three stages together

The frontend builder, the backend builder and the runtime are all Debian 13
(trixie). Two rules:

- **Track Debian stable, not oldstable.** The MVP shipped on bookworm, which
  was already oldstable by then. Nothing was broken — Trivy scanned the Debian
  layer clean — but a base one release behind gets security updates on
  narrower terms, and the gap only widens. Check `deb.debian.org/debian/dists/stable/Release`
  for the current codename when this comes up again.
- **Bump the three stages together.** The binary links against the builder's
  glibc and runs against the runtime's. Move the builder forward alone and the
  container dies at startup with `GLIBC_2.xx not found`; bookworm shipped
  glibc 2.36, trixie ships 2.41. Moving the runtime forward alone happens to
  work, which is worse — it hides the mistake until the next bump.

Alpine was considered and rejected: `rusqlite` compiles SQLite from C, and a
musl cross sysroot for aarch64 is not in the Debian archive, so it would add a
third-party toolchain to the build. It would not have removed a single Trivy
finding either — those live in Docker's own Go binaries, identical on any base.

## Why the build is shaped the way it is

The frontend and backend stages run on `$BUILDPLATFORM` and cross-compile.
Emulating a Rust build under QEMU for arm64 costs tens of minutes; cross-
compiling costs a linker and a cross libc.

`rusqlite` compiles SQLite from source, so the arm64 build needs
`gcc-aarch64-linux-gnu` **and** `libc6-dev-arm64-cross` — a linker alone is not
enough. This is why the targets are `-gnu` and the runtime is `debian-slim`
rather than musl and Alpine: a musl cross sysroot for aarch64 is not in the
Debian archive.

The runtime stage does run under QEMU, because `apt-get install` has to execute
target binaries. That is one apt transaction, not a compiler.

The dependency layer is built against a stub `main.rs`/`lib.rs` first, then the
real sources are copied and `touch`ed — cargo's mtime cache would otherwise
consider the stub build current.

## Tags

**Only a version tag publishes.** The job is gated on
`startsWith(github.ref, 'refs/tags/v')`, and still runs after the checks and
the image smoke test have passed.

| trigger           | tags                     |
| ----------------- | ------------------------ |
| pull request      | nothing                  |
| push to `main`    | nothing                  |
| tag `vX.Y.Z`      | `X.Y.Z`, `X.Y`, `latest` |
| tag `vX.Y.Z-rc.N` | `X.Y.Z-rc.N`             |

`latest` comes from `flavor: latest=auto`: the metadata action moves it onto a
semver tag and leaves it where it is for a prerelease. `{{major}}.{{minor}}`
degrades to the full version on a prerelease as well, so `v1.3.0-rc.1`
publishes exactly one tag and never claims to be `1.3`. Cutting a release is a
commit bumping `version` in `backend/Cargo.toml`, then a `vX.Y.Z` tag on it.

Why not on every merge: shimau is pulled by hand into other people's homelabs.
A `latest` that moves on every merge — five Dependabot PRs in a minute, a
refactor half landed — reaches them, and it makes "which version are you
running?" unanswerable. Tag-only publishing also makes a release atomic: a tag
whose build fails has published nothing, so recovery is delete the tag, fix,
tag again.

The price is that **arm64 is only built at release time**, since the `image`
job is amd64 by design. A cross-compile or QEMU apt breakage lands on main
unnoticed and surfaces on the tag. That is the accepted trade: validating
arm64 on every merge means running the expensive half of the publish on every
merge, which is the cost being removed, and a failed tag build ships nothing.
So when a change touches the Dockerfile — a base bump, a new apt package, a
Dependabot docker PR — build arm64 by hand before merging:

```bash
docker buildx build --platform linux/arm64 .
```

## Trivy flags a patch that is already published

If the scan lists Debian packages (`libssl3t64`, `libpcre2-8-0`, ...) with a
"fixed version" the image does not have, and the Dockerfile already runs
`apt-get upgrade`, the cause is the layer cache, not the code: the `RUN` text
never changes, so `cache-from: type=gha` serves the layer built before the
patch existed. Every PR goes red at once, Dependabot's included, whatever it
touches. Both `build-push-action` steps in `ci.yml` set
`no-cache-filters: runtime` so that stage's apt layer is rebuilt each run.
Do not fix this by editing a Dockerfile comment or by pushing to the
Dependabot branches; the next patch brings it back.

## Accepted vulnerabilities

`.trivyignore.yaml` carries the findings the image ships with, each scoped to
the binary it was found in, with a reason and an `expired_at`.

`audit-ci.json` is the npm counterpart, read by the weekly
`.github/workflows/scheduled-audit.yml`. Same contract: an allowlist entry
carries `notes` and an `expiry`, and audit-ci fails again once the date
passes. Allowlist by advisory ID, not by `ID|path`: audit-ci rebuilds the
path from npm's `via` graph and the same lockfile yields different paths from
one run to the next, so a path-scoped entry goes red at random. Run
`npm audit fix --dry-run` first — its "fix" for a transitive advisory is often
a semver-major downgrade of the parent (`shadcn` 4.x → 1.0.0), which is not a
fix.

When Dependabot reports it cannot update because a parent's range caps the
child below the fix, prefer a parent-scoped entry in the `overrides` of
`frontend/package.json` to an allowlist entry. The first one closed
minimatch's globParts advisory (fixed in 11.0.1) while `shadcn` still pinned
`ts-morph ^26`, whose `@ts-morph/common` asked for `minimatch ^10`; remove it
once `shadcn` depends on `ts-morph` 28 or later. Before committing an override,
run `shadcn add` on a scratch copy of `frontend/` to confirm the CLI still
works with the bumped major. Regenerate the lockfile with npm 11 (`npx
npm@11 install`), the version the `node:26` build image ships: npm 10 strips
the `libc` fields from every platform-specific package, so the diff fills with
unrelated noise.

It was empty at v1.0.0, and that is the goal state. It is not always
reachable: the CLI and the Compose plugin ship on separate schedules, so a Go
stdlib patch can land in `docker-ce-cli` weeks before the plugin. In October
2026 CLI 29.9.0 (go1.26.9) cleared its findings while the newest plugin, 5.6.0,
was still go1.26.8 with `x/net` 0.58.0; the plugin's rows were suppressed with
an expiry and the CLI's were not. Bump the CLI even when the plugin cannot move,
and suppress only the binary that has no fix. A week later CVE-2026-111943
(stdlib, fixed in go1.26.10) turned every PR red at once, Dependabot's
included, with both binaries affected; CLI 29.9.2 and Compose 5.6.1 were
already published and both were go1.26.10, so the pin bump cleared it and
three of the four suppressions went with it. In December 2026
CVE-2026-116591 (`klauspost/compress` zstd DoS, fixed in 1.20.2) did the same
to four Dependabot PRs at once: Compose 5.7.0 vendored 1.20.0, and 5.8.1,
published days earlier, vendored 1.20.5 — the pin bump was the whole fix. A
red image job on a Dependabot PR that touched no image input is a new CVE
against the pins, not the bump; fix it once on its own branch, then update the
Dependabot branches onto it. The Debian layer scans
clean; everything that ever lived in this file was in a Go binary Docker built.

**Check the pins before writing a suppression.** This is the rule the file was
missing. It held twelve entries whose statements said the pinned versions were
already the newest published — and by v1.0.0 that had quietly stopped being
true. Bumping the Compose plugin 5.5.0 → 5.5.1 and the CLI 29.7.2 → 29.8.0
retired all twelve at once. None had been exploitable; all twelve were
avoidable. A suppression argues the vulnerable code is unreachable and asks a
human to re-read that argument on a date. A pin bump deletes the code.

Nothing watches those pins for you. Dependabot's docker ecosystem tracks base
images, not apt version pins, so a newer `docker-ce-cli` or
`docker-compose-plugin` can sit published for weeks unnoticed. On any Trivy
finding, first:

```bash
# published for both architectures — they must match, or the exact-version
# pin fails the arm64 build
for arch in amd64 arm64; do
  curl -fsSL "https://download.docker.com/linux/debian/dists/trixie/stable/binary-$arch/Packages.gz" \
    | gunzip | grep -E '^(Package|Version):' | paste - - \
    | grep -E 'docker-ce-cli|docker-compose-plugin' | tail -4
done
```

Then confirm the candidate actually carries the fix, by reading the binary
rather than the release notes. Go binaries embed their module list:

```bash
strings docker-compose | grep -oE 'google\.golang\.org/grpc@v[0-9.]*'   # → v1.83.2
strings docker | grep -oE '^go1\.[0-9]+(\.[0-9]+)?$' | sort -V | tail -1 # → go1.26.8
```

`go version -m` looks like the right tool and is not: a toolchain older than
the binary's cannot read its modinfo, and the docker CLI returns no `dep`
lines at all. `strings` works on both.

The Trivy table names the component it attributes a finding to, and that is
not always what the CVE title suggests: the CLI's `x/net` CVEs are reported
against `stdlib`, keyed on the toolchain version, so a Go bump clears them.
`TRIVY_SHOW_SUPPRESSED` is set on the step, so a run's log lists exactly which
entries still match — the cheapest way to find a stale one is to read the last
green scan.

Three rules for entries that are genuinely unavoidable:

- **Scope every entry to a path.** A CVE ignored globally is a CVE that stops
  failing the build when it appears in *our* code. `paths:` is what keeps the
  gate meaningful.
- **`expired_at` is the review, and nothing else is.** When an entry lapses,
  CI goes red and someone reads it again.
- **Never extend a date without re-reading the finding.** The statement has to
  survive being read by someone who did not write it.

`TRIVY_SHOW_SUPPRESSED` is set on the step, so accepted findings still print
in the job log instead of vanishing.

## The image job is the gate

`.github/workflows/ci.yml` builds amd64, starts the container against a real
Docker socket and a throwaway stacks directory, and asserts: the health probe
answers, `docker compose version` works *inside* the image, `/api/stacks` is
401 without a session, and the demo stack is discovered after login. Then
Trivy scans it. Only then does the multi-arch build run.

If you change the Dockerfile, that job is what tells you whether it works.

## Dependabot PRs and the up-to-date rule

The `protect-main` ruleset requires branches to be up to date, so every merged
PR forces a branch update and a full CI re-run on each sibling still open. The
merge queue would remove that cost, but GitHub offers it only on
organisation-owned repositories, and this one belongs to a personal account:
do not add a `merge_group` trigger to `ci.yml`, because nothing would ever send
it. The lever is the number of PRs: every ecosystem in `.github/dependabot.yml`
groups its updates.

## The operator never edits compose.yaml

`compose.yaml` reads every value from `.env` beside it, and the README's quick
start is four commands: `curl` both files from `main`, fill in two lines,
`up -d`. The point is not brevity — it is that the file most likely to be
mistyped is the one nobody types.

`SHIMAU_STACKS_DIR` in particular is written **once** and used **twice**, for
the container's environment and for the bind mount:

```yaml
environment:
  SHIMAU_STACKS_DIR: ${SHIMAU_STACKS_DIR:?set SHIMAU_STACKS_DIR in .env}
volumes:
  - ${SHIMAU_STACKS_DIR:?}:${SHIMAU_STACKS_DIR:?}
```

Two literals can drift apart and produce a subtly broken install (see the
identical-path requirement below); one variable cannot. Verify a change here
with `docker compose config` — no daemon needed — and check that the mount's
`source` and `target` come out equal, and that removing the variable fails
with a message naming it.

Keep the required set small. Every value the quick start asks for is a value
someone can get wrong.

## The identical-path requirement

`SHIMAU_STACKS_DIR` must be the same path inside and outside the container.
Compose files use relative bind mounts, and the **host** daemon resolves them
against the host filesystem: mounting `/home/user/docker-apps` at `/stacks`
would make every `./data:/data` in every managed stack point somewhere that
does not exist. This is a hard deployment requirement (spec §6.3), not a
convention, and `compose.yaml` says so at the mount.

shimau's own Compose project must live **outside** the managed stacks
directory, or it discovers and manages itself.

## Why the container runs as root

It needs the host Docker socket, whose group id differs per host. Root inside a
container holding that socket is already root-equivalent on the host, so
dropping to an unprivileged user buys nothing while breaking the socket
permissions on most installs. The mitigation that does work is the one shimau
implements: a small, closed set of operations (spec §7.2).
