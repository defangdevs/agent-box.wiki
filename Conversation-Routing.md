# Conversation routing and runtime parking

Agentbox should expose conversations, not harness processes. A person sends a
message to one entry point; Agentbox selects a logical conversation and then
materializes an executor only while that conversation has work to run.

This is a lifecycle and routing boundary, not a new agent harness. Claude Code,
Codex and later OpenCode remain responsible for their own transcripts, tool
loops, compaction and model APIs. Agentbox stores only enough durable metadata
to choose and resume them.

## The three identities

Keep these separate:

- **Entry point** - WhatsApp first, with other chat or webhook channels later.
- **Logical conversation** - a durable Agentbox record with routing metadata
  and a pointer to a native harness thread or transcript.
- **Runtime activation** - a disposable Claude, Codex or OpenCode process that
  is admitted through the shared capacity policy and resumes that pointer.

A running process is therefore a cache of a conversation. Stopping it must not
change the conversation's identity, and activation must not silently create a
replacement when the exact target cannot be admitted.

## Routing decisions

Mechanism comes before policy. The mechanism must support these outcomes:

1. resume the selected conversation in its current harness;
2. start a clean conversation;
3. start clean with an explicit pointer or capsule from a prior conversation;
4. later, continue through a different harness or model.

WhatsApp currently supplies an explicit selection (`/target`) and an automatic
new-session fallback. Semantic selection among several conversations is a later
policy and must return confidence plus an explainable reason. Low confidence
starts clean or asks; it must not contaminate an unrelated transcript.

Model or harness selection is a second decision after conversation selection.
Do not combine them into one opaque score: whether history belongs to a request
and which executor should run it are different questions.

## Cold conversations

A listed, stopped session is the initial cold representation. The native Claude
or Codex transcript stays authoritative on disk. An inbound message activates
the exact stopped session through the ordinary capacity gate, and the supervisor
resumes its native identifier. Admission failure leaves the message queued on
that same target.

Automatic parking is safe only when quiescence is proven conservatively:

- the native transcript says the current turn completed;
- no unresolved assignment lease exists;
- no live webhook subscription says the session is waiting for external work;
- no inbound delivery is pending;
- an activity generation did not change during the idle grace interval.

Unknown, missing or truncated harness state means active. Agentbox already has
the Claude transcript predicate used by restart notices (`claude_turn_open`),
and Codex rollout files carry a `task_complete` event that can provide the
parallel predicate. Remote-Control Codex is excluded until one daemon's
relationship to app-owned tasks can be proven.

The park operation and inbound delivery race need one invariant: either delivery
prevents parking, or it remains durable and reactivates the cold target. Neither
outcome may create a second conversation.

## State and ownership

Agentbox owns:

- a stable logical conversation id and entry-point bindings;
- harness/profile and native transcript/thread pointers;
- parent or source pointers for a clean continuation;
- lifecycle state (`cold`, `activating`, `resident`, `parking`);
- activity generation, timestamps and routing evidence.

The harness owns transcript contents and execution semantics. The channel owns
durable inbound delivery until handoff is acknowledged. This acknowledgement
boundary matters: a stopped process is harmless only when accepted messages do
not exist solely in RAM.

Sessions remain units of work, not security boundaries. Every runtime under one
Linux user shares that user's trust domain, as documented in
[Users-vs-Sessions](Users-vs-Sessions).

## Related work and what to borrow

- [Conversation disentanglement](https://aclanthology.org/2021.alta-1.1/)
  provides useful features and evaluation methods for deciding which prior
  thread a message belongs to. It is routing policy, not lifecycle machinery.
- [vLLM session-aware agentic routing](https://github.com/vllm-project/vllm-project.github.io/blob/main/_posts/2026-06-02-session-aware-agentic-routing.md)
  contributes session locks, reset/replay semantics and cache-aware scheduling.
  Its workers are model API backends rather than native interactive harnesses.
- [Pantalk](https://github.com/pantalk/pantalk) is the closest open-source
  daemon/driver pattern for connecting chat transports to existing agents. Its
  deterministic external-thread mapping does not solve several logical
  conversations inside one WhatsApp self-chat.
- [OpenRath](https://github.com/hoangquanpham/OpenRath) demonstrates session
  lineage, but adopting its runtime would duplicate the harness layer Agentbox
  deliberately leaves to Claude, Codex and OpenCode.

Use those projects as design inputs or narrow components. Do not adopt a second
agent runtime merely to gain routing.

## Tracked implementation

- [agent-box #857](https://github.com/defangdevs/agent-box/issues/857) - activate
  an exact cold WhatsApp target before delivery.
- [agent-box #858](https://github.com/defangdevs/agent-box/issues/858) - park
  quiescent native harness runtimes automatically.
- [agent-box #744](https://github.com/defangdevs/agent-box/issues/744) - transfer
  a conversation between Claude and Codex.
- [local-channels #60](https://github.com/defangdevs/local-channels/issues/60) -
  durable inbound spool so accepted events survive a missing runtime.
