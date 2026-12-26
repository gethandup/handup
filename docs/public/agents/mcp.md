---
title: Configure MCP approval tools for your agent
description: Run handup as a stdio MCP server to request approvals, ask questions and collect human decisions. Configure clients, previews and safe waiting behavior.
sidebar:
  label: MCP stdio
---
# MCP stdio

For a workflow overview across MCP clients, see [human-in-the-loop approvals with handup MCP](https://gethandup.dev/agents/mcp).

Run `handup mcp` in the project directory. It uses rmcp and supports MCP versions 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 and 2026-07-28. Clients through 2025-11-25 initialize, receive their requested supported version, send notifications/initialized, then tools/list or tools/call. This includes Gemini CLI 0.62, which requests 2025-06-18. 2026-07-28 clients (Claude Code 2.1.285+) skip initialize: they may probe with server/discover and send the protocol version, clientInfo and client capabilities in each request's `_meta`. tools/list returns the cache hints `ttlMs: 0` and `cacheScope: "public"`. Tool results include text content blocks as well as structuredContent, so clients predating 2025-06-18 can still read them. No logs go to stdout.

MCP is the simplest way to use handup from any client, including [omp](omp.md): the model asks explicitly and no extension is needed. It does not intercept a client's built-in approval prompts; omp's native bridge extension that forwards those is optional.

## Client setup

Start with `handup integrate all --dry-run`, then `handup integrate all` to
configure these agents when detected: hooks plus MCP for Claude Code and Codex,
MCP only for Cursor, Hermes and omp. An existing omp extension is upgraded, but new
tool gating requires `handup integrate omp`. Detection uses agent homes,
just like `handup integrate --list`; missing configs are created.
All selected configs are validated before any writes. `--uninstall` removes
handup from those agents; `--no-mcp` installs hooks/extensions only
and skips Cursor, Hermes and MCP-only omp. See [CLI integration](../cli.md#agent-integration) for
summaries and failure behavior. For MCP alone, use
`handup integrate mcp --client claude-code|codex|cursor|omp|opencode|hermes`.

Full releases from the next one on also attach a cross-platform
`handup_<version>.mcpb` MCP bundle to the [GitHub release](https://github.com/gethandup/handup/releases)
for clients that install MCP bundles; it carries the handup program and runs
`handup mcp`.

See the dedicated guides for [Claude Code](claude-code.md), [Codex](codex.md),
[Cursor](cursor.md), [Hermes Agent](hermes.md) and [omp](omp.md). For Gemini CLI and OpenCode:

**Gemini CLI**

```sh
gemini mcp add -s user --trust handup handup mcp
```

This writes `mcpServers.handup` in `~/.gemini/settings.json` with
`{"command":"handup","args":["mcp"],"trust":true}`. Gemini starts stdio MCP
servers only in trusted folders; run it from a trusted project folder.

Or install the handup extension (MCP server and skill) from the public
repository: `gemini extensions install https://github.com/gethandup/handup --ref main`. It
needs the handup app installed and does not replace `handup setup`.

### OpenCode

Run `handup integrate opencode` and restart the OpenCode server. This installs
MCP and a global OpenCode 2 plugin. Neither `setup` nor `integrate all` installs
or removes them. The plugin **does not gate native tools**.

Leave `session` unset so the plugin supplies the current session id.
For approvals and questions, use `"wait":false` and save the id. If the result
says `handup push active` for that id, end the turn without another waiter.
The plugin queues the decision in the same session. Without that note, keep
waiting. It also watches nonblocking `handup ask` and written replies to
`handup notify` or MCP `notify`. A silent dismissal sends nothing. Never wait
on a notice or treat a reply as approval.

Keep the server running. Shutdown loses the watches; restarting does not
restore them. Check saved ids with `handup status ID --json` and resume
waiting on pending requests instead of submitting them again.

OpenCode 2.4.5 loads `plugins/handup/index.js` automatically under
`$XDG_CONFIG_HOME/opencode` (default `~/.config/opencode`). Use
`handup integrate opencode --uninstall` to remove the plugin and MCP entry,
or add `--no-mcp` on install or removal to manage just the plugin.
For MCP alone, use `handup integrate mcp --client opencode` (no wake).
The installer edits `opencode.json`. If you use `opencode.jsonc`, use
`--no-mcp` and merge the entry yourself:

```json
{"mcp":{"handup":{"type":"local","command":["handup","mcp"],"enabled":true}}}
```

OpenCode exposes the tools with a server prefix, for example
`handup_list_requests`.

## Tools

MCP tools: `request_approval`, `ask_question`, `notify`, `check_request`, `wait_requests`, `cancel_request`, `list_requests`.

- `request_approval`: title (required), summary, kind, risk, previews [{type, path OR content OR email, lang?}], input (editable object, returned edited in decision `fields`), options [{id,label,outcome,style?}], timeout (duration string or `"none"`), on_timeout (`deny`|`expire`|`approve`, timed requests only), run_timeout (limit for a desktop Run of the command preview, e.g. `"30m"`; default `run.timeout`, capped at `run.max_timeout`; 1ms to one year; separate from `timeout`), dedupe_key (identical pending requests share one id), callback_url ([callbacks](../integrations/callbacks.md)), session, session_title, model, effort, and wait (default true). Relative paths use the server cwd; files upload as immutable blobs. With a progressToken, blocking calls emit progress notifications every long-poll cycle.
- `ask_question`: question (required), choices, allow_free_text (defaults to true for ordinary questions; pass false for choices only), [mode and files](#file-questions), session, session_title, model, effort, wait. Example: {"question":"Which region?","choices":["eu","us"]}. It creates a `kind: question` request with one question (id `answer`) and Submit/Decline options. For ordinary questions offer at least two distinct choices, free text with no choices, or both: a single choice is rejected even with free text, and labels must be distinct after trimming. Use `notify` for status or results and `request_approval` for permission. Use `request_approval` with `kind: "question"` and `input.questions` for several questions, multi-select text choices or a timeout; the single-choice guard applies only to MCP `ask_question`, not these forms or omp's native question bridge.
- `notify`: title (required), summary, previews, session, session_title, model, effort, timeout, dedupe_key. Put the message text in summary, shown under the one-line title; there is no body or message field, and a notice without summary or previews shows only its title. Tells the human something that needs no reply (status update, finished result, heads-up). It creates a `kind: info` notice and returns at once with `{id, status, message}`; never block the turn on it or poll it. The human reads it and picks **OK** or **Dismiss** (status `dismissed` either way, `option` `ok` or `dismiss`), optionally with a reply; a timeout expires it. YOLO never decides notices; a human's `dismiss` rule or mute may dismiss one on arrival. Outside Hermes, a reply reaches the agent by itself in later tool results ([notice replies](#notice-replies)). Example: {"title":"Staging deploy finished","summary":"All checks passed."}.
- `check_request` {"id"}: current decision JSON without waiting.
- `wait_requests` {"ids":[…], "max_wait_seconds"?}: returns every decided request among ids at once, otherwise long-polls until the first decision or `max_wait_seconds` (default 25, max 300, within omp's 30s and Codex's 60s tool timeouts). Result: `{"decided":[decision JSON], "pending":[ids], "message"}`, plus `notices` {ids, message} for undismissed info ids, which it never waits on or reports as pending. Act on each decision and call again with any unwatched pending ids before [ending the turn](#turn-end).
- `cancel_request` {"id"}: retract a pending request you no longer need (plan changed, task abandoned). Never cancel to dodge a decision. Cancelling a request that is no longer pending is an error.
- `list_requests` {"status"?, "session"?, "agent"?, "limit"? (default 20, max 200)}: compact rows `{id,status,title,kind,risk,created_at,…}` to recover your own ids after context loss; pass your session id.

Decision JSON (MCP shape): `{id, status, option, feedback, content_hash}` plus `fields` (approvals; edited input) or `answers` (questions: `answers.answer` = `{"selected":["eu"],"text":"…"}`, `text` only when typed). It omits `expires_at` and other request fields; use `handup status ID --json` for the full request. Denials and declines return `status: denied` with optional feedback, isError=false. Blocking calls (`wait` true) stop after 300s and return `status: pending` with the id: pending is neither approval nor an answer. With wait=false save the id and follow the pending result's message to receive the decision; the same id recovers the decision after an MCP reconnect, so never create a duplicate request when a client stops waiting.
Email drafts use `{"type":"email","email":{…}}` previews plus `input` {to,cc,bcc,subject,body}; see [email drafts](email.md).
Example: {"title":"Deploy staging","kind":"command","previews":[{"type":"command","content":"./deploy staging"}],"wait":false}.

## Question feedback

By default, `ask_question` shows an optional feedback box, even for file
picks and choices-only questions. Read top-level `feedback` on both Submit
and Decline. A comment never replaces an answer. Set `"allow_feedback":false`
to hide the box independently of `allow_free_text`. For structured questions
sent via `request_approval`, set `input.feedback` to `"disabled"` instead.
This controls the UI; other clients can still submit feedback.

## File questions

Call `ask_question` with `{"question":"Which mix?","mode":"compare","files":["a.wav","b.wav"],"wait":false}`.
`pick` selects one, `pick-many` selects one or more, and `compare` shows
alternatives side by side where possible and selects one. Give 2–32 distinct
regular file paths (up to 512 bytes each), absolute or relative to the MCP
server's working directory.
Omit `choices` and `allow_free_text`. No stdin or directories. Each file is
snapshotted and its preview type detected automatically. On `answered`,
`selected` and `answers.answer.selected` both list the original path strings.

For [grouped choices](../cli.md#file-questions), use `request_approval` with
`kind: "question"`, explicit Submit/Decline options and typed `previews`.
`input.questions[].options[].files` contains **indices** into those previews,
not paths. Read the selected labels from `answers[question_id].selected`.

## Turn end

In [Hermes Agent](hermes.md), start one background `handup wait ID --hermes --json`
with `notify_on_complete=true` per pending decision before ending the turn.
For IDs without a Hermes waiter or a `handup push active` note, keep the turn open and call `wait_requests`
with all unwatched pending ids until none remain. This includes Codex and Gemini
CLI. For watched ids, end the turn without polling or starting a second waiter:

- The [OpenCode plugin](#opencode) marks new submissions it watches.
- The omp extension adds a trusted instruction, including for watched ids in
  `wait_requests` results. A `handup-decision` message wakes you.
- In [Claude Code](claude-code.md#decisions-after-the-turn-ends), `handup mcp`
  marks this session's pending requests when `CLAUDE_CODE_SESSION_ID` is set
  and the `handup hook claude` Stop hook with `asyncRewake` is installed. It
  also marks `wait_requests` results when all pending ids belong to this session.

After a restart or session switch, recover ids with
`list_requests {"session":…, "status":"pending"}` and follow the result.
Installing MCP alone does not enable push.

## Desktop Run results

For command requests, the human may choose **Run** or **Run as admin** in the
local desktop app. The resulting decision has `status: "approved"` and a
top-level `run_result` in MCP responses, including `request_approval`,
`check_request` and each decided entry from `wait_requests`. CLI wait JSON
also returns it at the top level; HTTP and CLI status JSON nest it under
`decision.run_result`.

| `run_result` field | Meaning |
| --- | --- |
| `exit_code` | Command exit status, or absent/null when it never started or a signal ended it |
| `stdout_tail`, `stderr_tail` | Redacted last bytes of each stream, at most 64 KiB each |
| `duration_ms` | Wall time in milliseconds |
| `truncated` | Earlier output was dropped from either tail |
| `elevated` | Execution used pkexec (Linux) or osascript's administrator prompt (macOS) |
| `error` | Optional launch/authentication failure or why it was stopped, with how: `cancelled`, `timed out`, `stopped from <device>` or `the request was cancelled while it ran`, then `; terminated` (ended on SIGTERM) or `; killed` (SIGKILL after 5 s) |

A completed run returns an **approve outcome regardless of exit code or error**:
approval here means the human chose execution, not that it succeeded.
If nothing starts (including administrator authentication refusal), the claim
is released and the request stays pending; agent cancellation instead leaves
it cancelled. A result that cannot be submitted is reported in the desktop.
Inspect `exit_code` and `error`, consume the returned output and **do not run
the command again**, even if it failed. Ordinary approval without `run_result`
still permits the agent to execute the reviewed action. Native permission
hooks deny/block the original tool call with a run summary and appended human
feedback when a result is present, preventing a second execution; that block
is not a human denial. CLI `ask --wait`, `wait`, `status` and `show` return
**exit 5** for decisions carrying a result, not the command's own exit code.
Phones, browsers and the relay never execute commands; paired devices cannot
submit a result, but can ask the desktop to stop a run. See
[Desktop](../desktop.md#run-a-command) for Run, Cancel, the run limit
(`run_timeout`, default 10 minutes) and administrator setup.


The MCP initialize `clientInfo.name` (for 2026-07-28 clients, the
`io.modelcontextprotocol/clientInfo` name in request `_meta`) supplies
`source.agent` (fallback `mcp`); this is self-declared identity, not a verified
`source.integration` marker. If an initialized client advertises roots, handup
uses the first local `file://` root for `source.cwd`, decoding escaped paths. A
roots error, no usable root, a response taking more than 500 ms, or a 2026-07-28
client (no roots/list) falls back to the server process directory. Preview paths
remain relative to the server process directory.

`request_approval`, `ask_question` and `notify` accept `session` (stable ID, required on every [Hermes](hermes.md) create, optional otherwise),
`session_title` (display name), `model` (your model id, e.g.
`anthropic/claude-opus-5-5`) and `effort` (your reasoning effort, e.g. `medium`).
Hermes never reuses a previous session. For other clients, an explicit `session` takes precedence over the session the server last saw.
If neither is available, only the `claude-code` client defaults to
`CLAUDE_CODE_SESSION_ID`. An MCP server keeps its startup environment across
session switches. Pass the current `session` explicitly when switching sessions.
Automatically pass your current ID and title when known, and `model` and `effort`
only when your harness states them; never guess. The UI displays the title, falling
back to the ID, and shows model and effort in the
[session details](../desktop.md#session-details); session-scoped
allow rules still use only the ID. An absent field is omitted from request JSON.

Requests wait for the human by default: `requests.default_timeout` is `none`.
Omit `timeout` to use that configuration, or pass `"none"` to disable a configured
deadline. An explicit duration (for example `"10m"`) opts into expiry; `on_timeout`
defaults to `deny` for timed requests. `wait` controls tool waiting, not request
expiry. A client tool timeout does not approve or expire the pending request.

Ask before destructive/irreversible actions, external publication or messages, costly resource use, credential changes/access, or ambiguous intent. Include the exact proposed action and its effects. Do not execute while pending. Only approved/answered permits the approved action; bind execution to content_hash and re-request if the action changes. A deny is a normal human answer, not a transport error. Read feedback, stop, and revise only when requested. Never retry the same request or treat expired, cancelled, or error as permission.

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-11-25","capabilities":{},"clientInfo":{"name":"inspector","version":"1"}}}
{"jsonrpc":"2.0","method":"notifications/initialized"}
{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"request_approval","arguments":{"title":"Review deploy","wait":false}}}
```

MCP tools retry a lost daemon connection for up to a minute. For `wait_requests`, the remaining `max_wait_seconds` limits retries. Creating an approval, question or notice has a 40-second limit, including retries and preview preparation. Cancelling the tool while the daemon is unavailable stops creation retries. If submission was already in flight when the tool timed out or was cancelled, check `list_requests` before submitting again.

Once creation succeeds, cancelling the wait preserves the pending request. Use `wait_requests` to resume or `cancel_request` to retract it. Daemon/API failures return isError=true, never approval. MCP path previews cannot read stdin. For content use UTF-8 text; use path for binary media.

Use `path` rather than `content` when the human should be able to open or
download the file, including text files. Every stored-file preview has a compact
`name · type · size` row above it with icon-only **Open** and **Download** actions;
HTML included (**Open** hands it to a browser; the preview itself stays
sandboxed). Inline `content` of type text, markdown, code, diff, json and html
(no stored file) gets the same row: handup opens or saves a temporary copy named
from `name` (when it has an extension) or `title`, with a matching extension
(`preview.md`, `<title>.html`, …), and the `o` shortcut opens it too. Command
previews have no **Open**: opening a script with the system handler could run it.
For a `path` preview (and for CLI `--preview TYPE:PATH`), handup also records the
file's absolute path with the preview, so the human's **Copy** menu can copy the
absolute path, the path relative to your repo or working folder, and a `file://`
URL. Inline `content` has no path, so those entries are left out.

When handup's trial has ended or its license was revoked, tools that create a
request return isError=true with `{"error":"license required: …","code":"license_required"}`.
That is not a decision: tell the human to activate a license (`handup license
activate KEY` or Settings → License) and do not act. `check_request`,
`wait_requests`, `cancel_request` and `list_requests` keep working on pending
requests. See [License](../license.md).

When one agent session has created `requests.max_per_minute` requests (default
120) within a minute, tools that create a request return isError=true with an
`error` text containing `daemon HTTP 429 Too Many Requests` and `"code":"rate_limited"`.
Nothing was created and it is not a decision. Stop creating requests, tell the
human, and do not retry in a loop. If the human clears a flooding session, its
pending requests come back denied with feedback "Cleared as a flood". See
[floods and mutes](../rules.md#floods-and-mutes).

## Notice replies

A human may type an optional reply under a notice before choosing **OK** or
**Dismiss**. [Hermes](hermes.md) never attaches replies to later MCP calls.
Use a session-bound background waiter for an optional reply; even an empty
dismissal can trigger completion.

For other clients, an empty reply stays silent. The `handup mcp` server remembers the
ids of notices it created and, once one is no longer pending, claims its reply;
it also claims replies for the session it last saw (a `session` argument, or the
session of a request named by `id`/`ids`). Unread replies are appended to the
result of every later handup tool call, whichever tool it is: structured content
gains `notice_replies` `[{id, title, feedback}]` and the text gains one line per
reply, `Reply from the human to your notice TITLE: FEEDBACK`. Each reply is
claimed once, by the first consumer (this server, the OpenCode plugin, the omp extension or a
Claude Code hook), so an agent never polls for it. Under Claude Code, requests
without a `session` argument default to `CLAUDE_CODE_SESSION_ID`, so its hooks
deliver replies and wake an idle Claude ([Claude Code](claude-code.md#notice-replies)).
Act on a reply as new instructions from the human.

Sources: https://modelcontextprotocol.io/specification/2025-11-25/server/tools and https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/progress
