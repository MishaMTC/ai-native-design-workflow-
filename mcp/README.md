# MCP setup checklist

Connect Google Stitch MCP and Onlook local MCP to the coding agent you already use. Paper Desktop MCP is optional.

**Check official docs before editing local MCP config.** Product setup changes. If a command, flag, endpoint, or config key on this page disagrees with the current official page, follow the official page and do not invent a replacement.

Official docs:

- Stitch product: https://stitch.google.com
- Stitch MCP setup: https://stitch.withgoogle.com/docs/mcp/setup
- Onlook docs: https://docs.onlook.com
- Onlook agent apps: https://docs.onlook.com/setup/agent-apps
- Onlook agent setup: https://docs.onlook.com/agents/setup.md
- Paper MCP: https://paper.design/docs/mcp
- Cursor MCP: https://cursor.com/docs/mcp
- Claude Code MCP: https://code.claude.com/docs/en/mcp
- Codex MCP: https://developers.openai.com/codex/mcp
- T3 MCP and skills: https://t3.codes/docs/tools

Rules:

- Show the proposed config change and wait for approval before writing it.
- Prefer user-level config. Do not commit API keys, tokens, or local MCP credentials.
- Re-read the official page in the current session. Do not rely on memory for flags.

## Google Stitch MCP

Stitch is a remote MCP server. Official setup currently documents:

- Server URL: `https://stitch.googleapis.com/mcp`
- Recommended auth: Stitch API key in the `X-Goog-Api-Key` header
- Key location: Stitch Settings, API key section, Create key
- Optional auth: gcloud Application Default Credentials, documented on the same Stitch MCP setup page

Confirm those values on https://stitch.withgoogle.com/docs/mcp/setup before you configure a client. If https://stitch.google.com does not show MCP setup, use the Stitch docs URL above.

### Shared Stitch steps

1. Sign in to Stitch with a Google account.
2. Open Stitch Settings and create an API key.
3. Store the key in the agent secret store or a local environment variable. Do not put it in git.
4. Add the Stitch MCP server with the method for your agent below.
5. Verify by asking the agent to list Stitch projects.

### Cursor

Official Stitch docs currently show a project file at `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "stitch": {
      "url": "https://stitch.googleapis.com/mcp",
      "headers": {
        "X-Goog-Api-Key": "YOUR-API-KEY"
      }
    }
  }
}
```

Cursor also documents a user-level file at `~/.cursor/mcp.json`. Prefer user-level config so the key is not committed. Cursor docs say header values can use `${env:NAME}`. If you use that, confirm the current Cursor MCP page still supports it, then keep the real key out of the repo.

Re-check: https://stitch.withgoogle.com/docs/mcp/setup and https://cursor.com/docs/mcp

### Claude Code

Official Stitch docs currently show:

```shell
claude mcp add stitch \
  --transport http https://stitch.googleapis.com/mcp \
  --header "X-Goog-Api-Key: YOUR-API-KEY" \
  -s user
```

`-s user` saves to the user Claude config. `-s project` saves to `./.mcp.json`. Prefer user scope. Verify with `claude mcp list` or `/mcp` in a session.

Re-check: https://stitch.withgoogle.com/docs/mcp/setup and https://code.claude.com/docs/en/mcp

### Codex

Official Stitch docs currently show this in Codex MCP config:

```toml
[mcp_servers.stitch]
url = "https://stitch.googleapis.com/mcp"

[mcp_servers.stitch.http_headers]
"X-Goog-Api-Key" = "YOUR-API-KEY"
```

Codex docs also document `env_http_headers` for header values read from environment variables. If you use that, confirm the current Codex config reference, and keep the key out of git.

Default user config path in Codex docs: `~/.codex/config.toml`.

Re-check: https://stitch.withgoogle.com/docs/mcp/setup and https://developers.openai.com/codex/mcp

### T3

T3 docs currently say:

- Add or edit MCP servers in Settings, Tools, or ask an agent to add one.
- You can also edit `~/.t3/userdata/settings.json` under `mcpServers`.
- Never put a key or token in that file. Name an environment variable instead, as `${NAME}`, `${NAME:-default}`, or `${env:NAME}`.
- T3 does not edit Claude, Codex, or Cursor MCP files. Servers found in those agents can be copied into T3 from Settings, Tools.

Add a remote Stitch server with the URL and `X-Goog-Api-Key` header from the current Stitch docs. Use an environment variable for the key.

Re-check: https://t3.codes/docs/tools and https://stitch.withgoogle.com/docs/mcp/setup

## Onlook Desktop and local MCP

Onlook runs a local MCP server while the desktop app is open. Official docs currently document:

