# Development notes

CI behavior when working on agent-box itself. Repo conventions — structure,
build and test commands, commit style — live in `AGENTS.md` at the repo root,
so this page does not repeat them.

Host-specific setup is deliberately absent. How a given box puts tools on
`PATH`, sets a git identity or stores a `gh` token is a property of that box,
not of the template, so it belongs in that host's own config repo (for the
maintainer's box, a private one).

## CI

- Watch runs in the FOREGROUND: `gh run watch <id> --exit-status`. Don't background a
  streaming watch — it leaves stale "Running" ghost tasks in the UI.
- CI only runs on build-relevant paths (Nix / lockfile / workflows); doc-only pushes
  skip it.
- The landing page (`docs/`) publishes via GitHub Pages **branch source**, not a
  workflow — a push to `master` that touches `docs/` deploys on its own.
- `modules/agent-box.nix` is generated. After you edit `modules/agent-box.nix.in`
  or `modules/src/`, run `nix run .#assemble` and commit the result, or the
  `module-generated-up-to-date` check fails on drift.
