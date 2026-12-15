# JeanNotch

macOS notch panel for Jean sessions. Swift package; see README.md and docs/development.md for build, test and release.

## Issues

Issue tracker: Orbit project `JN` (jean-notch). Not Linear.

## Pull requests

Releases are built from PR titles and bodies (docs/development.md "Releasing", `scripts/release.py`), so every PR follows these rules.

- **Title:** Conventional Commit. It sets the version bump: `feat:` minor, `fix:` / `perf:` / `refactor:` patch, `!` after the type major. `docs:`, `ci:`, `chore:`, `test:`, `build:`, `style:`, `revert:` stay out of the release notes.
- **Orbit task:** when the PR does an Orbit task, make the first line of the body `Closes Orbit [JN-<n>](<task URL>): <task title>`. Use `Refs` instead of `Closes` when the PR does only part of the task. Orbit does not link the PR by itself, so also add the PR link to the task.
- **Body:** invoke the `mattpocock-skills:pr` skill and use its template: `## Summary`, `## Evidence`, `## Merge Danger`.
- **Release notes:** always end the body with `## Release notes`. Write user-facing Markdown: what changed, how to use it, limits. Write `none` when users do not see the change. A breaking change needs a `### Migration` part. Image URLs must point to `main`, because the notes outlive the branch.
- **Check before opening:** `PR_TITLE='…' PR_BODY="$(cat body.md)" PR_HEAD=<branch> python3 scripts/release.py check-pr`.
- **Merge:** squash only. Never merge or edit the bot's `chore(release): vX.Y.Z` PR content by hand, except the highlights block.
