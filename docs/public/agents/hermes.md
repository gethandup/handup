---
title: Connect Hermes Agent to handup
description: Set up MCP, identify the current Hermes session and use terminal completion notifications for decisions and optional notice replies.
sidebar:
  label: Hermes Agent
---
# Hermes Agent

Hermes can ask for approval or send a notice explicitly. The installer adds
MCP only. It doesn't install a plugin, intercept permission prompts or post
turn summaries automatically.

```sh
handup integrate hermes --dry-run
handup integrate hermes
handup prompt --agent hermes
```

Restart Hermes to load the server. `handup integrate mcp --client hermes`
does the same installation. `handup setup` and `handup integrate all` include
Hermes when `~/.hermes/` exists; `integrate all --no-mcp` skips it.

The installer backs up changes to `~/.hermes/config.yaml` and shows the path
instead of printing the file. It adds this entry under the top-level
`mcp_servers` block mapping (an empty `mcp_servers: {}` also works):

```yaml
mcp_servers:
  handup: {command: handup, args: [mcp], env: {HANDUP_MCP_CLIENT: hermes}}
```

Use `handup integrate hermes --uninstall` to remove the managed entry.
If you've customized it, review it manually; handup won't overwrite it.

## Identify the current chat

Hermes can share one MCP process across chats. In the current turn's terminal,
run `printenv HERMES_SESSION_ID`. Pass the exact nonblank value as `session`
on **every** `request_approval`, `ask_question` and `notify` call. Don't pass
the variable name or reuse a previous chat's ID. The configured server rejects
missing sessions and never appends notice replies to later MCP results.

Alternatively, run the CLI in the Hermes terminal. `--agent hermes` reads
`HERMES_SESSION_ID` for you. For example, to share an end-of-turn update:

```sh
handup notify --agent hermes --title "Review complete" --summary "Two checks passed." --json
```

## Wake the session

For a decision, use `wait:false` and save the returned ID. Start one Hermes
terminal job per pending decision in the originating chat. Replace `<id>` with
the returned ID:

```text
terminal(command="handup wait <id> --hermes --json", background=true, notify_on_complete=true)
```

Once the job is running with completion notifications enabled, you can end the
turn. The waiter checks the request's agent and session. Read the decision
when Hermes reports completion. A completed job alone isn't approval. If the
job fails or notifications are disabled, use `check_request` or `wait_requests`
with the same ID before acting.

Save routine notice IDs without starting background jobs. For notices `wait`
checks once by default. To wake on a reply within a minute, add
`--notice-wait-seconds 60` to the background job (maximum 300 seconds).
Exit 2 with `wait_timed_out: true` leaves the notice pending.
Don't restart the job. After that window a reply won't wake Hermes.

On later turns, check saved IDs in the original chat, including after a restart:

```sh
handup wait <id> --hermes --notice-wait-seconds 0 --json
```

Keep pending IDs for another turn. A completed notice returns `notice_replies`
with the written reply once, or an empty list for a silent dismissal or a
reply already claimed. Neither a reply nor a dismissal grants permission.
