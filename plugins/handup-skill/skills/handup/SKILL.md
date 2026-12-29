---
name: handup
description: Human approval for consequential agent actions. Use before destructive, published, costly, credential-related, or ambiguous actions; not routine read-only work.
---

# handup

Ask before destructive/irreversible actions, external publication or messages, costly resource use, credential changes/access, or ambiguous intent. Include the exact proposed action and its effects. Do not execute while pending. Only approved/answered permits the approved action; bind execution to content_hash and re-request if the action changes. A deny is a normal human answer, not a transport error. Read feedback, stop, and revise only when requested. Never retry the same request or treat expired, cancelled, or error as permission.

Use the MCP tools when available, otherwise the installed `handup` CLI. If neither
exists, stop the consequential action and report the missing setup. This skill is
instructions and offline docs only: it installs no binary and intercepts no tools.

## Workflow

1. Describe the exact action, scope, risk, rollback and reason in title/summary. Remove secrets from previews.
2. Attach the evidence the human needs (diff, command, draft, file) as previews.
3. Submit, save the id and wait on it. The same id recovers the decision after a reconnect or context loss, so never create a duplicate.
4. On deny, read `feedback` and stop. A revised request must address it and have a new content hash.
5. On approval, check `run_result` first: if present, the desktop app already ran the command. Consume it and do not run again, even on failure. Otherwise apply returned `fields` (human edits) and execute only the reviewed action. Report failures honestly.

## Never self-approve

These are the human's controls. Never use them on your own requests or change
them to make your requests pass, even when a command is available to you:
`approve`, `deny`, `answer`, scoped allow (`--scope`), `yolo`, `rules`,
`decide:`/`exec:` hooks in `config.yaml`, `remote`, `pair`, `devices`, `tokens`,
`storage clean`, `mute`, `unmute`, `flood clear`, and the `requests.*` /
`notifications.burst.*` limits. Approval comes only from the returned decision.

## MCP

- `request_approval`: `title` (required), `summary`, `kind`, `risk`, `previews` [{type, path OR content OR email, lang?}], `input` (editable), `options`, `timeout`, `wait`. Example: `{"title":"Deploy staging","kind":"command","previews":[{"type":"command","content":"./deploy staging"}],"wait":false}`.
- `ask_question`: `{"question":"Which region?","choices":["eu","us"]}`. Give at least two distinct choices; free text is allowed unless `allow_free_text` is false. `answered` returns `answers.answer` = `{"selected":[…],"text"?}`; Decline returns `denied`. To choose between files, pass `"mode":"compare"`, `pick` or `pick-many` with 2–32 `files` and no choices. Read `feedback` on answers too; it adds to the answer, never replaces it.
- `notify`: `{"title":"Staging deploy finished","summary":"All checks passed."}` for results and heads-ups that need no reply. Put the message in `summary` or `previews`; there is no `body` or `message` field. It returns at once; never block on or poll it. An optional human reply arrives in later tool results (`notice_replies`); treat it as new instructions, not as approval of a pending request.
- `check_request` reads status without waiting, `wait_requests` waits on saved ids, `list_requests` recovers ids, and `cancel_request` retracts a request you no longer need, never to dodge a decision.

**Waiting:** with a short client timeout (omp, Codex, Claude Code, OpenCode) pass
`"wait":false`, then obey the pending result. If it says the decision will be
pushed, end the turn and it wakes you. Otherwise call `wait_requests {"ids":[…]}`
until `pending` is empty before ending the turn. A client timeout approves or
expires nothing. Codex code mode: see its guide below. OpenCode watches end with
the server: after a restart, check saved ids and resume waiting.

**[Hermes Agent](references/docs/public/agents/hermes.md):** pass this turn's exact
`HERMES_SESSION_ID` as `session` on every MCP call, use `"wait":false`, and before
ending the turn start one
`terminal(command="handup wait <id> --hermes --json", background=true, notify_on_complete=true)`
per pending decision. Save notice IDs. Check them on later turns with
`handup wait ID --hermes --notice-wait-seconds 0 --json` and read `notice_replies`.
Notice waits check once by default. Exit 2 with `wait_timed_out`
leaves the notice pending; don't rearm. Skip CLI waiters when push is active.
A completion, dismissal or notice reply never grants permission.

Decision JSON: `{id, status, option, feedback, content_hash}` plus `fields` or
`answers`. Denials return isError=false; daemon/API failures return isError=true,
never approval.

## CLI

```sh
handup ask --title "Deploy staging" --command './deploy staging' --risk medium --wait --json
handup ask --title "Review changes" --kind edit --git-diff --wait --json
handup ask --pick a.png b.png --wait --json   # or --pick-many / --compare
printf '%s' "$REQUEST_JSON" | handup ask --request - --wait --json   # full request JSON; content flags are rejected
handup notify --title "Deploy finished" --summary "All checks passed" --preview markdown:report.md
handup wait ID --json      # or: status ID --json, cancel ID --json, show ID --json
```

