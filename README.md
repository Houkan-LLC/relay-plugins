# Relay for Claude Code, Codex and other agents (2.2.0)

Skills that teach your agent how your team works in Relay, and the connection to Relay's MCP server:
https://huokan-task-tracker-senvu.ondigitalocean.app/api/mcp

- give-task: turns what you want into clear tasks, or milestones, asking plain questions with suggested answers
- do-task: takes a ready task from its context to finished, keeping its summary current and leaving session notes
- hand-off: pushes the work and leaves a summary and a session note the next person starts from
- review-work: checks plans and finished work against the objectives

## Install

The repository is private: you need access to Houkan-LLC on GitHub, and git signed in to GitHub (for example with `gh auth login`). Without access, download the same plugins from Relay: Settings > Skills and plugins.

**Claude Code**

1. `/plugin marketplace add Houkan-LLC/relay-plugins`
2. `/plugin install relay@relay`
3. Run `/mcp`, choose `plugin:relay:relay` and sign in to Relay.

Update: `claude plugin marketplace update relay`, then `claude plugin update relay@relay`, and restart Claude Code.

**Codex**

1. `codex plugin marketplace add Houkan-LLC/relay-plugins`
2. `codex plugin add relay@relay`
3. `codex mcp login relay` and sign in to Relay.

Update: `codex plugin marketplace upgrade relay`, then `codex plugin add relay@relay`.

**Other agents**

Copy the folders in `skills/` to where your agent reads skills, such as `.agents/skills`, and connect it to the MCP server above (Streamable HTTP, sign in with OAuth).

## Changing the skills

This repository is built by Relay (OOsamanOO/Huokan-task-tracker, `backend/agent_kit` and `backend/plugins.py`). Change the skills there: see `AGENTS.md`.
