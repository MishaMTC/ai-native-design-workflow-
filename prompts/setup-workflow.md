# Setup prompt

Paste everything below this line into a coding agent opened on the **target product repo**.

---

You are setting up a $0-extra design workflow on this repository. Work in this repo only. Do not invent design tokens, CLI flags, MCP endpoints, or config keys.

Goal: leave this repo ready for a 3-step loop:

1. `DESIGN.md` holds the real design system.
2. Google Stitch is used for multi-screen exploration against `DESIGN.md`.
3. Implementation happens on a git branch or worktree, then visual refinement happens on the live app in Onlook through local MCP and this coding agent.

Optional swap: if the user asks for Paper Desktop instead of Onlook, use Paper Desktop MCP and keep the rest of the loop the same. Check https://paper.design/docs/mcp before editing config.

Follow these steps in order. Stop and ask when a step says to wait.

## 1. Audit the design system and write DESIGN.md

Inspect the repo. Read, do not guess:

- Framework and styling: `package.json`, lockfile, Next.js / Vite / other app config
- Tailwind or CSS: `tailwind.config.*`, `@theme`, CSS variables, global stylesheets
- Fonts: `next/font`, `@font-face`, font package imports, loaded family names
- Color tokens: CSS variables, Tailwind theme colors, semantic names actually used in components
- Spacing, radius, shadow, breakpoint, and container values that the code uses
- Layout grid: max widths, columns, gutters, page padding
- Core components: buttons, inputs, navigation, cards, dialogs, and other repeated UI
- Existing design docs, Storybook, or token files

Then write a factual `DESIGN.md` in the repo root. If `DESIGN.md` already exists, update it from the code. Do not replace real values with a generic theme.

Use this structure:

- Product and stack
- Color tokens (name, value, where it is defined, where it is used)
- Typography scale (family, weights, sizes, line heights)
- Spacing and grid
- Core components and their variants
- Visual do / don't rules taken from the current UI
- Open questions where the code is inconsistent

If two sources disagree, record both and mark the conflict. Do not silently pick a winner.

## 2. Detect the local agent and prepare MCP setup

Detect which agent or IDE is running this session: Cursor, Claude Code, Codex, T3, or another client.

Then check the **latest official setup docs** before proposing any config change:

- Google Stitch MCP: https://stitch.google.com and https://stitch.withgoogle.com/docs/mcp/setup
- Onlook Desktop and local MCP: https://docs.onlook.com, https://docs.onlook.com/setup/agent-apps, and https://docs.onlook.com/agents/setup.md
- Optional Paper Desktop MCP: https://paper.design/docs/mcp
- This agent's own MCP docs:
  - Cursor: https://cursor.com/docs/mcp
  - Claude Code: https://code.claude.com/docs/en/mcp
  - Codex: https://developers.openai.com/codex/mcp
  - T3: https://t3.codes/docs/tools

Rules for this step:

- If an endpoint, command, flag, or config key is not on the current official page, do not use it.
- Do not invent secret endpoints or placeholder config keys.
- Never write API keys, tokens, or `tokenUrl` values into the repo, chat logs you save, or committed files.
- Prefer user-level MCP config over project files that could be committed.
- Show the exact files and commands you propose to change.
- Wait for explicit user approval before writing any MCP config, installing plugins, or running commands that change agent settings.

After approval, apply only the approved changes. Then tell the user how to verify:

- Stitch: list Stitch projects or otherwise confirm the Stitch MCP tools are available.
- Onlook: Onlook must be open. Confirm Onlook MCP tools are available. If Onlook asks to allow the app, the user chooses Allow.

If a required app is missing, stop and give the official install link. Do not download installers unless the user asks.

## 3. Verify the local dev server

Find the project's documented start command (`package.json` scripts, README, or Makefile). Prefer one command, such as `npm run dev`, `pnpm dev`, or `bun dev`.

Start the server if it is not already running. Confirm it serves the app. Record:

- The command
- The local URL and port
- Any env file the app needs to boot

Write those three facts into `DESIGN.md` under a short "Local app" heading so Onlook can open the live URL.

If the server fails, report the error and stop. Do not change app architecture to force a boot unless the user asks.

## 4. Add the Design Workflow section to AGENTS.md

If `AGENTS.md` does not exist, create it. If it exists, append a section. Do not delete existing instructions.

Add a short **Design Workflow** section that documents:

1. Read `DESIGN.md` before UI work.
2. Explore multi-screen directions in Google Stitch using `DESIGN.md`.
3. Implement on a git branch or worktree. Do not implement design exploration on the default branch.
4. Start the local app and refine the live UI in Onlook (or Paper Desktop if that is the chosen canvas).
5. Review the git diff before commit.
6. Update `DESIGN.md` when tokens or core components change.

Branch and worktree safety rules to include:

- Create a branch or worktree before visual implementation.
- Keep unrelated work off that branch.
- Do not commit secrets or local MCP credentials.
- Do not force-push or rewrite shared history unless the user asks.

## Done criteria

Report back with:

- Path to `DESIGN.md` and a short summary of what you recorded
- Detected agent
- MCP changes you proposed, and whether the user approved them
- Dev server command, URL, and port
- Confirmation that `AGENTS.md` contains the Design Workflow section
- Any official doc page whose current instructions differed from what you expected

Do not start a full redesign in this setup pass. Setup only.
