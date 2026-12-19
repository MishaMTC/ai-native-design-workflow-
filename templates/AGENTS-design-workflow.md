## Design Workflow

Use this loop for UI exploration and visual implementation.

1. Read `DESIGN.md` before changing UI. Match existing tokens, type, spacing, and core components.
2. Explore multi-screen directions in Google Stitch using `DESIGN.md` as the brief. Pick one direction before writing product code.
3. Implement on a git branch or worktree. Keep design work off the default branch until review.
4. Start the local app with the command recorded in `DESIGN.md`. Open the live URL in Onlook and refine the running UI through local MCP and the coding agent.
5. Review the git diff before commit. Check layout, tokens, and unrelated file changes.
6. Update `DESIGN.md` when tokens, type, spacing, or core components change.

Optional canvas swap: if this repo uses Paper Desktop instead of Onlook, keep the same loop and use Paper MCP for visual refinement. Check https://paper.design/docs/mcp before changing MCP config.

### Branch and worktree safety

- Create a branch or worktree before visual implementation.
- Keep unrelated fixes off the design branch.
- Do not commit API keys, MCP tokens, or local MCP config that contains secrets.
- Do not force-push or rewrite shared history unless asked.
- If Onlook or another tool uses its own copy of the repo, bring reviewed changes back through git. Do not overwrite the working tree by hand.

### MCP setup

Before editing local MCP config, check the current official docs:

- Stitch: https://stitch.google.com and https://stitch.withgoogle.com/docs/mcp/setup
- Onlook: https://docs.onlook.com/setup/agent-apps
- Paper: https://paper.design/docs/mcp

Show the proposed config change and wait for approval before writing it.
