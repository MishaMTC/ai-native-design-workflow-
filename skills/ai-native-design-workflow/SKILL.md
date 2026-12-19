---
name: ai-native-design-workflow
description: Bootstrap a $0-extra design workflow on a web repo. Audit the real design system into DESIGN.md, prepare Google Stitch and Onlook MCP from official docs, verify the local app URL, and add the design loop to AGENTS.md. Use when setting up or running Stitch exploration, Onlook live refinement, or DESIGN.md updates.
---

# AI-native design workflow

Use this skill on a target web repo (Next.js, React, Tailwind, or similar). The workflow uses Google Stitch, Onlook, and the coding agent already in use. Paper Desktop is an optional canvas swap.

Do not invent tokens, CLI flags, MCP endpoints, or config keys. If official docs and this skill disagree, follow the official docs.

## When to use

- First-time setup of the design workflow on a repo
- Refreshing `DESIGN.md` after the real UI system changes
- Running the 3-step loop: Stitch exploration, branch implementation, Onlook live refinement

## Setup

Run these steps in order.

### 1. Write DESIGN.md from the codebase

Audit CSS, Tailwind config, fonts, colors, spacing, layout grid, and core components. Write a factual `DESIGN.md` in the repo root. If a template is available, follow `templates/DESIGN.md`. Otherwise use this structure:

- Product and stack
- Local app command, URL, and port
- Color tokens
- Typography scale
- Spacing and grid
- Core components
- Visual do / don't rules
- Open questions

Record values from source files. If sources conflict, list both.

### 2. Prepare MCP from official docs

Detect the local agent: Cursor, Claude Code, Codex, T3, or another client.

Read the current official pages before proposing config:

- https://stitch.google.com
- https://stitch.withgoogle.com/docs/mcp/setup
- https://docs.onlook.com/setup/agent-apps
- https://docs.onlook.com/agents/setup.md
- https://paper.design/docs/mcp (only if swapping Onlook for Paper)
- Cursor MCP: https://cursor.com/docs/mcp
- Claude Code MCP: https://code.claude.com/docs/en/mcp
- Codex MCP: https://developers.openai.com/codex/mcp
- T3 MCP: https://t3.codes/docs/tools

Show the exact config changes. Wait for approval before writing MCP config or running commands that change agent settings. Never commit secrets.

If a command or endpoint is not on the official page, leave it out and link the docs.

### 3. Verify the local app

Start the documented dev command. Confirm the app serves. Record the command, URL, and port in `DESIGN.md`.

### 4. Update AGENTS.md

Add a short Design Workflow section if it is missing. Cover:

1. Read `DESIGN.md`
2. Explore in Stitch
3. Implement on a branch or worktree
4. Refine the live app in Onlook, or Paper Desktop if that is the chosen canvas
5. Review the diff before commit

Include branch and worktree safety rules: no default-branch design work, no committed secrets, no force-push unless asked.

## Running the loop

After setup:

1. Read `DESIGN.md`.
2. Explore multi-screen directions in Stitch against those tokens.
3. Create a branch or worktree and implement the chosen direction.
4. Start the local app. Refine spacing, type, and layout on the live UI in Onlook.
5. Review `git diff` before commit.
6. Update `DESIGN.md` if the system changed.

## Optional: Paper Desktop

If the user wants Paper Desktop instead of Onlook, keep `DESIGN.md` and Stitch the same. Use Paper MCP for the visual canvas. Check https://paper.design/docs/mcp before editing config.
