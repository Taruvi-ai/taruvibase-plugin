<div align="center">

<img src="assets/icon.png" alt="TaruviBase logo" width="128" height="128">

# TaruviBase Agent Plugin

**The official TaruviBase plugin for AI coding agents.**

Claude Code · Cursor · Codex · GitHub Copilot · Gemini CLI · Kiro · VS Code

[![Validate plugin](https://github.com/Taruvi-ai/taruvibase-plugin/actions/workflows/validate.yml/badge.svg)](https://github.com/Taruvi-ai/taruvibase-plugin/actions/workflows/validate.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

[Installation](#installation) · [Quick start](#quick-start) · [Development](#development)

</div>

---

## Overview

This plugin connects your coding agent to TaruviBase, so it can build and manage
your app's backend directly from your editor or terminal.

| Component | Description |
|---|---|
| **MCP server** | `https://mcp.taruvibase.com/mcp`: manage tables, records, functions, policies, storage, secrets, and queries |
| **`taruvi-app-developer`** | Skill for backend development on TaruviBase |
| **`taruvibase-setup`** | Skill that connects a project and writes its `.env` |



## Before you start
You need a TaruviBase account. The free plan needs no credit card.

	
[Create a free account](https://console.taruvi.cloud/signup?plan_id=free&utm_source=github&utm_medium=readme&utm_campaign=plugin)


## Installation

Choose the command for your agent.

| Agent | Install |
|---|---|
| Any supported agent | `npx plugins add Taruvi-ai/taruvibase-plugin` |
| Claude Code | `/plugin marketplace add Taruvi-ai/taruvibase-plugin`, then `/plugin install taruvibase@taruvibase` |
| Codex | `codex plugin marketplace add Taruvi-ai/taruvibase-plugin`, then install from the Plugins Directory |
| GitHub Copilot CLI | `copilot plugin install Taruvi-ai/taruvibase-plugin` |
| Gemini CLI | `gemini extensions install https://github.com/Taruvi-ai/taruvibase-plugin` |
| Kiro | Powers → **Add Custom Power** → **Import power from GitHub** → repository URL |

### Choosing an install scope (Claude Code)

| Scope | Who gets the plugin | Saved in |
|---|---|---|
| `user` (default) | You, in every project | `~/.claude/settings.json` |
| `project` | Everyone working in this repository | `.claude/settings.json` |
| `local` | Only you, in this repository | `.claude/settings.local.json` |

To pick a scope interactively, run `/plugin` and select **taruvibase**. From your
terminal, pass `--scope` to both commands:

```bash
claude plugin marketplace add Taruvi-ai/taruvibase-plugin --scope project
claude plugin install taruvibase@taruvibase --scope project
```

> [!NOTE]
> If you previously added the TaruviBase MCP server by hand, remove it after
> installing the plugin so your agent doesn't load the same tools twice.

## Quick start

Ask your agent:

```text
setup taruvibase
```

The agent will:

1. **Confirm the MCP connection.** On first use, your browser opens so you can
   sign in and approve the sites and apps the agent may use. There is no API key
   to paste into MCP config.
2. **Select your site and app** from that connection.
3. **Write your app's `.env`** with the site URL and app slug.

Server-side code also needs an API key. Generate one in TaruviBase Console under
your app's **Settings → Connect** page.

### Starting a new web app

You can begin with the
[TaruviBase Refine starter template](https://github.com/Taruvi-ai/refine-starter-template)
(Refine v5 and React with providers pre-wired), or use any framework you
like.

## Repository structure

`skills/` is shared by every agent. Each agent has a thin manifest that points to
those skills and to the shared MCP server. See [AGENTS.md](AGENTS.md) for the
full layout and editing rules.

## Development

Validate every manifest and skill:

```bash
npm test
```

## License

Released under the [MIT License](LICENSE).