- Local URL: `http://127.0.0.1:47820/mcp`
- Auth: OAuth. Onlook has no API key. The user chooses Allow in Onlook.
- Install: https://docs.onlook.com/start/install and https://onlook.com/install
- Current desktop support in Onlook docs: Mac and Windows

Confirm the URL on https://docs.onlook.com/setup/agent-apps before you configure a client. Agent setup details: https://docs.onlook.com/agents/setup.md

### Shared Onlook steps

1. Install and open Onlook. Leave it open while the agent uses MCP.
2. Prefer Onlook Settings, Local agents, Connect, for Claude Code or Codex.
3. For another agent, use Manual setup in Onlook, or add an HTTP MCP server named `onlook` at the local URL with OAuth.
4. When Onlook asks whether to allow the app, choose Allow.
5. Ask the agent: `Is Onlook connected?`
6. Add the product codebase in Onlook, or open the folder. Start the app. Record the local URL from `DESIGN.md`.

Onlook agent docs say a cloud or remote agent cannot reach this local server. Use an agent running on the same computer as Onlook.

Do not copy Onlook `tokenUrl` values into chat, git, or shared files. Use the connection file only when the official Onlook agent docs say the client cannot sign in.

### Cursor

Onlook docs currently say any agent that can add an MCP server can connect. Add an HTTP MCP server named `onlook` at `http://127.0.0.1:47820/mcp`. If Cursor asks how to sign in, choose OAuth.

Cursor MCP config lives in `.cursor/mcp.json` or `~/.cursor/mcp.json`. Re-check the current Onlook and Cursor MCP pages for the exact JSON shape before writing it. Do not invent extra keys.

You can also paste Onlook's Manual setup prompt into Cursor and follow what it asks.

### Claude Code

Preferred: Onlook Settings, Local agents, Connect next to Claude Code.

Manual command currently documented by Onlook:

```shell
claude mcp add --transport http --scope user onlook http://127.0.0.1:47820/mcp
```

Then in Claude Code type `/reload-plugins`, then `/mcp`, choose `onlook`, and Authenticate. Choose Allow in Onlook.

Re-check: https://docs.onlook.com/setup/agent-apps

### Codex

Preferred: Onlook Settings, Local agents, Connect next to ChatGPT Codex.

Manual command currently documented by Onlook:

```shell
codex mcp add onlook --url http://127.0.0.1:47820/mcp
```

Codex opens a browser tab to sign in. Choose Allow in Onlook. Start a new Codex thread if Onlook tools do not appear.

Re-check: https://docs.onlook.com/setup/agent-apps

### T3

Add an HTTP MCP server named `onlook` with URL `http://127.0.0.1:47820/mcp` in T3 Settings, Tools, or in `~/.t3/userdata/settings.json`. Onlook signs in with OAuth. Sign in from T3 if T3 asks. T3 docs say a server that signs in with OAuth needs signing in again in T3.

Onlook local MCP only works while Onlook is open on the same machine as the T3 environment that runs the agent.

Re-check: https://t3.codes/docs/tools and https://docs.onlook.com/setup/agent-apps

## Optional: Paper Desktop MCP

Use this only if you swap Onlook for Paper Desktop.

Official docs: https://paper.design/docs/mcp

Current Paper docs say:

1. Download and open Paper Desktop from https://paper.design/downloads. Opening the app starts the MCP server and installs the Paper CLI.
2. In Paper, open the MCP panel or the Connect your agent dialog.
3. Pick the agent and click Add to that agent.
4. Restart the agent if the docs say to.

Manual steps currently documented by Paper:

- Claude Code plugin:

```shell
claude plugin marketplace add paper-design/agent-plugins && claude plugin install paper-desktop@paper
```

- Codex CLI, using the Paper CLI path copied from the Paper MCP panel:

```shell
codex mcp add paper -- /path/to/paper mcp
```

- Cursor: add Paper from the Cursor Marketplace, click Add to Cursor in Paper, or run `/add-plugin paper-desktop` in the agent panel.

Paper docs also mention an older local HTTP endpoint and a remote Paper MCP URL. Prefer the current Connect your agent flow. If you still have an older HTTP entry, follow the update steps on https://paper.design/docs/mcp.

Paper's current MCP page lists Claude, Codex, Cursor, and other agents for one-click setup. If you use T3, copy the current Paper CLI command from Paper Desktop, then add it in T3 using the server shape in https://t3.codes/docs/tools.

## Verify

- [ ] Stitch MCP tools are available in the agent
- [ ] Onlook is open and Onlook MCP tools are available, or Paper MCP tools are available if you swapped canvases
- [ ] The product dev server is running
- [ ] `DESIGN.md` records the local URL and port
- [ ] No API keys or MCP tokens are staged in git
