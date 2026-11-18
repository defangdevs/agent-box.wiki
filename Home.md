Welcome to the agent-box wiki!

This wiki holds the docs that outlive any single change: the design rules behind
the module, and notes for people hacking on agent-box itself. Repo conventions
live in `AGENTS.md` at the repo root.

## Design

How the pieces are meant to be used:

- **[Users-vs-Sessions](Users-vs-Sessions)** — when to add a Linux user and
  when to add a session, why a session is not a security boundary, and what a
  profile (harness, model and credentials) does and does not isolate.
- **[Conversation-Routing](Conversation-Routing)** - how entry points map to
  durable logical conversations and disposable native harness runtimes.
- **[Conversation-Discovery-and-Messaging](Conversation-Discovery-and-Messaging)** -
  proposed shared Claude/Codex catalog, exact conversation addresses, tools,
  ownership, delivery receipts, and implementation sequence.
- **[Buzz-Remote-ACP](Buzz-Remote-ACP)** - Buzz-owned session routing with
  Agentbox as remote native-harness compute; transport proof and launch boundary.

- **[Webhook-routing](Webhook-routing)** - named standing watches, event/profile
  routing, overlap precedence, and declared policy.

- **[Web-authentication](Web-authentication)** - shared login cookies, Basic
  challenges, cross-site returns, and CSRF protection.
- **[IP-certificates](IP-certificates)** - direct IPv4 URLs, optional DNS aliases,
  and Caddy's short-lived certificate renewal.

## Maintainer docs

Notes for people hacking on agent-box itself (not needed to *use* the template):

- **[Development](Development)** — CI behavior and the generated-module check.

## What is NOT here

- **Host-specific config** — `PATH`, git identity, token paths, Caddy vhosts, and
  the migration history of one box. These describe a deployment, not the
  template, so they belong to that host's own config repo. The maintainer's box
  keeps them in a private repo.
- **Live, in-flight state** — unresolved work stays in a local, un-committed
  `SESSION-CONTINUITY.md` on the maintainer's box. It goes stale too fast to be
  worth publishing.
