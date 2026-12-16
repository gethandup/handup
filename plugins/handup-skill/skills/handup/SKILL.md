---
name: handup
description: Human approval for consequential agent actions. Use before destructive, published, costly, credential-related, or ambiguous actions; not routine read-only work.
---

# handup

Ask before destructive/irreversible actions, external publication or messages, costly resource use, credential changes/access, or ambiguous intent. Include the exact proposed action and its effects. Do not execute while pending. Only approved/answered permits the approved action; bind execution to content_hash and re-request if the action changes. A deny is a normal human answer, not a transport error. Read feedback, stop, and revise only when requested. Never retry the same request or treat expired, cancelled, or error as permission.

## Before using handup

This skill supplies instructions and offline reference docs, not the handup
binary, daemon, MCP server configuration or native hooks. Use MCP when its tools
are available; shell-capable agents can use an installed `handup` CLI. If neither
is available, stop the consequential action and report the missing setup.
Installing a skill alone does not intercept any tools.
`handup skill install` installs the offline, version-matched copy bundled with the CLI.

## Workflow

1. Describe the exact action, scope, risk, rollback, and reason in title/summary. Remove secrets from previews.
2. Snapshot the evidence the human needs (diff, command, draft, file) as previews.
3. Wait for the human, or save the id and keep waiting on it. Do not execute while pending.
4. On deny, read feedback and stop. A revised request must materially address feedback and have a new content hash. Never resubmit unchanged.
5. On approval, check `run_result` first: if present the desktop app already ran the command, so consume it and do not run again, even on failure. Otherwise apply returned `fields` (human edits) and execute only the reviewed action. Report failures honestly.

## Never self-approve

These are the human's controls. Never use them on your own requests, and never
change them to make your requests pass, even when a command is available to you:
`approve`, `deny`, `answer`, scoped allow (`--scope`), `yolo`, `rules`,
`decide:`/`exec:` hooks in `config.yaml`, `remote`, `pair`, `devices`, `tokens`,
`storage clean`, `mute`, `unmute`, `flood clear`, and the `requests.*` /
`notifications.burst.*` limits. Approval comes only from the returned decision.

## MCP

**[Hermes Agent](references/docs/public/agents/hermes.md):** `handup integrate hermes` adds MCP only
in `~/.hermes/config.yaml`. Read `HERMES_SESSION_ID` in this turn's terminal and
pass its exact value as `session` on every MCP approval, question and notice.
The shared server never reuses a session or appends replies. CLI `ask` and
`notify` with `--agent hermes` read the ID automatically. Use `wait:false`
for decisions. For every pending decision and each notice whose optional
reply should wake this chat, start one
`terminal(command="handup wait <id> --hermes --json", background=true, notify_on_complete=true)`
in this session before ending the turn. If completion notifications are off,
keep waiting for decisions via MCP. Dismissal can also wake you; neither
completion nor a notice reply grants permission.

Tools: `request_approval`, `ask_question`, `notify`, `check_request`, `wait_requests`, `cancel_request`, `list_requests`.

