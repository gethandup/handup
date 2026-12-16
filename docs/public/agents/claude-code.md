---
title: Set up Claude Code approvals and permission hooks
description: Connect Claude Code to handup with permission hooks and MCP. Review commands and diffs, deny with feedback, and handle requests from your phone.
sidebar:
  label: Claude Code
---
# Claude Code

For an overview of remote permission review, see [Claude Code approvals with handup](https://gethandup.dev/agents/claude-code).

```sh
handup integrate claude --dry-run
handup integrate claude
handup prompt --agent claude
```

To include every detected agent instead, use `handup integrate all`; it uses
this same full Claude integration when `~/.claude/` or `~/.claude.json` exists.
Preview with `--dry-run`, or remove installed integrations with `--uninstall`.

**Plugin.** With the handup app installed, `/plugin marketplace add gethandup/handup`
then `/plugin install handup@handup` adds the handup MCP server and skill. It
installs no hooks, so Claude's permission prompts stay native; run
`handup integrate claude` for those.

The installer merges command hooks into ~/.claude/settings.json: PermissionRequest (`handup hook claude`, timeout 660 seconds) plus UserPromptSubmit (same command, timeout 10 seconds) and Stop (same command, `"asyncRewake": true`, timeout 86400 seconds), both for [notice replies](#notice-replies) and Stop also for [decisions after the turn ends](#decisions-after-the-turn-ends), and the handup MCP server into ~/.claude.json (below); `--no-mcp` installs only the hooks. An older handup Stop hook without `asyncRewake` is upgraded in place on reinstall. Existing keys and other hooks survive; a unique handup.bak backup is created before every changed write, and every file is checked before any is written. Reapply is idempotent. Remove all three with `handup integrate claude --uninstall`. Permission hooks apply only when Claude requests permission, not every tool call or actions already allowed by rules. PreToolUse has a different decision contract and is deliberately not registered.

Input includes hook_event_name, tool_name, tool_input, session_id, cwd. Bash shows command and description. Edit/MultiEdit reads current content and computes a unified diff in sequential edit order; ambiguous/missing matches fail closed to the configured fallback. Write shows a diff or code for a new file. Other tools (including WebFetch) show tool-input JSON. Handup never edits the file itself.

Allow output: `{"hookSpecificOutput":{"hookEventName":"PermissionRequest","decision":{"behavior":"allow"}}}`. Approved edited fields merge into the original tool_input and return a complete `decision.updatedInput`. Deny output uses `behavior:"deny"` and `message` equal to human feedback (or `Denied in handup`). No persistent updatedPermissions are granted.

When the human uses desktop **Run**, the request is approved with `run_result`,
but the hook returns `behavior: "deny"` with the run summary and **do not run
again** instruction. This blocks the original Bash call because execution was
already attempted, not because the human denied it. Nonzero exits, timeouts,
Cancel and launch/authentication errors follow the same path. Consume the
summary; do not retry. [Result fields](mcp.md#desktop-run-results).

The permission hook retries the connection for up to a minute during a daemon restart. If the daemon stays unreachable or the request expires, the hook defaults to exit 0 with no stdout decision, so Claude uses its native prompt (or denies when no permission host exists). Set `handup config set integrations.claude.fallback deny` for explicit denial. Neither fallback ever allows. The hook does not autostart a missing daemon; run handup serve or install its service. Requests have no deadline by default. The installed host hook timeout is still 660 seconds: increase it for longer human waits. If Claude kills the hook, the request remains pending and no approval is returned.

For agent-initiated requests, the same install merges a user-scope stdio entry in ~/.claude.json, equivalent to `claude mcp add --scope user --transport stdio handup -- handup mcp`, and adds the `mcp__handup` rule to `permissions.allow` in settings.json. handup's MCP tools only ask the human, so the rule keeps the hook from asking a second time about the request itself. `handup integrate mcp --client claude-code` installs the MCP server alone, without the hooks or the rule. Restart Claude and check /mcp.

## Notice replies

In the Bash tool, `handup ask` and `handup notify` use agent `claude-code`
and `CLAUDE_CODE_SESSION_ID` when available. Check the shell's ID against
the hook's `session_id` in your version, or pass `--session` explicitly.

A human may type an optional reply under an info notice before choosing **OK** or **Dismiss**. The UserPromptSubmit and Stop hooks claim unread non-empty replies to notices whose `session` equals Claude's `session_id` (the same id permission requests carry). Agents need not pass it: when Claude Code runs `handup mcp`, requests created without a `session` argument default to `CLAUDE_CODE_SESSION_ID`, which Claude sets to that id. An MCP server keeps the id it was spawned with, so after `/clear` or `--continue` it can differ from the hook's; an explicit `session` argument wins. On UserPromptSubmit, replies are added as `hookSpecificOutput.additionalContext`. The background Stop waiter retries a lost daemon connection for up to a minute. It uses `asyncRewake`: unread replies print on stderr with exit 2, which Claude shows as a system reminder and wakes on, even when idle; otherwise, while the session has pending notices, it waits for them and wakes on the first reply (it also waits on [pending decisions](#decisions-after-the-turn-ends)). It exits 0 silently when nothing of the session is pending, when Claude exits, when a newer Stop waiter for the session takes over, or on error. Each reply is one line, `Reply from the human to your notice TITLE: FEEDBACK`, and is delivered once, to whichever consumer claims it first (these hooks or the MCP server's [own delivery](mcp.md#notice-replies)). Without replies, or if the daemon is unreachable, the hooks print nothing and exit 0 (fail open).

Opt in to have this Stop hook post Claude's final message as a notice at every turn end, before it waits: `handup config set integrations.claude.turn_notice true` (default false). A typed reply wakes Claude; OK or Dismiss does nothing. It skips empty messages and sessions already waiting on a pending approval or question; the hook then waits on that approval instead of exiting. See [Agent lifecycle hooks](lifecycle-hooks.md#claude-code).

## Decisions after the turn ends

The same Stop hook also watches the approvals and questions of the session that are still pending when Claude's turn ends. When the human decides one, the hook exits 2 and prints `handup decision for "TITLE": DECISION_JSON` on stderr, one line per decided request, with the same decision JSON the MCP tools return. Claude wakes on it even when idle, so it can end its turn instead of polling. A request Claude cancelled itself wakes nothing, and the hook exits silently once nothing of the session is pending. Notice replies and decisions can arrive together. Claude enforces the hook's 86400-second timeout, so a request left undecided longer than a day is no longer watched.

Under Claude Code, `handup mcp` knows when this hook is installed: `CLAUDE_CODE_SESSION_ID` is set and settings.json has the Stop hook `handup hook claude` with `"asyncRewake": true`. Then a pending result for a request of that session carries a `handup push active` note: end your turn, and do not call `wait_requests` or `check_request` for it. A `wait_requests` result whose pending ids all belong to that session says the same. Without the hook (for example MCP installed alone or through the plugin), the text stays client-neutral: keep the turn open and call `wait_requests` with every pending id until none remain.

Sources: https://code.claude.com/docs/en/hooks#permissionrequest, https://code.claude.com/docs/en/hooks#userpromptsubmit, https://code.claude.com/docs/en/hooks#stop and https://code.claude.com/docs/en/mcp