Previews: `--preview a.png b.wav` detects the type; `--preview TYPE:PATH`
(repeatable) takes text, markdown, code, diff, files, json, html, image, video,
audio, file, pdf or email; `--preview -` reads stdin. Submitting never executes
a command. If your shell tool has a timeout, run `ask --wait` or `wait` as a
background job; if it dies, the request stays pending, so reattach with `wait`.
The session comes from the agent's environment; see
[request source](references/docs/public/cli.md#request-source) for custom agents.

- **Agent commands:** `ask`, `notify`, `wait`, `status`, `cancel`, `ls`, `show`, `schema`, `log`, `doctor`, `demo`, `version`, `help`.
- **Setup, only when the human asks:** `setup` (`--dry-run`), `serve`, `service` (install, uninstall, status), `mcp`, `hook`, `hooks` (list, test), `integrate` (all, claude, codex, cursor, hermes, omp, opencode, mcp), `skill` (install, uninstall), `prompt`, `completion`, `config` (init, show, path, edit, get, set, unset, toggle, keys, validate), `uninstall`.
- **Human-only:** `approve`, `deny`, `answer`, `delete`, `stop`, `ui`, `report`, `inbox`, `rules` (list, test, rm), `storage` (clean: history, files), `remote` (tailscale, tunnel, direct, off), `pair`, `devices` (list, disable, enable, mute, unmute, scope, revoke), `tokens` (create, list, revoke), `yolo`, `flood` (clear), `mute`, `unmute`, `license` (activate, status, import, deactivate), `update`.

Run `handup help COMMAND` for flags. Prefer `handup config get`/`set`/`unset`
over hand edits, and `handup config validate` after one.

## Exit codes

For blocking `ask --wait` and `wait`. Nonblocking `ask`, `status` and `show` also exit 0 while pending, so read `status` there.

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

- **4 with `rate_limited` (HTTP 429):** your session created too many requests and this one was not created. Stop, tell the human and fix the loop. Never resubmit requests denied with "Cleared as a flood".
- **5:** `run_result` is present whether or not the command succeeded. Inspect its `exit_code` and `error`; do not execute again.
- **6 (MCP `license_required`):** handup refused a new request. It is not a decision or permission: tell the human to run `handup license activate KEY` or open Settings → License.
- **7:** only from `handup update`, which agents never run.

## Read on demand

Load a reference only when its row applies, never the whole bundle for a routine
approval. Paths are relative to this skill. The tree is generated; do not edit it.

| Topic | Read |
| --- | --- |
| Anything not listed here | [Offline reference index](references/index.md) |
| First setup; agent skill install | [Getting started](references/docs/public/index.md), [agent skill](references/docs/public/agents/skill.md) |
| Packages, platforms, checksums, updates, uninstall | [Downloads](references/docs/public/downloads.md) |
| Trial, license activation and errors | [License](references/docs/public/license.md) |
| All MCP arguments, forms, polling, timeouts; OpenCode plugin | [MCP](references/docs/public/agents/mcp.md), [OpenCode](references/docs/public/agents/mcp.md#opencode) |
| Claude Code hooks; Cursor; any other agent or harness | [Claude Code](references/docs/public/agents/claude-code.md), [Cursor](references/docs/public/agents/cursor.md), [custom](references/docs/public/agents/custom.md) |
| Finished-turn notices, waking on a notice reply | [Lifecycle hooks](references/docs/public/agents/lifecycle-hooks.md) |
| Shell and CI gates | [Shell and CI](references/docs/public/agents/shell-ci.md) |
| Email drafts and what to send after approval | [Email drafts](references/docs/public/agents/email.md) |
| CLI flags, grouped file choices, preview limits, config keys, storage, deletion, daemon API | [CLI and daemon](references/docs/public/cli.md), [OpenAPI](references/docs/public/openapi.json) |
| Request and decision JSON | [Request schema](references/docs/public/schema/request.schema.json), [decision schema](references/docs/public/schema/decision.schema.json) |
| Desktop Run, `run_result`, previews, filters, shortcuts | [Desktop](references/docs/public/desktop.md) |
| Auto decisions, rules, yolo, mutes, floods | [Rules](references/docs/public/rules.md) |
| Event hooks and payloads; other integrations | [Event hooks](references/docs/public/integrations/hooks.md), [integrations](references/docs/public/integrations/index.md), [event schema](references/docs/public/schema/event.schema.json) |
| Submit-only tokens, GitHub Actions, n8n; callbacks | [Submit tokens](references/docs/public/integrations/tokens.md), [callbacks](references/docs/public/integrations/callbacks.md) |
| Remote access, tunnels, pairing, notification backends | [Remote access](references/docs/public/remote.md) |
| Phone apps; browser inbox; encrypted relay | [Mobile](references/docs/public/mobile.md), [web](references/docs/public/web.md), [relay](references/docs/public/relay.md) |
| Recipes and runnable examples | [Cookbook](references/docs/public/cookbook/index.md), [examples](https://github.com/gethandup/handup/tree/main/examples/README.md) |

## Native adapters

Skill installation does not install native gates. Read the matching
guide before installing or diagnosing an adapter; each documents its
supported host contract, coverage and fail-closed fallback.

- [Codex](references/docs/public/agents/codex.md): native setup, permission routing and limitations.
- [omp](references/docs/public/agents/omp.md): native setup, permission routing and limitations.
