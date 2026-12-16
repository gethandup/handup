---
title: Supported agents
description: Compare native permission routing, MCP setup and compatibility coverage for agents that use handup.
sidebar:
  label: Supported agents
  order: 0
---
# Supported agents

A native hook or bridge can forward a permission prompt the agent raises. With MCP alone, the agent must call a handup tool and wait for the decision before acting.

| Agent | What reaches handup | Setup and coverage |
| --- | --- | --- |
| Claude Code | Native permission requests and explicit MCP calls. An approval can return edited tool input. | [Claude Code setup](claude-code.md). Installer checks, recorded MCP traffic and live TUI scenarios. |
| Codex CLI | Native permission requests and explicit MCP calls. Denials can carry feedback. | [Codex setup](codex.md). Installer checks, recorded MCP traffic and live TUI scenarios. |
| omp | Explicit MCP calls. The optional native extension also forwards gated tools and ask dialogs. | [omp setup](omp.md). Offline installer checks. |
| Cursor | Explicit MCP calls. Cursor retains its own permission prompts. | [Cursor setup](cursor.md). Dedicated installer. Not covered by compatibility checks. |
| Hermes Agent | Explicit MCP or CLI calls. A background terminal job can wake the originating session for decisions or notice replies. | [Hermes setup](hermes.md). No permission interception. |
| Gemini CLI | Explicit MCP calls in a trusted project. | [Gemini CLI setup](mcp.md). Recorded MCP traffic and live TUI scenarios. |
| OpenCode | Explicit MCP or CLI calls. The optional OpenCode 2 plugin wakes the session for decisions and written notice replies, without gating tools. | [OpenCode setup](mcp.md#opencode). Recorded MCP traffic and live TUI scenarios. |
| Other agents, including Amp | Use a compatible stdio MCP client, or gate an action in your own shell script or harness. | [Custom harness guide](custom.md) and [shell/CI guide](shell-ci.md). Compatibility depends on the client. |

For end-of-turn notices and which agents can resume after a reply, see [agent lifecycle hooks](lifecycle-hooks.md).