- `request_approval`: `title` (required), `summary`, `kind`, `risk`, `previews` [{type, path OR content OR email, lang?}], `input` (editable; edits return in `fields`), `options`, `timeout`, `on_timeout`, `run_timeout` (limit for a desktop Run of the command, e.g. `"30m"`; default 10m, capped by the daemon; 1ms to one year), `dedupe_key`, `session`, `session_title`, `model`, `effort`, `wait`. Example: `{"title":"Deploy staging","kind":"command","previews":[{"type":"command","content":"./deploy staging"}],"wait":false}`.
- `ask_question`: `{"question":"Which region?","choices":["eu","us"]}`; `allow_free_text` defaults to true for ordinary questions (pass false for choices only). Submit returns `status: answered` with `answers.answer` = `{"selected":[…],"text"?}`; Decline returns `denied`. Ask only when you need the answer; never offer a lone OK choice (a single choice is rejected) to report something. Choice labels must be distinct after trimming.
  For files instead: `{"question":"Which mix?","mode":"compare","files":["a.wav","b.wav"]}`. Use `pick` or `compare` for one, `pick-many` for one or more. Supply 2–32 distinct regular paths relative to the server or absolute; omit choices and free text. On `answered`, `selected` lists the original paths. For [grouped choices](references/docs/public/cli.md#file-questions), option `files` holds zero-based preview indices; read selected labels from `answers[question_id].selected`.
- `notify`: `{"title":"Staging deploy finished","summary":"All checks passed."}` (`title` required; `summary`, `previews`, `session`, `session_title`, `model`, `effort`, `timeout`, `dedupe_key`). Put the message text in `summary`, shown under the one-line title; there is no `body` or `message` field, and a notice without `summary` or `previews` shows only its title. Use it for status updates, finished results and heads-ups that need no reply. It returns at once; the human picks OK or Dismiss, both recorded as `dismissed`. Never block the turn on a notice or poll it; `wait_requests` lists notice ids under `notices`, never as pending. The human may add an optional reply: outside Hermes, it arrives by itself in later handup tool results (`notice_replies` plus a line `Reply from the human to your notice TITLE: FEEDBACK`), live with the omp extension or OpenCode plugin, or via Claude Code hooks, which wake an idle Claude (under Claude Code, `session` defaults to Claude's session; no need to pass it). Treat a reply as new instructions from the human.
- Short client timeouts (omp, Codex, Claude Code): pass `"wait":false` and save the id; then obey the pending result: with a push note (the OpenCode plugin's, the omp extension's, or Claude Code's when its Stop hook is installed), end the turn and the decision wakes you; otherwise call `wait_requests {"ids":[…]}` until `pending` is empty before ending the turn (Codex code mode: run it in `functions.exec` with `yield_time_ms: 1000` so the human can message between waits; see `references/docs/public/agents/codex.md`). Pending is neither approval nor an answer; the same id recovers the decision after a reconnect, so never create a duplicate.
- `check_request` reads status without waiting; `list_requests` recovers ids after context loss; `cancel_request` retracts a request you no longer need, never to dodge a decision.
- Decision JSON: `{id, status, option, feedback, content_hash}` plus `fields` or `answers`. Denials return isError=false; daemon/API failures return isError=true, never approval.
- MCP tools, permission hooks and `handup wait ID` retry a lost daemon connection for up to a minute. MCP creation has a 40-second limit, and the remaining `max_wait_seconds` limits retries for `wait_requests`.
- Requests wait for the human by default; a client tool timeout approves or expires nothing.

## CLI

```sh
handup ask --title "Deploy staging" --command './deploy staging' --risk medium --wait --json
handup ask --title "Review changes" --kind edit --git-diff --wait --json
handup ask --pick a.png b.png --wait --json   # or --pick-many / --compare
printf '%s' "$REQUEST_JSON" | handup ask --request - --wait --json   # full request JSON; content flags (--title, --kind, --option, ...) are rejected
handup notify --title "Deploy finished" --summary "All checks passed"   # notice, returns at once
handup wait ID --json      # or: status ID --json, cancel ID --json, show ID --json
```

`ask` and `notify` use the calling agent's session when its shell exports a
recognized ID. Flags override request JSON, which overrides the environment.
A recognized agent name or alias limits lookup to its own session variable.
For example, `--agent omp-coding-agent` keeps that name and uses `PI_SESSION_ID`.
For a custom agent, supply the session explicitly. With only `--session`, the
CLI adds the detected agent only when its session ID matches. OpenCode exports
`OPENCODE_SESSION_ID`. On Linux, the CLI checks nesting when several IDs are set.
See [request source](references/docs/public/cli.md#request-source).

Previews: `--preview a.png b.wav` auto-detects regular files; `--preview TYPE:PATH` (repeatable) for text, markdown, code, diff,
files, json, html, image, video, audio, file, pdf, email; `--preview -` reads
text from stdin; `--git-diff` and `--command` snapshot a diff or command.
Submitting never executes a command.

Agent commands: `ask`, `notify`, `wait`, `status`, `cancel`, `ls`, `show`, `schema`,
`log`, `doctor`, `demo`, `version`, `help`. Setup (only when the human asks):
`serve`, `service` (install, uninstall, status), `setup` (`--dry-run`), `mcp`, `hook`, `hooks` (list,
test), `integrate`, `skill` (install, uninstall), `prompt`, `completion`, `config` (init, show, path, edit,
get, set, unset, toggle, keys, validate), `uninstall`. Human-only: `approve`, `deny`, `answer`,
`delete` (permanent request/audit removal), `stop` (a desktop Run), `ui`, `report`, `inbox`, `rules` (list, test, rm), `storage` (clean), `remote` (tailscale, tunnel, off), `pair`, `devices`
(list, disable, enable, mute, unmute, scope, revoke), `tokens` (create, list,
revoke), `yolo`, `flood` (bare lists; `clear`), `mute`, `unmute`, `update` (replaces the binary; `--check` reports only). Run `handup help COMMAND` or read the CLI reference for flags.
For config, prefer `handup config get KEY --json`, `set` and `unset` (all
validated; invalid writes nothing) over hand edits, and run `handup config
validate` after any hand edit. `config show --effective --json` lists every
setting with its source.

Human cleanup: `handup delete ID... [--yes] [--json]` permanently removes
pending/resolved requests, their audit rows and unshared preview files.
Pending requests cancel first, so agents already waiting hear `cancelled`,
never approval. It confirms on a terminal; non-TTY requires `--yes`. JSON is
`{deleted, missing}`, not a Request. There is no Undo. Agents use `cancel` to
retract unneeded requests without erasing their audit, not `delete`.

For human-run bulk cleanup, `handup storage clean history --agent codex --kind
info --older-than 7d` removes only matching resolved notices, their audit rows
and unshared files. Both `history` and `files` accept exact `--agent` and
`--session` filters and `--kind approval|question|info`. See [Storage usage and
cleanup](references/docs/public/cli.md#storage-usage-and-cleanup).

Human remote setup: `handup remote tailscale` checks Tailscale before writing
config, enables remote access, restarts the daemon if needed, verifies its mode,
and prints the URL and pairing hint. Already enabled means no restart;
`handup remote off` turns the listener off without unpairing devices. On Windows,
switching a running daemon asks for a manual restart. handup never changes your
Tailscale configuration. Missing/disconnected Tailscale errors explain how to
install or connect it. `handup remote tunnel <https-url> [--preview-url <https-url>]`
(your own tunnel forwarding to `127.0.0.1:remote.port`, previews to
`remote.preview_port`; a reverse proxy must append `X-Forwarded-For`) or
`handup remote tunnel --quick` (a free Cloudflare quick tunnel run by the
daemon with `cloudflared`, which handup finds on `PATH` or in the usual install
folders; the URL changes on every daemon restart, so devices
must pair again) reaches handup from the internet without Tailscale. Both print
an exposure warning and ask y/N (`--yes` skips). Every new pairing in tunnel or
direct mode posts a notice with the device IP and revoke command.
`handup remote direct [--yes]` (automatic direct mode) reaches handup
at `https://<public IP>` without Tailscale or a tunnel: it checks the LAN
address, the router (NAT-PMP/PCP, else UPnP), the public IPv4 address and this
computer's stable global IPv6 address. IPv4 through the router comes first;
behind carrier-grade NAT, a second router or a router without port opening it
uses the computer's own IPv6 address instead (`https://[<IPv6>]`, verified by
an echo service from the same /64; IPv4 is still required, IPv6-only networks
are unsupported) and refuses only when neither works (hinting at
`handup remote tunnel --quick` or Tailscale). It shows the
exposure warning plus a Certificate Transparency notice (the Let's Encrypt
certificate makes the IP public), and asks y/N (`--yes` skips). It sets
`remote.mode: direct` with `remote.direct.accept_risk`, `remote.direct.auto` and
`remote.tls.enabled` true, clears `remote.bind`, `remote.public_url` and
`remote.tls.cert`/`key`, restarts the daemon, and waits up to 3 minutes for the
URL. The daemon listens on `::` (IPv4 too; `0.0.0.0` where IPv6 is off). Over
IPv4 it forwards router ports 443 and `remote.preview_port` and renews the
leases every 5 minutes; over IPv6 it asks the router (PCP) to let them in, best
effort, and most home routers need an IPv6 firewall rule allowing TCP 443 and
`remote.preview_port` to the computer. It renews the short-lived certificate at
half-life and posts an inbox notice when the public IP changes (devices must
pair again). Phones on the same Wi-Fi need router NAT loopback over IPv4; only
clients with IPv6 can reach an IPv6 URL. A computer with its own public IP, or
using IPv6, needs `remote.port` 443. A firewall on the computer must allow TCP
`remote.port` and `remote.preview_port` or the certificate check fails (the
command reminds). `handup remote off` removes the mappings; `handup remote
tailscale` clears `remote.tls.enabled` and `remote.direct.auto`.

With remote access off, `handup pair` on a terminal with Tailscale connected
asks **Turn on remote access over Tailscale now? [Y/n]**; Enter or **y** enables
it and continues pairing. With `--json`, no terminal or a declined prompt,
it exits telling the human to run `handup remote tailscale` first. Without
Tailscale, set it up, use `handup remote tunnel --quick`, or use `handup pair --relay` with a configured relay.
Agents never enable remote access or pair devices.

`handup doctor` checks Tailscale and whether the tailnet port answers in its
`remote` row, warning with a fix if missing/disconnected or nothing answers;
in tunnel mode the row always warns with the exposure notice, and quick-tunnel
mode adds a `cloudflared` row (FAIL if not found) and a `tunnel` row (WARN until
the daemon publishes the URL); in automatic direct mode the `remote` row warns and
a `direct` row shows the setup status (`remote_status` in `GET /v1/ui-settings`, local only).
With remote access off and Tailscale connected, doctor and the final
`handup setup` hint suggest `handup remote tailscale`, then pairing. See
[Remote access](references/docs/public/remote.md) for details.

When asked to set up handup:

```sh
handup setup           # service, detected agents in `all`, agent skill; --dry-run previews
handup integrate all   # or agents only: Claude Code, Codex, Cursor, Hermes, omp
DO_NOT_TRACK=1 npx --yes skills@1.7.0 add gethandup/handup --skill handup
handup prompt          # generic; --agent claude|codex|cursor|omp|hermes tailors it
handup ask --title "Review action" --command "echo hello" --wait --json
```

The [agent skill guide](references/docs/public/agents/skill.md) explains the
setup instructions, approval contract and offline docs provided by the skill.
`setup` installs and starts the user service (skipped without a user session),
runs `integrate all`, installs the generic skill plus Claude/Codex skills when
detected, and waits up to 5s for the daemon; it is safe to rerun and exits 4 if
any step failed. `integrate` targets are `all`, `claude`, `codex`, `hermes`, `omp`, `opencode` and
`mcp --client claude-code|codex|cursor|omp|opencode|hermes`. `all` uses the same agent-home
detection as `--list` and creates missing configs. Claude Code and Codex get hooks plus MCP;
Cursor, Hermes and omp get MCP only. Existing omp extensions are upgraded (a customized
one fails validation); add new
tool gating explicitly with `handup integrate omp`. Every selected agent is
validated before writes, with backups, diffs and per-agent summaries.
`--dry-run` writes nothing and previews valid agents after validation failures;
`--no-mcp` skips Cursor, Hermes and MCP-only omp; `--uninstall` removes installed entries.
Invalid config prevents real writes. Write failures name the file and continue
with others; a single agent can be half-written, so fix the cause and reapply.
Exit 4 means failure; no detected agents exits 0.

OpenCode 2 is separate from `setup` and `all`. `handup integrate opencode`
installs MCP and a wake plugin, not a tool gate. Restart the server after
install. Watches do not survive shutdown: check saved ids and resume waiting.

Plugin alternative (needs the handup app installed; adds the MCP server and skill
only, no hooks or permission prompts, so it does not replace `setup`/`integrate`):
Claude Code `/plugin marketplace add gethandup/handup` then
`/plugin install handup@handup`; Codex `codex plugin marketplace add gethandup/handup`
then `codex plugin add handup@handup`; Gemini CLI
`gemini extensions install https://github.com/gethandup/handup --ref main`.

## Exit codes

Blocking `ask --wait` and `wait` exit codes. Nonblocking `ask`, `status` and `show` also exit 0 while pending, so read `status` there.

| Exit | Meaning |
| --- | --- |
| 0 | approved/answered/dismissed |
| 1 | denied |
| 2 | expired/timeout |
| 3 | cancelled |
| 4 | error |
| 5 | ran in the desktop app |
| 6 | license required |
| 7 | update needs a manual step |

Exit 7 comes only from `handup update`: a newer release exists that handup
does not install itself (package manager, Homebrew or the desktop app). Agents
never run `handup update`; it replaces the binary and is the human's call.

Human-only `delete` exits 0 when every ID was removed, or 4 for missing/invalid
IDs, declined confirmation or failure. Missing IDs do not roll back found ones;
the CLI batches up to 1000 IDs, and earlier batches stay deleted on later failure.

Exit 5 means `run_result` is present, regardless of command success: inspect
`run_result.exit_code` and `error`, and do not execute again.
Exit 6 (MCP `code: license_required`) means handup refused a new request because
its trial ended or the license was revoked. It is not a decision and never
permission: tell the human to run `handup license activate KEY` or open
Settings → License, and do not act until a request is approved. Other license
commands: `handup license status|import FILE|deactivate`.
Exit 4 with `daemon HTTP 429` and `code: rate_limited` (MCP: a tool error with
that text) means your agent session created more than `requests.max_per_minute`
requests in the last minute. Nothing was created: stop creating requests, tell
the human, and fix the loop; do not retry in a tight loop. Requests denied with
feedback "Cleared as a flood" were cleared by the human; do not resubmit them.

## Read on demand

Paths are relative to this skill directory. Load the matching reference only
when its condition applies; never load the whole bundle for a routine approval.
The reference tree is generated from canonical docs; do not hand-edit it.

| Condition | Read |
| --- | --- |
| Installation, missing prerequisites, an unlisted topic or the complete guide/schema inventory | [Offline reference index](references/index.md), then the relevant guide |
| Binary/daemon setup and first request | [Getting started](references/docs/public/index.md) |
| Installing compiled binaries/packages, platform availability (including the Windows beta), checksums, updates or uninstall | [Downloads](references/docs/public/downloads.md) |
| Trial days left, activating/importing a license, activation certificate errors (`UnknownIssuer`), exit 6 or `license_required` | [License and trial](references/docs/public/license.md) |
| Printing agent instructions with the CLI, GitHub npx skill installation or supported agents | [Agent skill](references/docs/public/agents/skill.md) |
| MCP setup, every tool argument, structured multi-question forms, polling or client timeouts | [MCP](references/docs/public/agents/mcp.md) |
| OpenCode 2 plugin, MCP-only setup or missing wakes | [OpenCode](references/docs/public/agents/mcp.md#opencode) |
| Adding handup to an agent or harness without a dedicated guide (own agent loop, SDK app, framework, remote HTTP) | [Any agent or custom harness](references/docs/public/agents/custom.md) |
| Posting finished agent turns as notices (omp `integrations.omp.turn_notice`, Claude Code `integrations.claude.turn_notice`, Codex/Cursor/Gemini hooks, opencode plugins), diagnosing omp's focused-kitty-tab skip or waking an agent with a notice reply | [Agent lifecycle hooks](references/docs/public/agents/lifecycle-hooks.md) |
| Claude Code permission hooks and fail-closed fallback | [Claude Code](references/docs/public/agents/claude-code.md) |
| Hermes MCP sessions and background completion | [Hermes Agent](references/docs/public/agents/hermes.md) |
| Cursor MCP configuration | [Cursor](references/docs/public/agents/cursor.md) |
| Shell/CI execution gates and nonzero decisions | [Shell and CI](references/docs/public/agents/shell-ci.md) |
| Asking before sending an email draft, editable drafts and what to send after approval | [Email drafts](references/docs/public/agents/email.md) |
| Desktop Run (not on Windows), `run_result` fields, run limits (`run_timeout`), elevation, cancellation and stopping | [Desktop: run a command](references/docs/public/desktop.md#run-a-command) |
| Inbox/History multi-select filters, hidden-by-default Inbox search (`/`, icon; Esc/×/reset closes), cross-device Auto-handled View/Mark read or history API lists (`outcome`, `kind`, `agent`: OR within, AND across; invalid outcome/kind member returns 400) | [Desktop filters](references/docs/public/desktop.md#inbox-filters), [History/API](references/docs/public/desktop.md#history); [phone filters](references/docs/public/mobile.md#inbox-filters) |
| Human-requested deletion, Inbox/History row ⋮ menu (right-click/long-press) with Select/Delete, `x` picks, Delete/Backspace confirmation, Select all loaded, or permanent request/audit removal | [Select and delete](references/docs/public/desktop.md#select-and-delete-requests), [CLI delete](references/docs/public/cli.md#delete-specific-requests) |
| Auto decisions (`decided_by` rule, yolo, mute, `hook:<name>`), `dismiss` rules for notices, floods, mutes, 429 `rate_limited`, scoped allow, presence or terminal inbox | [Rules](references/docs/public/rules.md) |
| Webhook/exec event hooks, `decide:` policy hooks the human asked you to write, or event payloads | [Event hooks](references/docs/public/integrations/hooks.md), [integrations](references/docs/public/integrations/index.md), [event schema](references/docs/public/schema/event.schema.json) |
| Advanced recipes: canned email replies, sender routing, policy auto-decider, forms, publish gate, meeting replies | [Cookbook](references/docs/public/cookbook/index.md); scripts in [examples/cookbook](https://github.com/gethandup/handup/tree/main/examples/cookbook/) |
| Submit-only tokens, verified integration identity, GitHub Actions or n8n | [Submit tokens](references/docs/public/integrations/tokens.md) |
| Per-request callback URLs, signing, allowlisting or delivery diagnostics | [Callbacks](references/docs/public/integrations/callbacks.md) |
| Remote pairing, device scopes, notification backends (`desktop`, `ntfy`, `fcm`, licensed `push`), live official-app gateway, proof-of-possession device tickets, push URL/payload or doctor `push`/`push-last`/`relay` rows (unverified phones, last delivery result) | [Remote access](references/docs/public/remote.md#notification-backends) for notifications; [Mobile](references/docs/public/mobile.md#official-app-licensed-push-gateway) for doctor rows; [Remote access](references/docs/public/remote.md) for pairing/scopes |
| Using the web inbox in a browser or on an iPhone (included from v0.1.2; not in v0.1.1 or earlier) | [Use handup in a browser](references/docs/public/web.md) |
| Encrypted relay deployment or troubleshooting | [Relay](references/docs/public/relay.md) |
| Desktop previews, file/preview cycling (`[`/`]`, `{`/`}` and Previous/Next counters), inbox layouts, UI zoom, Settings, configurable keyboard shortcuts, test requests, read aloud, dictation or pairing UI | [Desktop](references/docs/public/desktop.md) |
| Android/iOS setup, offline queued decisions (a queued phone decision is still pending at the daemon), background delivery, media auto-download (also from a push while the app is closed), play-while-downloading and the mobile-data ask, mobile notifications (relay token registration; daemon token/ticket registration; silent verification for the live licensed gateway) or dictation | [Mobile](references/docs/public/mobile.md) |
| Constructing request JSON or interpreting decisions | [Request schema](references/docs/public/schema/request.schema.json), [decision schema](references/docs/public/schema/decision.schema.json) |
| Flags, preview limits, timeouts, config keys (including `keys.<id>` shortcut syntax/conflicts), storage paths or notification behavior | [CLI and daemon reference](references/docs/public/cli.md) |
| Direct daemon API calls, including decide-scoped `POST /v1/requests/delete` and `request.deleted`, `POST /v1/requests/test`, decide-scoped `PUT /v1/keys`, shared `GET`/`PUT /v1/auto-read` (view/decide scopes, max-merge), view-scoped `GET /v1/sessions/summary?session=ID[&agent=A]` (`{requests, pending, first_at, last_at}`) or `auto_read.changed` WebSocket events | [CLI API guide](references/docs/public/cli.md), [delete API](references/docs/public/cli.md#delete-requests), [read-state API](references/docs/public/cli.md#auto-handled-read-state), [session summary and `--model`/`--effort`](references/docs/public/cli.md#previews-and-limits), [live events](references/docs/public/cli.md#websocket-events), [OpenAPI](references/docs/public/openapi.json) |
| Runnable request/preview recipes or approval-gated shell flows | [Examples](https://github.com/gethandup/handup/tree/main/examples/README.md); run from `references/` |
| A full offline human-readable reference is explicitly needed | [Full public guide text](references/llms-full.txt) |

## Native adapters

Skill installation does not install native gates. Read the matching
guide before installing or diagnosing an adapter; each documents its
supported host contract, coverage and fail-closed fallback.

- [Codex](references/docs/public/agents/codex.md): native setup, permission routing and limitations.
- [omp](references/docs/public/agents/omp.md): native setup, permission routing and limitations.
