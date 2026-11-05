# Standing-watch routing

A standing watch is identified by `(topic, name)`. An absent name is the
legacy unnamed watch, not a wildcard over every watch on that topic.
Subscribing again updates just that identity; unsubscribing without a name
removes only the unnamed watch. Names are case-sensitive, topics are not.
This contract comes from local-channels 0.28.0 (PR #64).

Use named watches when one repository needs different workers for different
events: an issue rule can select a triage profile while a CI rule selects a
debugging profile. The Automations panel offers GitHub event presets and
custom include/exclude predicates. Other webhook sources use custom rules.

## Session claim coverage

The agent-box CLI translates `--claim` into payload-path predicates, not a
relationship graph. Bare `--claim 42` covers `pull_request.number = 42` and
`issue.number = 42`; it does not cover linked issue #41 or linked PR #43.
`pr:42` covers PR and review payloads but misses discussion comments sent as
`issue_comment` with `issue.number`. A branch claim covers branch-shaped CI
and PR payloads; it needs a numbered claim for discussion comments. Numbered
claims need branch or commit scope for CI.
Branch scope misses bare commit-status events; the full current commit SHA
covers all six CI event shapes for that commit.

Coverage hints after successful session subscriptions explain these gaps
without adding claims or guessing associations from branch names
([agent-box #981](https://github.com/defangdevs/agent-box/issues/981)).

Following a PR across merge is a separate receiver capability tracked in
[local-channels #62](https://github.com/defangdevs/local-channels/issues/62).
The transition must claim the exact merge commit SHA with a bounded lifetime;
it must never claim the moving default branch. Until that transition exists,
the agent must explicitly subscribe to the merge SHA for post-merge CI.

## Overlapping rules

The first accepting entry in subscription order wins, including wildcard
and unnamed entries. A later, more specific topic does not automatically
win. Updating a watch keeps its position. Prefer non-overlapping predicates;
when migrating an existing broad watch, remove or narrow it before expecting
later named rules to receive those same events.

The dispatcher still suppresses a new spawn when a live session claims the
object. It batches by repository plus spawn configuration, so events choosing
different profiles cannot be combined into one worker's batch.

## Policy and profile resolution

The topic-keyed `webhook.watchPolicy` governs only unnamed watches. Named
watches retain independent predicates across receiver restarts. The settings
editor changes only the profile for unnamed watches, preserving any declared
policy; named watches can edit both events and profile.

The effective profile is resolved by the spawn wrapper: valid watch profile,
then valid box-wide hook profile, then the default agent. A missing profile
is reported and falls back; it does not drop deliveries. Settings previews
and profile-usage reporting resolve by both topic and name, using the same
wrapper as actual launches.


## Acceptance acknowledgments

Proposed in [agent-box #978](https://github.com/defangdevs/agent-box/pull/978)
and [local-channels #112](https://github.com/defangdevs/local-channels/pull/112).

Put the pickup acknowledgment in deterministic delivery logic and the outcome
reply in the worker prompt. Receipt into the ingress spool means the box has
retained an event; it does not mean a worker has taken it. The acceptance point
is a successful spawn command or a successful last-inch delivery to a session
with a positive include claim. An offline inbox, broad observer, failed queue
call, or deferred/failed spawn is not an acknowledgment point. A reaction means
dispatch accepted the work, not that the model has started or finished it.

`LOCAL_WEBHOOK_ACK_CMD` names one executable, with no shell parsing. The adapter
receives `{ "envelope": <verified source envelope>, "target": <session key or
"dispatch"> }` as JSON on stdin. Every coalesced batch item keeps its own
envelope, including through recovery. The optional hook has a ten-second bound;
failure is logged and cannot retry already accepted work. There is no separate
durable reaction retry queue. Configure receiver and session-peer processes;
older peers continue delivering without running the new hook.

The adapter owns credentials, source-specific target validation and remote
idempotence. The proposed agent-box adapter uses GitHub's per-account/target
reaction uniqueness for `eyes`, deriving API paths from validated IDs rather
than payload URLs. A submitted review is acknowledged on its own inline
comments, since GitHub has no review-summary reaction endpoint.

The hook is source-neutral; the first adapter is GitHub-only. local-slack
already supports a configured intake acknowledgment when a mention or ready
reaction asks for work. Moving that signal to worker acceptance later requires
a Slack adapter using channel/timestamp identity and bot credentials, with
`already_reacted` treated as success and coordination with the existing intake
reaction. Preserve Slack's write policy and thread context for outcome replies.

## Tagged inbound email

[PR #995](https://github.com/defangdevs/agent-box/pull/995) accepts nonempty
`+tag` suffixes for enabled Linux users and email domains. A tag does not
select another Linux account, a session, or a delivery command. The MDA
checks the base user/domain again before handing the message to that user's
bus.

Keep the full envelope recipient as the email topic key. Thus
`user+github@host` routes as `email:user+github@host`, while
`email:user@host` still matches only untagged mail. This gives existing
exact subscriptions a stable meaning and lets tags select different
profiles. Subscribe to each full tagged address; payload predicates may
also check `recipientTag`, `baseRecipient` or full `recipient`.

The first `+` separates the tag; subsequent plus signs belong to the tag.
The retained payload contains all three fields, with an empty
`recipientTag` for untagged mail. The adapter normalizes the base address
and preserves the tag supplied by OpenSMTPD. Like every envelope field, a
tag is sender-controlled routing data rather than proof of identity.

See [the email guide](https://github.com/defangdevs/agent-box/blob/master/docs/email.md)
for configuration and subscription examples.
