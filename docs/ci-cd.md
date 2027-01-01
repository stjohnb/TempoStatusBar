# CI/CD

**Depth: Reference.** Read this when changing a Forgejo Actions workflow,
code signing/notarization, S3 release storage, or the shared self-hosted
runner setup. For app architecture, read [OVERVIEW.md](OVERVIEW.md); for
Linux-specific release steps, read [linux.md](linux.md#releases).

Product requirements: [product/distribution.md](product/distribution.md)

## Workflow Files

The canonical repo is `git.home.bstjohn.net/St-John-Software/TempoStatusBar`
on Forgejo, and all workflows live in `.forgejo/workflows/`. Six workflows
cover the full development lifecycle: `pr-verification.yml`,
`main-verification.yml`, `linux-ci.yml`, `linux-release.yml`,
`release-tag.yml` and `pr-cleanup.yml`.

`.github/` holds only the `setup-nix` and `trivy-scan` composite actions, which Forgejo workflows reference by path.

### Linting workflows locally

`nix develop .#lint --command actionlint` lints the workflows; no CI job runs
it. The flake's Linux-only `lint` devShell provides `shellcheck` and an
`actionlint` wrapper that, called with no arguments, lints every
`.forgejo/workflows/*.yml`/`*.yaml` (pass file paths to lint only those), always
with `-config-file .forgejo/actionlint.yaml`. That config declares the runner
labels and ignores the Forgejo-specific false positives (full-URL `uses:`,
`enable-openid-connect`) and shellcheck `info`-level notes; actionlint itself
only auto-discovers `.github/workflows`.

### Common Settings (all workflows)

- **Runners:** Self-hosted `[host, macos, tempo]` for build/test/quality jobs; `[container, linux]` for security scans, documentation checks, Linux CI/release, PR cleanup and the release dispatcher. `host` and `container` are the two runner families (host-mode Macs vs. in-cluster Linux containers) and share no label; jobs never use `self-hosted` or `beefy`. The label families and how to choose labels are documented canonically in fleet-infra's [docs/runner-labels.md](https://git.home.bstjohn.net/St-John-Software/fleet-infra/src/branch/main/docs/runner-labels.md). The `tempo` label pins these jobs to the Mac that does **not** run the real TempoStatusBarApp: signing jobs put a temp keychain into the runner user's keychain search list, and on a Mac where the real app is polling, that triggers keychain-unlock dialogs in the user's session. Signing no longer changes the default keychain (#234), but the `tempo` pin stays as defence in depth. Machine-level documentation for the two shared Macs — inventory, runner-label semantics, registration and Xcode-install runbooks — is centralised in the nixos-config repo: [docs/macos-runners.md](https://git.home.bstjohn.net/St-John-Software/nixos-config/src/branch/main/docs/macos-runners.md).
- **Xcode:** every macOS job starts with a shared `Select Xcode` step that finds the newest non-beta Xcode under `/Applications` and exports a **job-scoped `DEVELOPER_DIR`**. It deliberately does *not* use `maxim-lobanov/setup-xcode` or `xcode-select`: those change the machine-global active Xcode via `sudo`, and the two Macs are shared with namey and bonkus CI (which use the same step). No job may mutate machine-global state.
- **Nix on the Mac:** `swiftlint` and `aws` come from the flake's darwin-only `macos-tools` package (a `symlinkJoin`, pinned by `flake.lock`; built from the `nixpkgs-darwin` input on `nixpkgs-26.05-darwin` because nixos-unstable dropped x86_64-darwin and the Mac runner is Intel (both shared Macs are)), run per command as `nix shell "$GITHUB_WORKSPACE#macos-tools" --command …` after `setup-nix` (not `nix develop`, which falls back to macOS bash 3.2 because the flake's `nixpkgs` input has no x86_64-darwin). `xcodebuild` and signing stay outside nix, and the package carries no cc-stdenv hooks so it never overrides the job's `DEVELOPER_DIR`. Other HTTP work on the Mac uses `/usr/bin/curl`, and JSON work uses the Xcode CLT `/usr/bin/python3`.
- **Remote actions:** every `uses:` is a full URL pinned to a commit SHA — `https://github.com/actions/checkout@<sha>  # v7.0.1`, `https://github.com/aws-actions/configure-aws-credentials@<sha>  # vX.Y.Z` — plus `https://code.forgejo.org/forgejo/upload-artifact@<sha>  # v5` (upstream `actions/upload-artifact` v4+ does not work on Forgejo). `./.github/actions/setup-nix` and `./.github/actions/trivy-scan` are referenced by path.
- **No `gh` in CI:** release creation, tag checks, release-body edits and PR comments call the Forgejo API (`${{ github.api_url }}`) with `curl` and `${{ github.token }}`. On Linux, `curl`/`jq` come from the flake `ci` devShell; on the Mac, `/usr/bin/curl` makes the calls and `/usr/bin/python3` only builds and parses JSON (see [PR Build Comment](#pr-build-comment) for why). Forgejo's PR comment endpoint is `/issues/{index}/comments`, so commenting jobs hold `issues: write` as well as `pull-requests: write`.
- **Concurrency:** PR and main workflows use `cancel-in-progress: true` to cancel redundant runs; the release workflow uses `cancel-in-progress: false` to avoid interrupting in-flight release builds
- **DMG storage — S3 via OIDC (#177):** built DMGs are stored in the `tempo-statusbar-releases` S3 bucket (job env `S3_BUCKET`/`S3_REGION`/`DOWNLOAD_BASE`), not as release assets. Jobs authenticate with Forgejo's OIDC issuer (`https://www.bstjohn.net/forgejo-oidc`): Forgejo only mints an ID token for a job that sets `enable-openid-connect: true`, so each S3 job carries that plus `permissions: id-token: write`, then `aws-actions/configure-aws-credentials` (SHA-pinned) assumes an IAM role whose ARN is hard-coded in the workflow — `ci-tempo-statusbar-pr` for PR uploads and cleanup, `ci-tempo-statusbar-release` for release uploads; no static AWS credentials are stored. Fork PRs skip all AWS steps (Forgejo fork PRs get no secrets or OIDC token). Stable releases land at `releases/TempoStatusBarApp-<version>.dmg` (plus a `TempoStatusBarApp-latest.dmg` copy); PR builds at `pr/<N>/TempoStatusBarApp-<version>.dmg`. Both prefixes are public-read over HTTPS. The bucket and roles are described in [S3 bucket and AWS roles](#s3-bucket-and-aws-roles).

---

## `pr-verification.yml` — PR Verification

**Trigger:** `pull_request` targeting `main` (`paths-ignore`: `docs/**`, `**/*.md`, `linux/**`)

**Jobs:**

### `build-and-test`

Permissions: `contents: read`, `pull-requests: write`, `issues: write`, `id-token: write`; `enable-openid-connect: true`

Steps:
1. Checkout + `setup-nix` + Xcode setup
2. Generate version string: `<latest-tag>-pr-<PR number>-<short SHA>` (stored as step output `steps.version.outputs.version`)
3. **Import signing certificate** (see [Code Signing](#code-signing) below)
4. Debug build (`xcodebuild … -configuration Debug`)
5. Release build (`xcodebuild … -configuration Release`)
6. Unit tests via `./run_tests.sh`, with `TEST_RUNNER_TEMPO_SKIP_KEYCHAIN_TESTS: "1"` set on the step (see [Key Design Decisions](#key-design-decisions)) — uploads `test-results.xcresult` as an artifact via `forgejo/upload-artifact` (SHA-pinned, v5) (3-day retention, `continue-on-error: true` in both PR and main workflows so an artifact-store failure cannot fail the build)
7. Archive (`xcodebuild … archive -archivePath ./build/TempoStatusBarApp.xcarchive`)
8. Verify `.app` bundle structure
9. **Verify code signature** — confirms `Authority=Developer ID Application:` is present
10. Create DMG with `hdiutil create`
11. **Sign and notarize DMG** (skipped on fork PRs) — sign the DMG with the Developer ID identity, submit via `xcrun notarytool`, staple, and re-verify with `spctl --assess`
12. **Upload DMG to S3** (skipped on fork PRs) — assume the OIDC role via `aws-actions/configure-aws-credentials`, then `aws s3 cp` (through the `#macos-tools` package) to `s3://<bucket>/pr/<N>/TempoStatusBarApp-<version>.dmg`
13. **Post or update PR comment** with the S3 download link (see below)
14. **Clean up signing keychain + notarization key** (post-run step)

### `code-quality`

Permissions: default (`contents: read`)

Steps: Checkout + `setup-nix` + Xcode setup + `swiftlint lint --reporter github-actions-logging` run via `nix shell` on the flake `macos-tools` package (with the job's `DEVELOPER_DIR` passed through)

### `security-scan`

Runs on `[container, linux]`. Steps: Checkout + `setup-nix` + the Trivy pair described under [Trivy gating](#trivy-gating).

**Doc-only skip:** The workflow trigger uses `paths-ignore: ['docs/**', '**/*.md']`, so PRs that change only documentation files do not trigger the workflow at all — the build, lint, and scan jobs simply do not run. Branch protection on `main` must require the workflow name ("PR Verification") rather than individual job names; if individual job names are listed as required checks, doc-only PRs will be blocked in "Expected" state because those checks never report.

**Renovate PRs** are same-repo branches and run with the normal repo secrets, so they get the same signed, notarized build as any other same-repo PR.

---

## PR Build Comment

After the DMG is uploaded to S3, a step posts (or updates) a comment on the PR. This only runs for non-fork PRs (`github.event.pull_request.head.repo.full_name == github.repository`) because fork PRs get no write token (nor OIDC access for the upload).

**Implementation:** a `/usr/bin/python3` heredoc (no nix or `jq` on the Mac) builds and parses the JSON, but every HTTP call goes through `/usr/bin/curl` (the system python3 speaks TLS 1.2 only and Traefik is moving to a TLS 1.3 minimum); the token reaches curl via a `-K -` config on stdin, never argv. It fetches `GET $API_URL/repos/$REPO/issues/$PR/comments` once (Forgejo ignores `page`/`limit` on this endpoint and always returns every comment, so paging would loop forever), finds the comment whose body contains the marker, and PATCHes `/repos/$REPO/issues/comments/{id}` or POSTs a new comment. It matches on the marker rather than the author because Forgejo's API user object has no `type: "Bot"` field.

**Comment identity:** An HTML marker `<!-- pr-build-comment -->` is embedded in the comment body, so there is exactly one build comment per PR regardless of how many pushes are made.

**Download link:** The comment links to a deterministic S3 URL of the form `<DOWNLOAD_BASE>/pr/<N>/TempoStatusBarApp-<version>.dmg`. No API lookup is required because the prefix and filename are both known statically inside the workflow.

The step uses `continue-on-error: true` so a comment failure doesn't fail the build.

---

## `main-verification.yml` — Main Branch Verification

**Trigger:** Push to `main` (`paths-ignore`: `linux/**`, `flake.nix`, `flake.lock`), manual dispatch (`workflow_dispatch`)

**Jobs:**

| Job | Runner | Description |
|---|---|---|
| `main-build` | `[host, macos, tempo]` | Import signing cert → Release build + unit tests (real-keychain suite skipped, see below) + Archive + verify signature + DMG creation → clean up keychain |
| `security-check` | `[container, linux]` | Trivy filesystem scan (see [Trivy gating](#trivy-gating)) |
| `documentation-check` | `[container, linux]` | Warns (never fails) if `README.md` or `CONTRIBUTING.md` is missing |

### Trivy gating

There is no code-scanning upload on Forgejo, so the GitHub SARIF upload is
gone. `pr-verification.yml`, `main-verification.yml`, `release-tag.yml`,
`linux-ci.yml` and `linux-release.yml` each run the same pair inside the flake's `security` devShell:

1. `trivy fs --scanners vuln --severity HIGH,CRITICAL --format table .` —
   prints HIGH and CRITICAL findings to the job log, never fails.
2. `trivy fs --scanners vuln --severity CRITICAL --ignore-unfixed --exit-code 1 .`
   — fails the job on any CRITICAL finding that has a fix available.

Before the pair, a "Download Trivy vulnerability DB" step fetches the DB with
`trivy fs --download-db-only` from `mirror.gcr.io`, then `ghcr.io`, then
`public.ecr.aws`, retrying 4 times (20/40/60/90 s backoff). If the DB still
cannot be fetched the job fails with an explicit "the scan did NOT run" error
rather than passing; both scans then run with `--skip-db-update`.

**Root cause of the run 104 failure:** `mirror.gcr.io` returned a transient
`BLOB_UNKNOWN`, and the `ghcr.io` fallback was dead by design — the Forgejo
runner exports `GITHUB_TOKEN`/`GITHUB_ACTOR`, Trivy's keychain presents them to
`ghcr.io`, and `ghcr.io` answers `DENIED: denied`. The Trivy steps blank both
variables. `production-infra`'s `scripts/image-scan.py` applies the same fix.

If the gate goes red, fix the dependency rather than loosening the gate.

---

## `linux-ci.yml` — Linux App CI

**Trigger:** `pull_request` targeting `main` and pushes to `main`, restricted by `paths` to `linux/**`, `flake.nix`, `flake.lock`, `.forgejo/workflows/linux-ci.yml`, `.github/actions/setup-nix/**` and `.github/actions/trivy-scan/**`

**Jobs:**

| Job | Runner | Description |
|---|---|---|
| `build-and-test` | `[container, linux]` | `cargo fmt --check` → `cargo clippy --locked --all-targets -- -D warnings` → `cargo test --locked` → `cargo build --release --locked` → the same build with `--no-default-features` (guards the static, GUI-less release) |
| `security-scan` | `[container, linux]` | Trivy scan from the repo root (see [Trivy gating](#trivy-gating)) |

Every step runs through `nix $NIX_FLAGS develop ..# --command …` from the
`linux/` working directory (`..#` selects the root flake). The toolchain is
repo-owned: it comes from the `flake.nix` devShell, never from the runner. The
`.github/actions/setup-nix` composite action puts the runner's Nix on `PATH` and
fails loudly if there is none; it is copied verbatim from `St-John-Software/claws`,
the org reference implementation. `timeout-minutes: 45` covers the first run,
which pulls the Rust toolchain closure into the nix store.

`main-verification.yml` lists `linux/**`, `flake.nix` and `flake.lock` in
`paths-ignore`, and `pr-verification.yml` lists `linux/**` only (the flake files
pin the Mac CI tools), so Rust-only changes never occupy the shared Macs; the
Trivy scan for them runs in `security-scan` above. `paths-ignore` only skips when *every* changed file matches, so a mixed
Swift + Rust change still runs the macOS jobs.

On `pull_request` runs against a same-repo branch, a final step posts (or
updates) a PR comment confirming the Rust checks and release build passed for
the head SHA, under a `<!-- pr-build-comment-linux -->` marker — separate from
`pr-verification.yml`'s `<!-- pr-build-comment -->` DMG marker, so a mixed
Swift + Rust PR gets one comment per platform instead of one clobbering the
other. The step runs `curl` + `jq` inside `nix develop ..#ci`. There is no
DMG-equivalent download link — Linux binaries are published per release rather
than per PR, so the comment reports build status and points at
`linux-release.yml`'s version gate. Fork PRs skip this step, and
`continue-on-error: true` keeps a comment failure from failing the build.

---

## `linux-release.yml` — Linux Release

**Trigger:** Push to `main` restricted by `paths` to `linux/**`, `flake.nix`, `flake.lock`, the workflow itself and the two composite actions; manual dispatch (`workflow_dispatch`)

**Jobs:**

| Job | Runner | Description |
|---|---|---|
| `release` | `[container, linux]` | Version gate → `nix build .#static` → static-linkage and version assertions → tarball + `.sha256` → Forgejo release `linux-vX.Y.Z` with both files attached as assets |

Every run step executes inside the flake's `ci` devShell via a job-level
`defaults.run.shell`, so `curl`/`jq` are available without wrapping each call.
`concurrency: linux-release` with `cancel-in-progress: false` — two rapid
merges must not cancel a run that has already created a tag.
`timeout-minutes: 90` covers the first `pkgsStatic` build, which compiles a
musl stdenv closure and `ring` from source; later runs hit the nix store.

**The gate is version-driven, not push-driven.** The first step resolves
`nix $NIX_FLAGS eval --raw .#static.version` — which reads `linux/Cargo.toml`,
the single source of truth — rejects anything that is not plain `X.Y.Z`, and
checks `GET $API_URL/repos/$REPO/tags/linux-vX.Y.Z` with
`curl -sS -o /dev/null -w '%{http_code}'`: `200` sets `release=false` with a
`::notice::`, `404` sets `release=true`, and any other status fails the job
loudly rather than being read as "tag absent". Every later step is
`if: steps.gate.outputs.release == 'true'`, so a `linux/**` merge without a
version bump is a green no-op.

A job that fails in about 0 s with no step run means the runner could not
start the job container (on 2026-10-07 this was a swept `forgejo-runner-nix`
image tag). It is not a workflow defect. Once the runners are healthy,
re-run with `workflow_dispatch` on `main`.

Two assertions run before anything is published: `readelf -l | grep -q INTERP`
fails the job if `.#static` produced a dynamically-linked binary, and
`tempo-statusbar --version` must equal the tag's version. Only `--version` is
run — clap prints and exits 0 without touching D-Bus, whereas running the
binary bare would start the tray and exit non-zero on a runner with no session
bus. `readelf` comes from `pkgs.binutils` in the repo's own devShell, invoked
via `nix develop .# --command`; the whole artifact is built through the repo
flake rather than a `rustup` step, so the binary users download and the binary
Nix builds come from one expression.

The tarball `tempo-statusbar-<version>-x86_64-linux.tar.gz` carries the binary
plus `linux/packaging/`'s `.desktop` entry, systemd user unit and `INSTALL.md`,
and is built reproducibly (`--sort=name --owner=0 --group=0 --numeric-owner
--mtime='@0'`). Publishing is three API calls: `POST /repos/$REPO/releases` with
`draft: true`, `tag_name`, `target_commitish: $GITHUB_SHA`, `name` equal to the
tag and the body from `release-notes.md` (`jq -Rs`), which creates no tag yet;
`POST /repos/$REPO/releases/{id}/assets?name=<file>` (`-F attachment=@<file>`)
for the tarball and the `.sha256`; then `PATCH /repos/$REPO/releases/{id}` with
`{"draft": false}`, which creates the tag and fires `release: published` only
once the assets exist. An `ERR` trap deletes the draft if any call fails, and
the step also deletes any stale draft for the same tag before creating one (a
cancelled run leaves a draft the tag-based gate cannot see). There is **no S3
upload**: unlike the macOS DMG, the Linux assets live on the Forgejo release,
which is what Claws' snapshot job copies to the public GitHub mirror.

The `linux-v*` tag namespace is deliberately separate from the macOS `v1.3.x`
line. On Forgejo, a release created through the API with the job token
**does** fire `release: published` (GitHub suppresses `GITHUB_TOKEN` events;
Forgejo does not). Because `release-tag.yml` has no tag filter, every one of
its jobs carries a `linux-v` guard — `!startsWith(github.event.release.tag_name, 'linux-v')`
on `dispatch-release-build`, `security-check` and `documentation-check`, and
`!startsWith(inputs.tag, 'linux-v')` on the dispatched `release-build`. This
guard is load-bearing: without it every Linux release would start a macOS
sign+notarize build with `MARKETING_VERSION=linux-0.1.0`.

x86_64 only — both self-hosted runners are x86_64. `packages.static` is
defined for `aarch64-linux` in `flake.nix` but nothing builds it; aarch64
builds from source.

---

## `release-tag.yml` — Release Verification

**Trigger:** Forgejo `release` events of type `published` only; `workflow_dispatch`
with an optional `tag` input ("Release tag to build and upload; must be
dispatched on main", default empty)

`published` is the only type listened to because Forgejo fires workflow events
for releases created or edited through the API with the job token: listening
to `edited` would make the job's own download-link PATCH re-run the build.

A release is built in two runs of this workflow:

1. **The `release: published` run** does no Mac work. Its
   `dispatch-release-build` job validates the release and dispatches
   `release-tag.yml` on `main` with `tag=<tag>`.
2. **The dispatched run** on `main` builds, signs, notarizes and uploads the
   tag. Its OIDC subject is `repo:St-John-Software/TempoStatusBar:ref:refs/heads/main`,
   the only subject `ci-tempo-statusbar-release` trusts. A release run's own
   subject is `…:ref:refs/tags/<tag>` — per-tag, so it cannot be trusted with
   an exact match. The dispatched run checks out `inputs.tag`, but its
   workflow file comes from `main`, so a branch cannot change the release
   steps. The Mac sign/notarize build therefore runs once per release.

**Jobs:**

| Job | Runner | Runs on | Description |
|---|---|---|---|
| `dispatch-release-build` | `[container, linux]` (`ci` devShell) | `release` | Release name/tag check → `curl -X POST $API_URL/repos/$REPO/actions/workflows/release-tag.yml/dispatches` with `{"ref":"main","inputs":{"tag":"<tag>"},"return_run_info":true}` (JSON built with `jq`, authenticated with the job token) → echo the dispatched run number and URL |
| `release-build` | `[host, macos, tempo]` | `workflow_dispatch` | Verify release for tag (when `tag` is set) → Import signing cert → Release build + Archive (both with `MARKETING_VERSION=<tag>` override) + verify signature + DMG (named `TempoStatusBarApp-<version>.dmg`) → upload DMG to S3 + write download link into the release notes (when `tag` is set) → clean up keychain |
| `security-check` | `[container, linux]` | both | Trivy scan (see [Trivy gating](#trivy-gating)) |
| `documentation-check` | `[container, linux]` | both | Docs presence check |

The workflow holds `actions: write` so the job token can call the dispatch
API. A non-fork job token has write on every repo unit, and the dispatch API
starts the run directly rather than through the event notifier, so Forgejo's
rule that job-token events trigger no workflows does not apply. Concurrency is
grouped by `inputs.tag || github.event.release.tag_name || github.ref`, so the
dispatched run waits for the release-event run to finish; check for a blocked
run before dispatching by hand. `security-check` and `documentation-check` check
out without `ref:`, so in the dispatched run they scan `main`, not the tag.

The version is `inputs.tag` with the leading `v` stripped (falling back to
`github.ref_name` on a manual build test), not `GITHUB_REF`. When `tag` is
set, `release-build` (`enable-openid-connect: true`) assumes
`ci-tempo-statusbar-release`, uploads the DMG to
`s3://<bucket>/releases/TempoStatusBarApp-<version>.dmg` (and copies it to
`releases/TempoStatusBarApp-latest.dmg`), then re-reads the release by tag
(`GET $API_URL/repos/$REPO/releases/tags/<tag>`, since `github.event.release`
is null on a dispatched run) and appends a `**Download:** [<dmg>](<S3 URL>)`
line to its body with `curl -X PATCH $API_URL/repos/$REPO/releases/<id>` (the
JSON is built with `/usr/bin/python3`), so the release page remains a
discoverable download point. That PATCH fires `release: edited`, which this
workflow does not listen to. All AWS/upload/edit steps are gated with
`if: inputs.tag != ''`.

**Manual dispatch without `tag`** is a build test of the dispatched ref: it
signs and notarizes but uploads nothing and edits no release.

**Manual fallback:** if the token-dispatched run does not start, the release
has no DMG. Run the workflow by hand from the Actions tab on **`main`** with
`tag=vX.Y.Z`. A dispatch on any other ref, or with a non-`v*` tag, fails the
"Verify release for tag" step; a `linux-v*` tag skips `release-build` entirely.

### Release name / tag consistency check

The check runs twice. `dispatch-release-build`'s first step asserts that
`github.event.release.tag_name` equals `github.event.release.name` before
anything is dispatched. This catches the failure mode where a release is
created in the UI with a title like `v1.3.0-RC1` but the underlying tag is left
at `v1.3.0` — the release looks correct in the UI but the workflow builds the
wrong version, and the stable `v1.3.0` tag gets pushed prematurely. The check
prints recovery instructions.

The dispatched `release-build` repeats it in its first step, "Verify release
for tag" (only when `tag` is set; `/usr/bin/curl` and `/usr/bin/python3`,
since the Macs have no `jq`). It fails unless the run's ref is
`refs/heads/main`, the tag matches `^v[0-9]`, and
`GET $API_URL/repos/$REPO/releases/tags/<tag>` returns a non-draft release
whose name equals its tag — so a hand-dispatched run cannot upload for an
unpublished or mis-named release. It prints the same recovery text.

---

## `pr-cleanup.yml` — PR Cleanup

**Trigger:** `pull_request` with `types: [closed]` (fires on both merge and unmerged close)

Runs on `[container, linux]` with `enable-openid-connect: true`. Checks out the repo, runs `setup-nix`, and executes every step inside the flake's `ci` devShell (`defaults.run.shell`), which supplies `aws` (`awscli2`) — there is no installer step. It assumes `ci-tempo-statusbar-pr`, then runs `aws s3 rm s3://<bucket>/pr/<N>/ --recursive` (with `|| true` so a missing prefix is non-fatal). Skipped for fork PRs — they never uploaded.

This workflow exists so per-PR DMG builds do not accumulate in the bucket indefinitely. As a backstop for cleanup runs that never fire, the bucket has a lifecycle rule that expires `pr/`-prefixed objects after 30 days (see [S3 bucket and AWS roles](#s3-bucket-and-aws-roles)).

---

## S3 bucket and AWS roles

The bucket `tempo-statusbar-releases` (us-east-1) is hand-managed: no tofu or
workflow provisions it, and nothing in this repo changes it. Its current
configuration:

- **Public-access block:** `BlockPublicAcls=true, IgnorePublicAcls=true, BlockPublicPolicy=false, RestrictPublicBuckets=false` — ACLs stay blocked; access is granted by bucket policy only.
- **Bucket policy:** one statement, `PublicReadDownloads`, allowing anonymous `s3:GetObject` on `arn:aws:s3:::tempo-statusbar-releases/releases/*` and `arn:aws:s3:::tempo-statusbar-releases/pr/*`.
- **Lifecycle:** rule `expire-pr-builds` expires `pr/`-prefixed objects after 30 days (backstop for missed PR-close cleanups).

CI reaches the bucket through two IAM roles owned by the aws-account repo,
[`tier1/tempo-statusbar.tf`](https://git.home.bstjohn.net/St-John-Software/aws-account/src/branch/main/tier1/tempo-statusbar.tf),
which aws-account's tier-1 CI applies on merge. Both trust the Forgejo OIDC
issuer (`https://www.bstjohn.net/forgejo-oidc`, audience `sts.amazonaws.com`)
with exact subjects only:

| Role | Trusted subject(s) | Permissions | Used by |
|---|---|---|---|
| `arn:aws:iam::762672791738:role/ci-tempo-statusbar-pr` | `repo:St-John-Software/TempoStatusBar:pull_request` | `s3:PutObject`/`s3:DeleteObject` on `…/pr/*`; `s3:ListBucket` on the bucket with `s3:prefix` `pr/*` | `pr-verification.yml`, `pr-cleanup.yml` |
| `arn:aws:iam::762672791738:role/ci-tempo-statusbar-release` | `repo:St-John-Software/TempoStatusBar:ref:refs/heads/main`, `…:ref:main` | `s3:PutObject` on `…/releases/*` only | `release-tag.yml` (dispatched on `main`) |

The role ARNs are hard-coded in the workflows; there is no role-ARN secret. To
change a role's trust or permissions, open a PR in aws-account.

---

## Main Branch Failure Monitoring

There is no per-repo failure-notification workflow. Main-branch build failures are monitored centrally by Claws' `main-build-monitor` job ([St-John-Software/claws#2778](https://github.com/St-John-Software/claws/issues/2778)), which watches every `push`/`schedule`-triggered run of this repo's workflows on `main`. When a run fails it retries once if the failure looks transient; otherwise it files (or bumps) an issue titled `Build failure: <workflow name>` in this repo, one per workflow, and closes it with a comment once a later run of the same workflow goes green. PR-scoped runs are ignored, so fork PRs cannot file bogus issues. Nothing in this repo needs to change when the monitoring behaviour changes.

---

## Dependency Updates — Renovate

Dependabot is gone with the move to Forgejo. Dependency updates come from the
Forgejo-side Renovate run configured in `St-John-Software/fleet-infra`
(`apps/renovate/configmap.yaml`, whose `repositories` list includes this repo).
Its `github-actions` manager covers `.forgejo/workflows/` (including the
SHA-pinned full-URL `uses:` entries and their `# vX.Y.Z` comments) and its
`cargo` manager covers `linux/Cargo.toml`. The repo's `renovate.json` enables the `nix` manager so `flake.lock` is refreshed too. Renovate PRs are ordinary same-repo
PRs and go through the normal checks with the normal secrets. Cargo-only PRs
touch `linux/**`, which `pr-verification.yml` `paths-ignore`s, so they run
`linux-ci.yml` on `[container, linux]` and never occupy the shared Macs.

---

## Code Signing

All three Mac workflows sign the Release `.app` bundle with a **Developer ID Application** certificate issued by Apple. The Release configuration sets `CODE_SIGN_IDENTITY = "Developer ID Application"`, `CODE_SIGN_STYLE = Manual`, and `ENABLE_HARDENED_RUNTIME = YES`; the team ID is supplied at build time via the `DEVELOPMENT_TEAM` secret. The Debug configuration is signed ad-hoc (`CODE_SIGN_IDENTITY = "-"`) so local developers don't need access to the production cert.

The release and PR workflows additionally **notarize and staple** the DMG so Gatekeeper accepts the download silently. Main builds sign but do **not** notarize — see [Key Design Decisions](#key-design-decisions).

**Secrets required (configured as Forgejo Actions secrets on the repo):**

| Secret | Content |
|---|---|
| `SIGNING_CERT_P12_BASE64` | Base64-encoded `.p12` file containing the Developer ID Application certificate and its private key |
| `SIGNING_CERT_PASSWORD` | Password for the `.p12` archive |
| `KEYCHAIN_PASSWORD` | Password for the temporary CI keychain created during the run |
| `DEVELOPMENT_TEAM` | Apple Developer Team ID (10-character alphanumeric, e.g. `ABC1234567`) — overrides the empty `DEVELOPMENT_TEAM` in `project.pbxproj` |
| `AC_API_KEY_ID` | App Store Connect API Key ID |
| `AC_API_ISSUER_ID` | App Store Connect API Issuer ID |
| `AC_API_KEY_P8_BASE64` | Base64-encoded `.p8` private key downloaded when the API key was created |

**Signing process (all workflows):**

1. Decode `SIGNING_CERT_P12_BASE64` to a `.p12` file in `$RUNNER_TEMP`
2. Create a temporary keychain (`$RUNNER_TEMP/build.keychain-db`) and unlock it
3. Import the `.p12` into the temporary keychain
4. Download from apple.com and import both **Developer ID Certification Authority** intermediates (G1 and G2) and both Apple roots into the temp keychain so `codesign` can build the full chain. The shared Macs do not preinstall these certificates, and `codesign` fails with `errSecInternalComponent` on Xcode 26 when any link is missing (#133)
5. Prepend the temp keychain to the user's keychain search list so Xcode finds the identity automatically during build; the default keychain is left untouched so GUI-session processes are unaffected
6. Delete the `.p12` file from disk immediately after import
7. Build — Xcode signs the `.app` bundle using the Developer ID identity (with Hardened Runtime)
8. Verify: `codesign --verify --deep --strict`, assert `Authority=Developer ID Application:` is present, and assert the `runtime` flag appears in the signature flags
9. Post-run: remove any `build.keychain-db` entries from the search list, reset the default keychain only if it currently points at one, and delete the temporary keychain (`security delete-keychain`)

**SIGPIPE pitfall:** steps run under `bash -e -o pipefail`, so never pipe `codesign`/`security` output into `grep -q` — `grep -q` exits on first match, the writer gets SIGPIPE (exit 141) and the pipeline fails. Capture the output into a variable first (`SIG_INFO=$(codesign … 2>&1)`) and grep it with a here-string. The signature checks and keychain cleanup in all three Mac workflows follow this pattern.

**Notarization (release and PR workflows):**

1. Preflight the three `AC_API_*` secrets (never printing a value): non-empty, key id and issuer id free of whitespace, `.p8` decodes from base64 to `$RUNNER_TEMP/AuthKey.p8` and contains one PEM private key header
2. Sign the DMG itself with `codesign --sign "Developer ID Application: …" --timestamp` (notarytool will reject an unsigned container)
3. Submit the DMG via `xcrun notarytool submit … --key … --key-id … --issuer … --wait --timeout 30m`
4. Staple with `xcrun stapler staple` so the ticket is embedded in the DMG and Gatekeeper does not need to call home on first launch (staple and validate are each retried up to 4 times with 15s/30s/60s backoff, because Apple's CloudKit ticket endpoint occasionally drops connections with `NSURLErrorDomain -1005`)
5. Re-verify with `xcrun stapler validate` and `spctl --assess --type open --context context:primary-signature` — this is the canonical end-user Gatekeeper check
6. Post-run: delete the temporary keychain and `AuthKey.p8`

The seven secrets are declared in SOPS in fleet-infra and pushed by its reconciler, so fix a value with `task actions-secrets:add` there (fleet-infra `docs/app-signing.md`), never in the Forgejo UI, which the reconciler overwrites.

| Log line in `Notarize DMG` | Secret to re-declare |
|---|---|
| `<NAME> is empty` / `contains whitespace or a newline` | the named secret |
| `AC_API_KEY_P8_BASE64 is not valid base64` / `does not decode to a PEM private key` | `AC_API_KEY_P8_BASE64` |
| notarytool `HTTP status code: 401` (invalid credentials) | `AC_API_KEY_ID`, `AC_API_ISSUER_ID` or a `.p8` that belongs to another key |
| notarytool `HTTP status code: 403` | none: the key's App Store Connect role lacks notarization access (needs Developer or higher) |

**Why App Store Connect API key instead of an app-specific password?** API keys are revocable per-key without rotating the Apple ID, scoped to a single role, and work headlessly without 2FA flows. App-specific passwords work with `notarytool` too but are tied to the Apple ID and more painful to rotate.

---

## Key Design Decisions

- **`Select Xcode` via job-scoped `DEVELOPER_DIR`** — resolves the newest non-beta Xcode installed on whichever self-hosted runner picks up the job. The two self-hosted Macs do not necessarily have the same Xcode installed, so pinning a single version (e.g. `'26.x'`) would fail on any runner lacking it. Exporting `DEVELOPER_DIR` per job (instead of `sudo xcode-select` / `setup-xcode`) means the choice never leaks outside the job — required because the same two Macs also serve namey and bonkus iOS CI.
- **Shared-runner contract** — the two self-hosted Macs are shared by TempoStatusBar, namey, and bonkus CI. Every macOS job in all three repos follows the same rules: no `sudo`; never mutate machine-global state (`xcode-select`, system keychain search order, Homebrew upgrades); guard tool installs with `command -v <tool> || <user-scoped install>`; keep signing material in per-job temp keychains that are deleted in an `always()` cleanup step; set `timeout-minutes` on every macOS job so a wedged job can't starve the two-runner pool; and hold a job-scoped `caffeinate` sleep assertion — macOS idle sleep tracks user input, not CPU load, so a busy build can't keep a Mac awake by itself (bonkus#1550). Every macOS job here does this via `~/bin/keep-awake` from the nixos-config repo (`home/mac/keep_awake.sh`, installed into `~/bin` by `home-manager switch`): `keep-awake on <minutes>` right after checkout, `keep-awake off` in an `always()` final step; warn-only if the Mac lacks it — see nixos-config `docs/macos-runners.md`, "Power / keep-awake".
  - **Caveat — signing jobs mutate the user keychain search list (not the default).** The signing step prepends the temp keychain to the user's keychain search list (`security list-keychains -d user -s "$KEYCHAIN_PATH" <existing entries>`) so `codesign`/Xcode can find the identity, while leaving the login keychain searchable and as the default. Earlier versions of this step instead replaced the search list wholesale and set the temp keychain as the user default, on the theory that the runner user has no GUI login session; that was only true of Brendans-MacBook-Pro-3 before its runner was reinstalled, and TSB jobs no longer run there. On the `tempo` Mac, which runs as a logged-in GUI user, changing the default keychain made GUI-session daemons such as `assistantd` pick up the temp "build" keychain as their default and prompt for its password once it was locked or later deleted (#234). The search-list change is reverted in the `always()` "Clean up signing keychain" step: it rebuilds the search list from the current list minus any `build.keychain-db` entries (falling back to `login.keychain-db` alone if nothing remains). The default is only touched as a self-heal, and only if it currently points at a build keychain (left over from a run that predates #234) — the step never assumes the import step changed it, since it no longer does. The temp keychain is then deleted. **Residual risk:** because the search list is only prepended to rather than replaced, the worst case if cleanup never runs (runner disconnects mid-job, process killed out-of-band, post-steps skipped) is an orphaned `build.keychain-db` entry left in the search list — a harmless extra search-list entry rather than a hijacked default. The next signing job or cleanup run removes it. Removal matches on the `build.keychain-db` basename alone, not the full path, so it is scoped to entries with that exact name rather than to this repo's jobs specifically — a temp keychain from another repo's job that happened to share the name would also be swept up.
- **DMG distribution via S3, not release assets (#177)** — DMGs for both PR and tagged-release builds are uploaded to S3 with `aws s3 cp`, NOT attached as release assets (storage/bandwidth limits were being hit on GitHub) and NOT via an upload-artifact action. The artifact action always wraps its payload in a `.zip`; macOS treats a DMG extracted from a downloaded zip as a different quarantine origin than a DMG downloaded raw over HTTPS, causing Keychain re-prompts even with identical signing identities — the S3 links serve the raw `.dmg`, keeping the quarantine origin consistent. PR uploads are cleaned up by `pr-cleanup.yml` when the PR closes (plus a 30-day lifecycle backstop).
- **OIDC over static AWS keys** — CI never holds long-lived AWS credentials. Jobs that touch S3 set `enable-openid-connect: true` (Forgejo mints no ID token without it), declare `id-token: write`, and assume a hard-coded role ARN via `aws-actions/configure-aws-credentials`. Trust is exact-subject per role, not `StringLike repo:St-John-Software/TempoStatusBar:*`: `ci-tempo-statusbar-pr` trusts only `…:pull_request` and can touch only `pr/*`, and `ci-tempo-statusbar-release` trusts only `…:ref:refs/heads/main` (and `…:ref:main`) and can only put `releases/*`, so a PR run cannot assume the release role. Both roles live in aws-account `tier1/tempo-statusbar.tf` (see [S3 bucket and AWS roles](#s3-bucket-and-aws-roles)). The `build-and-test` job's own `permissions` block replaces the workflow-level permissions, so `id-token: write` must be listed explicitly on the job; `contents` dropped back to `read` there when release publishing moved to S3.
- **`cancel-in-progress`** — `true` for PR and main workflows to prevent stale runs from blocking the queue; `false` for the release workflow so in-flight release builds are not interrupted.
- **DMG naming** — PR builds: `TempoStatusBarApp-<latest tag>-pr-<N>-<short sha>`; release builds: `TempoStatusBarApp-<version>`.
- **Artifact retention** — `test-results` (xcresult) artifacts: 3 days for both PRs and main. PR build DMGs live under `s3://<bucket>/pr/<N>/` and are deleted when the PR closes (`pr-cleanup.yml`; 30-day lifecycle backstop). Tagged-release DMGs live under `s3://<bucket>/releases/` and do not expire. Forgejo runners have caches off and no org storage quota, so there is no storage-cleanup workflow.
- **Fork PRs** — the signing, S3 upload and PR comment steps are skipped for forks (Forgejo fork PRs get no secrets and no OIDC token). Fork contributors who need to test their build should either rebase onto the upstream repo or build locally with Xcode.
- **SwiftLint** — comes from the flake `macos-tools` package (run with `nix shell`) (pinned by `flake.lock`); configuration in `.swiftlint.yml`.
- **Trivy** — comes from the repo's `flake.nix` `security` devShell, not a runtime download, so its version is pinned by `flake.lock` alongside the rest of the toolchain; bumping Trivy means bumping nixpkgs in `flake.lock` (issue #237, replacing `aquasecurity/trivy-action@master`, whose runtime download from GitHub releases had failed Main Verification). No Actions caching is used — the "Download Trivy vulnerability DB" step re-fetches the DB when the local cache is stale (run 104 showed `Need to update DB`). The DB fallback chain and the blanked `GITHUB_*` variables live in `.github/actions/trivy-scan/action.yml`. See [Trivy gating](#trivy-gating) for what fails the job.
- **SHA pinning for remote actions** — every remote `uses:` is a full `https://…@<sha>  # vX.Y.Z` URL, not a tag or moving ref. Actions that mint cloud credentials or write to public distribution points carry higher supply-chain risk if compromised. Renovate bumps both the SHA and the trailing comment together, so the pin does not silently go stale. When updating a pin manually, resolve the tag to its commit SHA on the action's upstream repo before committing.
- **PR comment body construction** — the Mac comment is built in a `/usr/bin/python3` heredoc (`<<'PY'`, so the shell does not expand anything inside) and the Linux comment in a bash heredoc passed through `jq --arg`, so neither has to fight YAML block-scalar indentation. The download URL is constructed deterministically from the PR number and version string — no artifact lookup is needed.
- **`MARKETING_VERSION` CLI override** — Release and PR `xcodebuild` invocations pass `MARKETING_VERSION=<tag-version>` on the command line. This overrides the value hardcoded in `project.pbxproj` and ensures `appVersion`, `CFBundleShortVersionString`, and the About alert all report the release tag (e.g. `1.3.0`), not the stale project-file value (#105).
- **Developer ID signing with Hardened Runtime** — Release builds are signed with an Apple-issued Developer ID Application certificate and built with `ENABLE_HARDENED_RUNTIME = YES`. The cert is imported into a temporary keychain that is deleted at the end of each run — it is never written to the runner's permanent login keychain. Debug builds use ad-hoc signing (`CODE_SIGN_IDENTITY = "-"`) so local development doesn't depend on the production cert. The Apple **Developer ID Certification Authority** intermediate is also imported into the temp keychain so `codesign` can build the full chain; without it Xcode 26 runners fail with `errSecInternalComponent` (#133).
- **Notarization on PR and release builds** — both `pr-verification.yml` and `release-tag.yml` sign, notarize, and staple the DMG so users (including maintainers grabbing a PR build) don't hit Gatekeeper's first-launch warning. Main builds still skip notarization because their DMGs are not distributed. Notarization adds ~30s–2min per build. The PR notarization steps are gated on `github.event.pull_request.head.repo.full_name == github.repository` so that fork PRs (no secrets) skip them gracefully — those PRs still produce a signed DMG, just not a notarized one, and the publish + comment steps are already skipped for forks.
- **Signing verification in CI** — the "Verify code signature" step asserts both `Authority=Developer ID Application:` and the presence of the `runtime` flag in the signature. This catches accidental ad-hoc, self-signed, or unhardened builds before the DMG is packaged.
- **`spctl --assess` over `stapler validate` alone** — the release workflow runs both. `stapler validate` confirms a ticket exists locally; `spctl --assess --type open --context context:primary-signature` is what Gatekeeper actually runs when a user opens the file from a quarantined download. Asserting both protects against the case where stapling appeared to succeed but the ticket doesn't satisfy Gatekeeper.
- **Separate `linux-v*` tag namespace, release assets not S3** — the Linux tray app releases on its own `linux-vX.Y.Z` line so its cadence is not welded to the macOS `v1.3.x` line, and its tarball is attached to the Forgejo release rather than uploaded to S3. The DMG went to S3 because of its size and the macOS quarantine-origin problem (see above); neither applies to a ~10 MB tarball, and release assets are what the Claws snapshot job copies to the public GitHub mirror, which is the whole point of publishing it. The version is read from `linux/Cargo.toml` rather than from a tag the operator types, so the tag, the flake and the binary's `--version` cannot disagree — the workflow asserts all three. Because `release-tag.yml` triggers on `on: release` with no tag filter, and Forgejo fires that event for `linux-release.yml`'s API-created release, every one of its jobs needs a `linux-v` guard (`!startsWith(github.event.release.tag_name, 'linux-v')`, or `!startsWith(inputs.tag, 'linux-v')` on the dispatched build); adding a job there without one restarts the macOS sign+notarize path on Linux releases.
- **Self-hosted runners — macOS and Linux** — build/test/quality jobs run on `[host, macos, tempo]`. The Linux-only jobs (Trivy scans, docs checks, Linux CI/release, PR cleanup, release dispatch) run on `[container, linux]` and select the `container` runner family explicitly, so they are never scheduled onto a host-mode runner such as a Mac.
- **CI dependencies are repo-owned** — the self-hosted Linux runner baseline is `nix`/`git`/`docker` only; `curl`, `jq`, `aws` and every other CLI must come from `flake.nix`'s `ci` devShell. A bare tool missing from the runner dies with exit 127 (issue #218), and `|| true` guards turn that into a silent no-op rather than a visible failure. Prefer a job-level `defaults.run.shell` over per-call wrapping for jobs that only shell out to CLI tools; it leaves the scripts untouched. Never install with `sudo` — NixOS runners have none.
- **Real-keychain test skip on CI (`TEMPO_SKIP_KEYCHAIN_TESTS`)** — `CredentialManagerHasStoredCredentialsTests` (see [OVERVIEW.md](OVERVIEW.md#testing)) exercises the real Keychain via `CredentialManager.shared`, including deleting the item under the production service name in `setUp`/`tearDown`. On the shared self-hosted Macs, the runner user's login keychain holds genuine credentials, and headless keychain access blocks on an authorization dialog instead of failing fast (observed as multi-minute test hangs, and once an actual password prompt on the runner's screen). `pr-verification.yml` and `main-verification.yml` set `TEST_RUNNER_TEMPO_SKIP_KEYCHAIN_TESTS: "1"` on the "Run unit tests" step; `xcodebuild` only forwards environment variables prefixed `TEST_RUNNER_` into the test-host process (stripping the prefix), so the test suite sees plain `TEMPO_SKIP_KEYCHAIN_TESTS=1`. The gate lives in `setUpWithError` (via `XCTSkipIf`) rather than `setUp`, because it must run before any keychain access is attempted. Locally, without the env var, the suite runs unskipped against the real Keychain as before. The same flag also short-circuits `WorklogStateManager.init()` (a private `isKeychainAccessDisabled` check), skipping `setupTimer()`, `setupNetworkMonitor()`, and `checkCredentialsAndRefresh()` — otherwise `AppDelegate`'s `WorklogStateManager.shared` would read the real login keychain under the production service name from the ad-hoc-signed test host app launching in the runner's GUI session, which could prompt for access (#234).
