# Relay for Claude Code, Codex and other agents (2.3.0)

Skills that teach your agent how your team works in Relay, and the connection to Relay's MCP server:
https://houkantracker.org/api/mcp

- give-task: turns what you want into clear tasks, or milestones, asking plain questions with suggested answers
- do-task: takes a ready task from its context to finished, keeping its summary current and leaving session notes
- hand-off: pushes the work and leaves a summary and a session note the next person starts from
- review-work: checks plans and finished work against the objectives

## Install

This repository is public: anyone can install from it with git, without a GitHub account. The plugins connect to Relay at https://houkantracker.org. The first time, your agent asks you to sign in to Relay with your Relay account, not your GitHub account, and it can then do only what you can do in Relay.

**Claude Code**

1. `/plugin marketplace add Houkan-LLC/relay-plugins`
2. `/plugin install relay@relay`
3. Run `/mcp`, choose `plugin:relay:relay` and sign in to Relay.

**Codex**

1. `codex plugin marketplace add Houkan-LLC/relay-plugins`
2. `codex plugin add relay@relay`
3. `codex mcp login relay` and sign in to Relay.

**Other agents**

Copy the folders in `skills/` to where your agent reads skills, such as `.agents/skills`, and connect it to the MCP server above (Streamable HTTP, sign in to Relay with OAuth).

## Update

New versions are published here. In a terminal:

- **Claude Code:** `claude plugin marketplace update relay`, then `claude plugin update relay@relay`, and restart Claude Code.
- **Codex:** `codex plugin marketplace upgrade relay`, then `codex plugin add relay@relay`, and start a new session.
- **Other agents:** copy the folders in `skills/` again.

## Downloads

Use the downloads in Relay instead (Settings > Skills and plugins) for the Claude app, without git, or for a Relay at another address: each Relay builds them for its own address.

## Changing the skills

This repository is built by Relay (Houkan-LLC/Huokan-task-tracker, `backend/agent_kit` and `backend/plugins.py`). Change the skills there: see `AGENTS.md`.
