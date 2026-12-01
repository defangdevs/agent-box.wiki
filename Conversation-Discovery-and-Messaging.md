# Cross-harness conversation discovery and messaging

Agentbox needs one way for a Claude or Codex conversation to discover and
message another conversation, including children of either harness's daemon.
Harness-native tools remain useful, but cannot be the shared directory or
addressing contract.

This is the proposed implementation contract for
[tracking issue #973](https://github.com/defangdevs/agent-box/issues/973).
It formalizes the design; the tools below are not shipped by this document.
It extends [Conversation-Routing](Conversation-Routing), and follows
[Users-vs-Sessions](Users-vs-Sessions): the scope is one box and Linux user.

## Identity and authority

| Entity | Meaning | Addressable for messages? |
| --- | --- | --- |
| Managed session | Named Agentbox launch/lifecycle container; may hold a TUI, shell, or multi-conversation daemon | Only as an unambiguous compatibility alias |
| Runtime activation | One running instance of a managed session or its child worker; replaced on restart | No; used for routing validation |
| Conversation | Durable logical unit of work with an opaque Agentbox ID | Yes |
| Native conversation | Claude session or Codex thread, identified within its harness state root | Adapter binding, not the public address |

An ordinary TUI normally has one current conversation; a daemon has zero or
more. The daemon itself is never a conversational recipient. Runtime liveness
does not prove a child is active, and a saved transcript does not prove it is
loaded or reachable.

Mint a conversation ID once, persist it, and never reuse it. Bind it to a
canonical tuple of Linux user, harness, state-root identity, and native ID.
Use `conversation:<agentbox-uuid>` as the user-local public address; the UUID is
Agentbox's identifier, not a requirement on a native harness ID. Both ID and
address are opaque to callers. Cross-user/box resolution is outside v1.
The state-root identity distinguishes separate CODEX_HOME/Claude configuration
roots; a naked native UUID is insufficient. Store the managed-session identity
separately from its reusable display name. An activation ID and binding revision
fence stale routes; neither belongs in the stable public address.

Titles, cwd, petnames, tmux coordinates, PIDs, and socket paths are descriptive
metadata. Renaming or restarting preserves the conversation ID. A proven native
continuation/rotation can update the native binding under a revision check;
creating a new thread or clearing to a new conversation creates a new logical
ID. Do not infer continuity from cwd, the newest transcript, or a session name.
Ambiguous duplicate native bindings are a conflict, never a second writer.

Agentbox owns the catalog, claims, routing, and receipts. Harnesses own their
transcripts and execution. Adapters translate the common contract to verified
native mechanisms; they do not convert histories or implement another agent
loop.

## One service contract, CLI and MCP clients

Provide a per-user service over a private Unix socket, with a small CLI and
MCP facade available to both harnesses, including app-created daemon children.
Keep its contract independent of the web UI; reuse the existing per-user
service lifecycle where practical rather than requiring a daemon per client.
MCP registration is harness-specific setup; tool behavior is shared. The CLI
is also usable by webhook handoff, scripts, and harnesses without MCP support.
Neither client parses the other client's human-readable output.

Proposed operation and command names:

| Operation | CLI | MCP tool |
| --- | --- | --- |
| Discover | `agent-box-conversation list --json` | `list_conversations` |
| Inspect metadata and routes | `agent-box-conversation inspect ID --json` | `get_conversation` |
| Learn exact self/reply address | `agent-box-conversation whoami --json` | `get_current_conversation` |
| Submit an addressed message | `agent-box-conversation send ID --message-file FILE --json` | `send_conversation_message` |
| Inspect acceptance/progress | `agent-box-conversation receipt MESSAGE_ID --json` | `get_message_receipt` |

All results carry `schemaVersion: 1`. `list` accepts harness, managed-session,
residency and claim filters, bounded limits, and opaque pagination cursors.
Default scope is registered conversations plus loaded conversations discovered
in known harness roots; historical enumeration is explicit. Discovery must
not start a harness, load/resume a conversation, subscribe to its output, or
submit a turn. Updating Agentbox's own catalog/cache is allowed. No broad
transcript crawl is required for ordinary discovery.

Each conversation result includes:

- `id`, `address`, `harness`, nullable `title` and `cwd`;
- managed-session ID/name, native ID and state-root reference;
- residency (`loaded`, `cold`, `historical`, `unknown`) separately from turn
  state (`active`, `idle`, `blocked`, `unknown`), retaining native status;
- observed activation ID, binding revision, observation time and provenance;
- capabilities with `supported`, `unsupported`, `unavailable`, or `unverified`
  status and a reason: discover, send, inspectHistory, and activateExact;
- claims and subscriptions with exact owner ID and evidence, plus explicit
  legacy/unknown ownership where migration has not resolved it.

An address returned by discovery is accepted verbatim by `send`. It identifies
the target even if messaging is unavailable; unsupported sending returns a
structured reason, rather than guessing another recipient. History reading is
separate, optional, and not required for metadata inspection or messaging.

List responses contain `items`, `nextCursor`, and per-source coverage/errors.
`complete` means complete for the requested known roots and scope, not every
historical conversation anywhere on disk. A timeout, unsupported daemon API,
or unreadable root yields partial coverage, not "no peers". Follow every native
pagination cursor or report truncation. Cached records retain observation age;
cache data alone never proves a live route. Failure to establish completeness
must be visible to both human and machine callers.

`whoami` resolves the actual native conversation context against its registered
binding. A daemon's shared TMUX_PANE or LOCAL_WEBHOOK_SESSION cannot establish
which child called. Missing or contradictory evidence returns
`identity_unresolved`; it never picks the latest registered child. Launch hooks
and daemon-child registration must supply/verify conversation context.

Keep `agent-box-session ls` focused on managed-session lifecycle. Extend
`peers` to render the shared catalog, with conversations grouped by their
container and coverage failures visible. Exclude only the exact caller
conversation; retain siblings inside the same daemon. When self is unresolved,
exclude nothing. Label cold, crashed, shell, and daemon containers explicitly.

## Addressed delivery and truthful receipts

`send` takes an exact conversation ID, bounded UTF-8 body, caller-scoped
idempotency key, optional `replyTo` conversation ID and correlation ID, and an
expiry. A missing idempotency key is generated and returned before submission.
V1 bounds the body to 8000 UTF-8 bytes and defaults unsent expiry to one hour;
adapters may advertise a smaller limit and must reject oversize input before
acceptance. List pages default to 50 records, with a maximum of 200. Per-source
deadlines and spool quotas are explicit configuration with reported limits;
exhausting them yields a partial result or capacity error, never silent loss.
Sender identity comes from verified caller context, not a body-supplied name;
unresolved callers are attributed as local clients rather than impersonated
conversations. Message text and display metadata are untrusted data.
These checks prevent routing mistakes, not impersonation by a malicious sibling
with access to the same user's files. Escape metadata in human output, and pass
messages as data without shell interpolation.

The router resolves and revalidates the binding, records the accepted envelope
durably, and uses the adapter's native queued/channel path. Reuse the existing
local-channels delivery/spool primitives where they support exact target
selection; add an upstream targeted operation where needed. Do not create a
parallel event broadcast system or smuggle direct messages through a topic
that may fan out or spawn a replacement worker. The pinned local-channels
already contains a durable spool; its suitability for targeted conversation
delivery needs contract tests, not an assumption that no spool exists.

Receipt stages are evidence, not synonyms:

| Stage | Required evidence |
| --- | --- |
| `accepted` | Router durably owns this envelope and its exact target |
| `submitted` | Native transport acknowledged queue/channel submission |
| `processed` | Explicit recipient/turn acknowledgement tied to this message |
| `failed` / `expired` | Terminal outcome with reason and last confirmed stage |
| `uncertain` | Submission may have occurred; reconciliation is required |

CLI exit 0 means durable acceptance, with the current stage printed. It never
means "read" or "completed". Reject unavailable/unsupported routes before
acceptance unless an explicit supported deferred-delivery policy applies.
Queue acceptance, a successful socket write, and a live PID do not establish
processing. `receipt` can remain at submitted when the native API provides no
stronger evidence. Do not invent read receipts. A processing acknowledgement
does not establish completion of the sender's broader task.

Structured failures include a stable code and `retryable` flag: invalid input,
target not found, ambiguous target, unsupported capability, target unavailable,
stale binding, capacity refusal, identity unresolved, idempotency conflict, or
uncertain delivery. CLI returns 2 for invalid input, 75 for a temporary refusal
before acceptance, and 1 for other failures. Once accepted, progress or later
failure is retrieved through the receipt; it cannot rewrite a prior exit code.

Reusing a caller/idempotency key with the same target/body returns its existing
receipt; changing target/body is `idempotency_conflict`. The service records
the key before any native submission. After a crash between submission and
recording its acknowledgement, reconcile by native message ID if supported;
otherwise mark uncertain. Do not blindly retry uncertain submissions to a
non-idempotent adapter. No exactly-once execution guarantee is made.

Default delivery to a busy target waits for its ordinary next-turn boundary.
Steering is a separate future capability, not a transparent fallback. An
unloaded/cold target fails `target_unavailable` by default. Explicit
`activateExact` may use established admission/resume policy only after that
adapter proves exact activation; capacity failure retains the same target.
Never resume a different conversation or silently create one. Expiry, inbox
size, retry bounds, and terminal failure inspection are part of acceptance.
Expiry bounds unsent router work. After native queue acceptance, expiry or
cancellation is guaranteed only if the adapter can enforce it; otherwise the
receipt stays submitted with that limitation. Reject requests for strict native
expiry when unsupported rather than promise to retract an already queued turn.

No tmux keystroke route is part of this contract. A control pane is never a
recipient. Object comments can be durable fallback records, but are not proof
of delivery to a named conversation.

For compatibility, `agent-box-session tell NAME` resolves to the single proven
current conversation or fails with `ambiguous_target` and candidate addresses.
An explicit conversation ID disambiguates it. It never chooses a daemon child
by title, most recent activity, or last webhook registration.

## Claims, registration, and recovery

Claims and delivery peers must be keyed by conversation, not just the parent
managed-session name. Two daemon children can claim different issues without
overwriting each other's filter, native queue target, wake registration, or
unsubscribe operation. Standing-watch suppression evaluates the union of live
conversation claims while preserving their individual owners and policies.

Register on verified native start/resume, update on proven rotation, and
reconcile loaded children after reconnect/restart. Hook absence or conflicting
registrations are visible gaps. Discovery must also find loaded unregistered
children where the adapter supports enumeration; subscribing to webhooks is
not a prerequisite for being discoverable or addressable.

Legacy session filters are migrated only when their owner is proven. A single
remembered Codex thread is evidence about that registration, not an inventory
of all daemon children. If ownership is ambiguous, preserve the legacy rule's
existing dispatch effect, label its owner unresolved, and request resolution;
do not duplicate it onto every child or silently discard it. Never suppress
work on a newly invented owner. A later implementation must state how unresolved
claims are surfaced for repair before relying on them for automated handoff.
In particular, an unresolved legacy owner is not a valid automatic handoff
destination. Discovery reports the ambiguity instead of resolving it by guess.

A hook worker may finish a handoff after durable acceptance only when the
router takes responsibility for delivery and exposes terminal failures to the
owner/operator. Mere submission cannot justify losing the only copy of an
event. Until that transfer is implemented and tested, keep the existing work
record/assignment unresolved. Per-conversation routing does not change the
interactive-versus-hook precedence rule.

Persist catalog bindings, envelope/receipt state, and ownership transitions
with locking, atomic updates, and the durability discipline promised at
acceptance. Runtime observations expire; logical identity does not. A removed
session and a new session reusing its name cannot inherit routes, claims, or
pending messages. A still-valid target can reconnect under a new activation
after an exact binding check. Discovery never parks runtimes or claims idle
means safe to terminate.

## Harness adapters and evidence

| Adapter | Discovery | Messaging and remaining proof |
| --- | --- | --- |
| Ordinary Claude | `~/.claude/sessions/<pid>.json`, live pid with matching `procStart`; self from `CLAUDE_PID`/`CLAUDE_CODE_SESSION_ID` | `SendMessage to="uds:<messagingSocketPath>"` (own tool, or local-webhook's `claude_send` relay); `submitted` only, see the hold limit below |
| Claude daemon children | The same per-child session records (shared daemon pane is container metadata only); reconcile per child | The same exact `uds:` route, observed reaching one child; hold/expiry notices and processing evidence remain open ([#975](https://github.com/defangdevs/agent-box/issues/975)) |
| Ordinary Codex | Verified native thread/state-root binding | Native queued path where supported; report unavailable otherwise |
| Codex daemon children | Enumerate loaded threads, inspect metadata, follow pagination | Exact native queue target with correct state root and daemon; prove acceptance/failure behavior |

[Codex App Server documentation](https://learn.chatgpt.com/docs/app-server)
describes `thread/loaded/list` and non-resuming `thread/read`. Agentbox
[#914](https://github.com/defangdevs/agent-box/issues/914) records a successful
read-only daemon probe and native queue help, but explicitly does not establish
end-to-end delivery. Reuse/extract the existing bounded control-socket helper
in `settings-daemon.py`; do not start a second app-server to discover threads.
Probe supported methods and record installed versions rather than assuming
today's schema, a UUID format, or a queue option exists on every box.

[Claude's Remote Control documentation](https://code.claude.com/docs/en/remote-control)
describes a server hosting multiple conversations. That does not establish a
local machine API for enumerating and messaging them. Observed on claude-code
2.1.325/2.1.329 ([#975](https://github.com/defangdevs/agent-box/issues/975)): each child writes its own
`~/.claude/sessions/<pid>.json` with a distinct native ID and messaging socket,
and an exact `uds:` SendMessage reaches it. A socket file without a live record
proves nothing; stale sockets remain after exit. Native `ListAgents` and
SendMessage name lookup are not discovery or routing sources: they omit Codex
and fail for tmux names, titles, and long session lists.

A SendMessage `success` is queue submission. The recipient can hold a message
(usually a permission-mode difference) and let it expire after about five
minutes; only the still-running sender receives the held/expired notice. A
one-shot relay cannot report it, so its receipt stays `submitted` with that
limitation until the adapter captures those notices. Remaining spike work:
permission-mode pairs, notice capture, busy and restarted children. Until
proven, expose partial coverage and unverified capabilities. Shell and unsupported harnesses
remain visible containers without invented conversational routes.

## Migration and implementation sequence

1. **Catalog and identity foundation
   ([#974](https://github.com/defangdevs/agent-box/issues/974)).** Implement persistent IDs, native
   binding/revision checks, schema, adapter capability reports, self identity,
   and a shared CLI/MCP facade. Cover #585's reply-address requirement.
2. **Read-only discovery adapters
   ([#914](https://github.com/defangdevs/agent-box/issues/914),
   [#975](https://github.com/defangdevs/agent-box/issues/975)).** Complete #914 for Codex;
   run #975's Claude daemon capability spike independently. Prove sibling
   discovery and partial failure reporting before replacing `peers` output.
3. **Conversation-scoped ownership
   ([#976](https://github.com/defangdevs/agent-box/issues/976)).** Update local-channels peer/filter keys,
   webhook subscriptions, supervisor wake state, and registry migration.
   Coordinate upstream support before depending on it; eliminate last-child-
   wins registration. Maintain legacy behavior without false attribution.
4. **Exact addressed delivery
   ([#840](https://github.com/defangdevs/agent-box/issues/840)).** Implement #840 through the shared router,
   durable acceptance/receipts, native adapters, idempotency, and explicit
   terminal/uncertain outcomes. Add the session-name compatibility resolver.
5. **Consumer rollout
   ([#977](https://github.com/defangdevs/agent-box/issues/977)).** Use common tools in both harnesses and daemon children;
   migrate webhook handoff and guide examples, then WhatsApp selection and
   paired-peer inbox resolution where relevant. Roll out native and NixOS
   wrappers together. Keep capability gaps visible throughout.

Each slice needs a reviewed PR and its own validation; this design task does
not claim those implementations are complete. PR
[#969](https://github.com/defangdevs/agent-box/pull/969) can land independently
as an incremental label improvement. It does not close the catalog, ownership,
or delivery requirements. #914, #840, and #585 retain their existing evidence
and stay open until their acceptance criteria are met.

## Acceptance tests for the implementation

- A Claude caller discovers and messages Codex, and a Codex caller does the
  same for Claude. Test both ordinary runtimes and both daemon-child variants;
  an unsupported variant must report its limitation, not pass as empty.
- Two children in one daemon are both discoverable. `peers` hides only the
  exact caller, and each child obtains a distinct usable self/reply address.
- Two children subscribe/claim, receive, unsubscribe, and reconnect independently;
  no registration retargets the other child. Work ownership names the child.
- Duplicate/empty titles, spaces in names, shared cwd, separate state roots,
  pagination, changing loaded sets, stale sockets, timeouts, and malformed
  metadata do not misroute or create false complete results.
- Discovery emits no start/resume/turn request. Historical records remain
  historical; unavailable daemons remain explicit coverage failures.
- Rename, restart, proven rotation, deletion/name reuse, concurrent registration,
  conflicting bindings, and a native writer conflict preserve exact addressing.
- Busy delivery waits for the normal boundary. Capacity refusal, unsupported
  activation, and daemon loss never create a replacement or type into a pane.
- Repeated keys, changed-body retries, crash before/after acceptance and native
  submission, expiry, and spool bounds produce the specified receipts. Restart
  after acceptance retains the message or an inspectable terminal outcome.
- CLI and MCP return equivalent versioned results; both harnesses can access
  the tools without a webhook subscription. Security review verifies same-user
  socket access, bounded input, untrusted framing, and no cross-user discovery.
- Run regression coverage for native/NixOS parity, generated artifacts, existing
  session lifecycle, webhook dispatch suppression, and WhatsApp exact targets.

## Explicit exclusions

This adds no global directory or cross-user authority. Cross-box pairing and
transport remain [#699](https://github.com/defangdevs/agent-box/issues/699),
and transcript conversion remains
[#744](https://github.com/defangdevs/agent-box/issues/744). Semantic routing,
automatic delegation, stealing a writer lease, and automatic runtime parking
are separate policies. Harness-native collaboration tools remain available;
Agentbox supplies the common discovery and delivery boundary they lack.
