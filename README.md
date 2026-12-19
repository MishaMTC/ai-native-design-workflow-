# AI-native design workflow

A reusable setup for design work on a real web codebase, with no extra paid design tools.

Use three pieces you already have or can get for $0 extra:

1. **Google Stitch** (free with a Google account) for fast multi-screen UI exploration.
2. **Onlook** (free, open source) as a visual canvas on the live app.
3. **Your existing coding agent** (Cursor, Claude Code, Codex, or T3).

Use this repo as a setup kit. Copy the prompt, templates, skill, and MCP checklist into any Next.js, React, or Tailwind project.

## The 3-step loop

1. **Extract the real system.** Audit the codebase and write a factual `DESIGN.md` in the product repo root. Record tokens, type, spacing, grid, and core components that already exist.
2. **Explore in Stitch.** Use `DESIGN.md` as the brief. Generate and compare multi-screen directions in Google Stitch. Pick one direction before writing product code.
3. **Implement, then refine live.** Work on a git branch or worktree. Start the local app. Open that running app in Onlook and refine visually through local MCP and your coding agent. Review the diff before you commit.

## Repo contents

| Path | Use |
| --- | --- |
| `prompts/setup-workflow.md` | Paste into a coding agent inside a target repo to bootstrap the workflow. |
| `templates/DESIGN.md` | Fill from the actual codebase. Stitch and agents should follow this file. |
| `templates/AGENTS-design-workflow.md` | Drop into the target repo `AGENTS.md`. |
| `skills/ai-native-design-workflow/SKILL.md` | Load as an agent skill in Cursor, Claude Code, Codex, or T3. |
| `mcp/README.md` | Checklist for Google Stitch MCP, Onlook local MCP, and optional Paper Desktop MCP. |

## Quick start

Do this inside the **target product repo**, not only in this setup repo.

### 1. Copy the pieces you need

From a clone of this repo:

```bash
# Skill (pick the folder your agent loads)
mkdir -p .agents/skills .cursor/skills .claude/skills
cp -R /path/to/ai-native-design-workflow-/skills/ai-native-design-workflow .agents/skills/
cp -R /path/to/ai-native-design-workflow-/skills/ai-native-design-workflow .cursor/skills/
cp -R /path/to/ai-native-design-workflow-/skills/ai-native-design-workflow .claude/skills/

# Optional: keep the templates nearby
mkdir -p design-workflow
cp /path/to/ai-native-design-workflow-/templates/DESIGN.md design-workflow/
cp /path/to/ai-native-design-workflow-/templates/AGENTS-design-workflow.md design-workflow/
cp /path/to/ai-native-design-workflow-/mcp/README.md design-workflow/mcp-setup.md
```

Skill folders by agent:

- Cursor: `.cursor/skills/` or `.agents/skills/`
- Claude Code: `.claude/skills/`
- Codex: `.agents/skills/`
- T3: uses the skills of the agent running in that session. Copy into the folder that agent loads. T3 MCP setup is in `mcp/README.md`.

You can skip copying and paste `prompts/setup-workflow.md` into the agent instead.

### 2. Run setup in the target repo

Open the target repo in Cursor, Claude Code, Codex, or T3. Then either:

- Invoke the `ai-native-design-workflow` skill, or
- Paste the full contents of `prompts/setup-workflow.md`.

The agent should:

1. Audit the design system and write `DESIGN.md`.
2. Detect the local agent, read the current official MCP docs, show the exact config changes, and wait for your approval before writing them.
3. Confirm the local dev server starts with one command and record the URL for Onlook.
4. Add a Design Workflow section to `AGENTS.md`.

Do not let the agent write MCP config or secrets until you approve the shown diff.

### 3. Connect the tools

Follow `mcp/README.md`. Short version:

1. Create a Stitch API key in Stitch settings. Add the Stitch MCP server to your agent. Keep the key out of git.
2. Install and open Onlook. Connect Onlook MCP from Onlook Settings, Local agents, or add the local HTTP server your agent docs describe.
3. Start the product app. In Onlook, add the codebase or open the folder, then point the canvas at the running local URL.

Official docs to re-check before editing local MCP config:

- Stitch: [stitch.google.com](https://stitch.google.com) and [Stitch MCP setup](https://stitch.withgoogle.com/docs/mcp/setup)
- Onlook: [docs.onlook.com](https://docs.onlook.com) and [Connect your agent app](https://docs.onlook.com/setup/agent-apps)
- Paper (optional): [paper.design/docs/mcp](https://paper.design/docs/mcp)

### 4. Run the loop on a real screen

1. Read `DESIGN.md`.
2. In Stitch, explore a few multi-screen directions that follow those tokens.
3. Create a branch or worktree. Implement the chosen direction.
4. Start the local app. Refine spacing, type, and layout on the live UI in Onlook.
5. Review `git diff`. Commit only after the live UI and the diff both look right.

## Optional: swap Onlook for Paper Desktop

If you prefer Paper Desktop as the visual canvas, keep steps 1 and 2 the same. Use Paper Desktop and Paper MCP for step 3. Setup is in `mcp/README.md` and [paper.design/docs/mcp](https://paper.design/docs/mcp). Paper is optional.

## Safety rules

- Design implementation happens on a branch or worktree. Leave the default branch alone until review.
- Never commit API keys, MCP tokens, or local MCP config that contains secrets.
- `DESIGN.md` records what the product already uses. Update it when the real system changes.
- Stitch screens are exploration. The source of truth after implementation is the running app and the git diff.
