Welcome to the agent-box wiki!

## Design

How the pieces are meant to be used:

- **[Users-vs-Sessions](Users-vs-Sessions)** — when to add a Linux user and
  when to add a session, and why a session is not a security boundary.

## Maintainer docs

Notes for people hacking on agent-box itself (not needed to *use* the template):

- **[TRANSITION-CONTEXT](TRANSITION-CONTEXT)** — plan for migrating the maintainer's own box onto the published module (pin, `/etc/nixos/configuration.nix` edits, reconnect, rollback).
- **[Development](Development)** — working on agent-box from the box: tool-subshell env quirks + CI workflow tips.

Live, in-flight state (unresolved work) is kept in a local, un-committed
`SESSION-CONTINUITY.md` on the maintainer's box, not here — it goes stale too fast
to be worth publishing.
