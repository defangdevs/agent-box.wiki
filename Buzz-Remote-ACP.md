# Buzz as router, Agentbox as remote native-agent compute

Decision and compatibility spike for
[agent-box#300](https://github.com/defangdevs/agent-box/issues/300), 2026-10-16.
This is distinct from [#205](https://github.com/defangdevs/agent-box/issues/205)'s
relay hosting and possible webhook ingress. It does not adopt the durable
conversation routing work as a prerequisite for fresh Buzz-owned ACP sessions.

## Ownership

Buzz owns identity, admission into its channel/thread SessionScope, and its
existing ACP session start/reuse behavior. One Buzz identity/runtime registration
maps to one Agentbox profile. Agentbox runs that profile's native harness through
an existing ACP adapter. Native harnesses own model calls, tools, auth and history.

No additional semantic router, old-session selection, cross-restart binding,
transcript migration, tmux scraping or idle lifecycle policy belongs in this spike.
One ACP worker can host several sessions; a runtime registration is not an alias
for a pre-existing Agentbox tmux session.

## Evidence

At Buzz `7852b1670c7588875fc43ef2613c8348893d5ab6`, Desktop's custom runtime is a
spawn specification for the ACP child under `buzz-acp`. The pool reuses sessions
by SessionScope (default channel policy, optional thread policy, DMs always
conversation-scoped). The existing trusted Unix `BUZZ_ACP_LAUNCH_PREFIX` preserves
the actual adapter identity and wraps worker launches. It does not transport
execution context or guarantee remote process cleanup.

A disposable real loopback-SSH proof exercised Codex ACP 2.2.2/native 0.162.1 and
Claude ACP 0.91.0/native 2.1.296, using Buzz-shaped requests and private native
credential copies. Both accepted Buzz's requested protocol 2 and answered with
protocol 1, streamed updates, used native shell tools, remembered a token in the
same session, created a second distinct session, and returned cancelled on cancel.
EOF and killed-SSH cleanup stopped all three observed processes per adapter.
Separate focused tests checked large bidirectional payloads, stderr separation,
exit status and a TERM-resistant descendant. Unauthorized keys and commands failed.

This proves protocol/transport compatibility, not a Buzz Desktop/relay round trip
or second-host deployment. OpenCode model turns were not tested; #862 remains the
source for its limited native/ACP lifecycle evidence.

## Smallest credible boundary

Use an authenticated non-PTY SSH stream, strict host-key checks, a dedicated key
pinned to a fixed profile launcher, and remote process supervision. Keep logs off
stdout; preserve JSON-RPC IDs, notifications, permission callbacks and stopReason.
Disconnect is not successful completion. Do not retry uncertain prompts in the
transport; preserve Buzz's existing recovery semantics.

Native profile arguments are not adapter arguments. Codex's model/effort can be
passed to native App Server; the current profile resolver warns that Codex
SYSTEM_PROMPT is unsupported, so fail clearly or use native AGENTS.md. For Claude,
the tested working path is existing `session/new` SDK metadata for model/effort
and an explicit composition of profile and Buzz system-prompt append text. A naive
native CLI flag wrapper lost the profile prompt and broke an auth-status probe.
No new LLM harness is needed.

Buzz must resolve a remote launch context: remote cwd, tool/MCP paths, required
identity/relay environment, ephemeral Git signing/helper files and managed skills.
Its local absolute paths do not become remote files by crossing SSH; a remote
chdir does not rewrite `session/new.cwd` or the cwd in standing instructions.
Broad environment forwarding is neither sufficient nor an appropriate contract.
Discovery and replacement workers need the same context. Remote authentication
must be provisioned remotely; local terminal-auth UI is not proof of it.

The concrete upstream patch and launch-contract proposal are retained with #300.
Posting them to Buzz was refused by the available GitHub token. Related upstream
discussions are [block/buzz#5282](https://github.com/block/buzz/issues/5282) and
[the cwd discussion #3822](https://github.com/block/buzz/issues/3822).
Agentbox should resolve a fixed profile and apply native resource/admission
controls; local-channels has no role in this ACP transport path.

## Trust and status

An SSH forced command restricts which launcher runs, not the authority of ACP
MCP commands and native tools. The caller is trusted to execute as the remote
Linux user. Profiles are scoping, not isolation; see [Users-vs-Sessions](Users-vs-Sessions).
Buzz normally auto-approves allow_once permission callbacks, so this is not a
human approval boundary either.

The proof is not shipped. It bypasses Agentbox capacity/registry admission and
does not contain deliberately detached processes in a cgroup. No production PR
was opened for the fixture. Production integration needs the resolved launch
context, resource admission/containment, and a declared profile-vs-Buzz model
selection policy. These are explicit launch concerns, not permission to add a
second routing or durable session authority.

Full report and sanitized executable evidence are linked from #300.

## Wrap-up (2026-12-16): spike closed, not shipped

The Buzz spike is finished. What remains in the repo is `agent-box-acp` and
[the ACP topic guide](https://github.com/defangdevs/agent-box/blob/master/modules/agent-box-guides/topics/acp.md)
as merged in #871. Learnings that were not yet written down:

- **Replies need Buzz's local MCP helper.** Buzz 0.5.28 injects a machine-local
  `buzz-dev-mcp` command. It owns the `buzz messages send` path that signs and
  publishes the model's reply. A macOS path cannot run on Linux, and dropping the
  helper gives sessions whose answers never return to Buzz. `--allow-mcp` works
  but trusts every requested MCP path.
- **Fix attempted (#879, reverted by #889, redone as draft #892):** build
  `buzz-dev-mcp` from the pinned v0.5.28 source and map only that one command to a
  validated absolute executable on the box; keep all other MCP servers refused.
  Focused tests and the native checks passed. The live check (a Buzz message
  reaches remote Codex and its signed reply returns) was **never run**, so the
  change was not merged.
- **ARM boxes cannot use Buzz's Linux release package** (x86-only), so the helper
  must be built from source on aarch64.
- **Process lesson:** a PR marked draft "until the live test passes" was merged
  early (#879) and had to be reverted (#889). Keep the merge gate in the PR body
  and do not mark such PRs ready before the live test.
- **Status:** the live Buzz round trip is the open question. Revisit #878/#892
  only if someone wants to run Buzz against a box again.
