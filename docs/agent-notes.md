# Agent Notes

**Depth: Reference.** Read this when debugging a host/CI/Claws operational
issue that isn't explained by [OVERVIEW.md](OVERVIEW.md) or [ci-cd.md](ci-cd.md)
— e.g. a shared-runner quirk or a Claws-automation behavior. For subsystem
architecture or workflow design, read those docs instead.

Durable, hard-won facts refined from agent memory stores — operational
gotchas about the host or the Claws automation that don't belong to any one
feature doc. Verify against current state before relying on them; they are
not a substitute for [OVERVIEW.md](OVERVIEW.md) or [ci-cd.md](ci-cd.md).

## Claws pushes to open PR branches

Claws bots actively push to open PR branches (CI-fix commits, rebases onto
`main`). If you have a local checkout of a PR branch that Claws is also
managing, expect non-fast-forward pushes from it — fetch and rebase onto its
commits rather than force-pushing over them.

## Worktrees share a working directory per host session

On a shared automation host running multiple worktrees/sessions concurrently,
parallel shell commands that each `cd` into a different repo worktree race
the same shell's working directory. Always use an explicit path per command
(or a single `cd` immediately before the command it applies to) rather than
relying on a prior `cd` having "stuck" for a later parallel call.

## Shared Mac runner conventions

The `[host, macos, tempo]` runners are self-hosted Intel Macs shared with other
repos in the org, so a job must never change machine-global state.

- No `sudo`, no `xcode-select`, no brew upgrades, and do not reintroduce
  `maxim-lobanov/setup-xcode`: each repoints the global Xcode for other repos'
  jobs. Use the job-scoped `DEVELOPER_DIR` `Select Xcode` step instead (see
  [ci-cd.md](ci-cd.md#key-design-decisions)).
- Guard tool installs (`command -v x || install`) and keep them user-scoped.
- A runner user's global `~/.npmrc` may point at an unreachable registry and
  makes `npm ci` die with a misleading "Exit handler never called!". Override
  per project or per job (`npm_config_registry`); never edit the global file.
- `xcodebuild -exportArchive` "Rsync failed" (exit 70) comes from a Homebrew
  rsync 3.x ahead of `/usr/bin` on `PATH` (macOS ships openrsync). Prepend a
  shim dir holding only a `rsync -> /usr/bin/rsync` symlink; never put brew's
  bin first.
- A runner service must run inside a logged-in GUI session; under a headless
  service user `codesign` fails with `errSecInternalComponent` even with a valid
  identity and chain.
- These Macs can drop a job mid-run ("runner lost communication") under load.

## Release mirroring

- DMGs live in S3, not as Forgejo release assets. The Claws `public-snapshot-sync`
  job fetches the DMG from S3 (the pair's `releaseAssetUrl` config) for `v*` tags
  whose release carries no `.dmg` (St-John-Software/claws#2115, narrowed by
  #2813). A `Release mirror failed` alert is not expected noise: read the error
  in its body. For a failed DMG fetch, check whether the tag's `release-tag.yml`
  run is still building (the mirror retries on its next run); if it has finished,
  check that the S3 object exists.
