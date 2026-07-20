# MCP Server Setup Guide for Claude Code

A complete reference for setting up Model Context Protocol (MCP) servers in Claude Code, with specific instructions for GitLab and Redmine.

> **This guide is for Claude Code (the CLI), not Claude Desktop.**
>
> The two products use different config paths and CLI tools:
>
> | | Claude Code (CLI) | Claude Desktop (app) |
> |---|---|---|
> | Config file | `~/.claude.json` | `~/.config/Claude/claude_desktop_config.json` |
> | Add server via | `claude mcp add ...` CLI | Hand-edit the JSON file |
> | Env var scoping | `--env` flag / config `env` block | Usually exported in `~/.bashrc` |
>
> A config written for one will not be read by the other. If a colleague hands you desktop-app instructions, treat them as reference — the layout is right, but the file path and workflow differ.

---

## Table of Contents

1. [What MCP Servers Are](#what-mcp-servers-are)
2. [Core CLI Commands](#core-cli-commands)
3. [Configuration Scopes](#configuration-scopes)
4. [Transport Types](#transport-types)
5. [General Examples](#general-examples)
6. [Authentication Methods](#authentication-methods)
7. [Configuration Storage Locations](#configuration-storage-locations)
8. [Verifying Servers Are Connected](#verifying-servers-are-connected)
9. [GitLab + Redmine Setup (Specific)](#gitlab--redmine-setup-specific)
10. [Troubleshooting](#troubleshooting)
11. [Security Notes](#security-notes)
12. [Quick Reference Cheat Sheet](#quick-reference-cheat-sheet)

---

## What MCP Servers Are

**Model Context Protocol (MCP)** is an open standard that lets Claude Code connect to external tools and data sources — issue trackers, databases, design systems, browsers, APIs, and more. Instead of copying data into chat, MCP servers let Claude access these systems directly.

MCP servers extend Claude's capabilities by exposing:
- **Tools** (like "search issues" or "execute SQL")
- **Resources** (like documentation or config files Claude can reference)

---

## Core CLI Commands

All MCP operations outside a session use the `claude mcp` command family:

| Command | Purpose |
|---------|---------|
| `claude mcp add` | Register a new server |
| `claude mcp list` | Show all servers and their status |
| `claude mcp remove <name>` | Unregister a server |
| `claude mcp get <name>` | View detailed config for a server |

Inside a session, use `/mcp` to authenticate, view tools, and manage servers interactively.

---

## Configuration Scopes

MCP servers are stored at three different scopes. Choose based on who needs access:

### 1. Local Scope (Default)
- **File**: `~/.claude.json` (user config, project-specific entry)
- **Access**: Only you, only this project
- **Use when**: You're testing a server or connecting to personal tools
- **Command**: `claude mcp add <name> <url>` (or omit `--scope local`)

### 2. Project Scope
- **File**: `.mcp.json` in your project root (checked into version control)
- **Access**: Everyone who clones the repo
- **Use when**: Your team needs the same servers (GitHub, Sentry, databases)
- **Command**: `claude mcp add --scope project <name> <url>`

### 3. User Scope
- **File**: `~/.claude.json` (top-level `mcpServers` key)
- **Access**: Only you, all your projects
- **Use when**: You have personal tool integrations (GitHub personal token, Notion workspace)
- **Command**: `claude mcp add --scope user <name> <url>`

---

## Transport Types

MCP servers communicate via different protocols:

### HTTP (Hosted Services)
- Server runs on a remote URL
- No local setup required
- Best for: SaaS tools (Sentry, Linear, Figma, Notion)
- Example: `claude mcp add --transport http sentry https://mcp.sentry.dev/mcp`

### SSE (Server-Sent Events)
- Server streams messages over HTTP
- Similar to HTTP but handles push messages
- Example: `claude mcp add --transport sse myserver https://myserver.example.com`

### Stdio (Local Process)
- Claude Code launches a program on your machine
- Full access to local filesystem, databases, browsers
- Best for: Tools requiring authentication, local resources, or tight integrations
- Example: `claude mcp add playwright -- npx -y @playwright/mcp@latest`

---

## General Examples

### Example 1: Add Claude Code Documentation Server (HTTP, no auth)

```bash
claude mcp add --transport http claude-code-docs https://code.claude.com/docs/mcp
claude mcp list
```

Expected output:
```
✔ Connected   · claude-code-docs
```

Use it in a session:
```
Look up what MCP_TIMEOUT does in the docs
```

### Example 2: Add Playwright Browser Server (Stdio)

Enables Claude to control a browser, click links, read pages, and screenshot:

```bash
claude mcp add playwright -- npx -y @playwright/mcp@latest
claude mcp list
```

Use it in a session:
```
Use playwright to visit https://example.com and tell me the page title
```

### Example 3: Add GitHub Server (HTTP with Token)

Get a personal access token from GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token with `repo` and `read:user` scopes.

```bash
export GITHUB_TOKEN="ghp_YOUR_TOKEN_HERE"
claude mcp add --transport http github \
  https://mcp-server-github.herokuapp.com/mcp \
  --header "Authorization: Bearer $GITHUB_TOKEN"
```

### Example 4: Share Servers with Your Team via .mcp.json

Create `.mcp.json` in your project root:

```json
{
  "mcpServers": {
    "claude-code-docs": {
      "type": "http",
      "url": "https://code.claude.com/docs/mcp"
    },
    "github": {
      "type": "http",
      "url": "https://mcp-server-github.herokuapp.com/mcp",
      "headers": {
        "Authorization": "Bearer ${GITHUB_TOKEN}"
      }
    },
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@playwright/mcp@latest"]
    }
  }
}
```

Environment variables like `${GITHUB_TOKEN}` are expanded at runtime. Commit this to version control:

```bash
git add .mcp.json
git commit -m "Add MCP servers: docs, github, playwright"
```

---

## Authentication Methods

### OAuth (Browser Sign-in)

Servers like Sentry, Linear, Notion, and Slack use OAuth:

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
claude mcp list   # Will show: ! Needs authentication
claude            # Start a session
```

Inside the session:
```
/mcp
```
Select `sentry` → Press Enter → Choose `Authenticate` → Browser opens → Approve access

### API Tokens via Environment Variables

```bash
export MY_API_TOKEN="sk_live_abc123..."
claude mcp add --transport http myserver https://myserver.example.com \
  --header "Authorization: Bearer $MY_API_TOKEN"
```

Or inline at launch:
```bash
MY_API_TOKEN="sk_live_abc123..." claude
```

For `.mcp.json` entries, use variable expansion:
```json
{
  "mcpServers": {
    "myserver": {
      "type": "http",
      "url": "https://myserver.example.com",
      "headers": {
        "Authorization": "Bearer ${MY_API_TOKEN}"
      }
    }
  }
}
```

### Via --header Flag

```bash
claude mcp add --transport http myapi https://api.example.com/mcp \
  --header "X-API-Key: secret123" \
  --header "Authorization: Bearer token456"
```

---

## Configuration Storage Locations

| Scope | File | Notes |
|-------|------|-------|
| `local` | `~/.claude.json` | Project-specific entry under the project key |
| `project` | `.mcp.json` (in project root) | Committed to version control |
| `user` | `~/.claude.json` | Top-level `mcpServers` key |

**Windows paths:**
- `~/.claude.json` → `%USERPROFILE%\.claude.json`
- `.mcp.json` → stays in project root

**Custom config directory:**
If you set the `CLAUDE_CONFIG_DIR` environment variable, Claude Code reads `.claude.json` from that directory instead of `~`.

---

## Verifying Servers Are Connected

### From the Shell

```bash
claude mcp list
```

Output example:
```
✔ Connected   · claude-code-docs
✔ Connected   · github
✔ Connected   · playwright
! Needs authentication · sentry
✘ Failed to connect · broken-server
```

Status meanings:

| Status | Meaning | Action |
|--------|---------|--------|
| `✔ Connected` | Ready to use | Use it in your session |
| `! Needs authentication` | Requires sign-in | Run `/mcp` inside a session to authenticate |
| `! Connected · tools fetch failed` | Server started but tools didn't load | Often missing API key or env var |
| `✘ Failed to connect` | URL unreachable or stdio command failed | Check URL, network, or run the command manually |
| `✘ Connection error` | Connection threw an error | See `/mcp` details or check server logs |

### Inside a Claude Code Session

```bash
claude
```

Then:
```
/mcp
```

This shows all registered servers, their status, tools each provides, and lets you authenticate/reconnect/remove.

---

## GitLab + Redmine Setup (Specific)

### Prerequisites (one-time, both servers)

1. **Node.js + npx** (for GitLab server)
   - Check: `node --version && npx --version`
   - If missing, install Node.js 18+:
     ```bash
     sudo apt install nodejs npm     # Ubuntu/Debian
     ```
     Or via nvm (recommended if you already use it).

2. **Install approach — pick one** (for the GitLab MCP server package)

   You have two ways to make the server package available to Claude Code:

   - **Option 1 — Global install (recommended if you want fast startup and no per-launch downloads):**
     ```bash
     npm install -g @zereight/mcp-gitlab
     ```
     The package sits on disk permanently. `npx` finds it instantly on each Claude Code launch, no network fetch.

     > **Do NOT use `sudo` if Node was installed via nvm** — nvm's global directory is inside your `$HOME`, so `sudo npm ...` will fail with `sudo: npm: command not found` because sudo strips your PATH. Just drop the `sudo`.
     >
     > Only use `sudo` if `which npm` shows a system path like `/usr/bin/npm` or `/usr/local/bin/npm`. In that case:
     > ```bash
     > sudo env "PATH=$PATH" npm install -g @zereight/mcp-gitlab
     > ```

   - **Option 2 — On-demand fetch via `npx -y`:**
     No pre-install. First launch downloads into npm's cache (30–60s), subsequent launches use the cache. Auto-picks up newer versions the next time npm's cache refreshes.

   Redmine is analogous: `uvx` does on-demand for Python, and there's no need to pre-install unless you want to.

3. **uv + uvx** (for Redmine server — Python tool runner)
   - Check: `uvx --version`
   - If missing, install:
     ```bash
     curl -LsSf https://astral.sh/uv/install.sh | sh
     ```
   - Then restart your shell or `source ~/.bashrc`.

4. **Locate your Claude Code config file**
   - Path: `~/.claude.json`
   - MCP servers live under either:
     - Top-level `"mcpServers": { ... }` → **user scope** (available in every project), OR
     - Under a project entry: `"projects": { "/home/vryno/vryno-workspace": { "mcpServers": { ... } } }` → **local scope** (that project only)

---

### Step 1 — Get a GitLab Personal Access Token

1. Open `https://git.ti2.in/-/user_settings/personal_access_tokens`
2. Click **Add new token**
3. Name it (e.g., `claude-code-mcp`)
4. Set an expiry date
5. Select scopes: **`api`** (mandatory), and **`read_user`**, **`read_repository`** as needed
6. Click **Create personal access token**
7. **Copy the token immediately** — GitLab shows it only once. Store it somewhere safe (password manager).

---

### Step 2 — Get a Redmine API Key

1. Open `https://mypmstudio.com/my/account`
2. Look at the right sidebar under **API access key**
3. Click **Show** (or **Reset** if none exists)
4. Copy the key.

---

### Step 3 — Add Both Servers to Config

**Which GitLab package to use:** `@zereight/mcp-gitlab` (community-maintained fork).
The original `@modelcontextprotocol/server-gitlab` was archived and no longer speaks the current MCP protocol — using it causes `! Connected · tools fetch failed` on current Claude Code. See the [Troubleshooting section](#tools-fetch-failed-on-gitlab) for details.

Whether you globally installed `@zereight/mcp-gitlab` (Option 1 in Prerequisites) or want to fetch on demand (Option 2), the command below is the same — `npx` will use the global copy if present, otherwise download it.

**Option A — using the CLI (recommended, less error-prone):**

```bash
claude mcp add --scope user gitlab \
  --env GITLAB_PERSONAL_ACCESS_TOKEN=YOUR_GITLAB_TOKEN \
  --env GITLAB_API_URL=https://git.ti2.in/api/v4 \
  -- npx -y @zereight/mcp-gitlab

claude mcp add --scope user redmine \
  --env REDMINE_URL=https://mypmstudio.com/ \
  --env REDMINE_API_KEY=YOUR_REDMINE_KEY \
  -- uvx --from mcp-redmine==2025.09.03.141435 --refresh-package mcp-redmine mcp-redmine
```

Drop `--scope user` if you only want them in the current project.

**Option B — edit `~/.claude.json` directly:**

Open the file and add the block under the top-level `"mcpServers"` key (create it if missing). Replace the placeholder tokens with your real values from Steps 1 and 2:

```json
"mcpServers": {
  "gitlab": {
    "command": "npx",
    "args": ["-y", "@zereight/mcp-gitlab"],
    "env": {
      "GITLAB_PERSONAL_ACCESS_TOKEN": "paste-gitlab-token-here",
      "GITLAB_API_URL": "https://git.ti2.in/api/v4"
    }
  },
  "redmine": {
    "command": "uvx",
    "args": [
      "--from",
      "mcp-redmine==2025.09.03.141435",
      "--refresh-package",
      "mcp-redmine",
      "mcp-redmine"
    ],
    "env": {
      "REDMINE_URL": "https://mypmstudio.com/",
      "REDMINE_API_KEY": "paste-redmine-key-here"
    }
  }
}
```

Save the file.

> **Note on `npx -y` after global install:** If you did the global install in Prerequisites, `npx -y @zereight/mcp-gitlab` will simply invoke the global copy without any download — the `-y` flag only matters if npm needs to fetch. Keeping `-y` in the command means the same config works whether or not the global install is present.

---

### Step 4 — Verify

```bash
claude mcp list
```

Expected:
```
✔ Connected · gitlab
✔ Connected · redmine
```

First run may take 30–60 seconds while `npx` and `uvx` download packages. If it times out:

```bash
MCP_TIMEOUT=60000 claude mcp list
```

---

### Step 5 — Test Inside a Session

```bash
claude
```

Then try:
- **GitLab**: `List my open merge requests on git.ti2.in`
- **Redmine**: `Show me my open Redmine issues`

Inside a session, `/mcp` shows connection status and the list of tools each server exposes.

---

## Troubleshooting

### General

| Symptom | Fix |
|---|---|
| `✘ Failed to connect` on gitlab | Run `npx -y @zereight/mcp-gitlab` manually — check for install errors |
| `✘ Failed to connect` on redmine | Run `uvx --from mcp-redmine==2025.09.03.141435 mcp-redmine` manually |
| `! Connected · tools fetch failed` on gitlab | You're using the archived `@modelcontextprotocol/server-gitlab`. Swap to `@zereight/mcp-gitlab` — see below. |
| `! Connected · tools fetch failed` (general) | Token/API key wrong or expired, or MCP protocol version mismatch. Regenerate the token or swap to a maintained server package. |
| GitLab 401 errors | Token scope missing `api`, or token expired |
| Redmine 401 errors | API key wrong, or REST API not enabled in Redmine admin settings |
| Config edits ignored | Restart your Claude Code session — config is read at startup |
| `sudo: npm: command not found` when doing global install | Node is nvm-managed. Drop the `sudo` — nvm globals go into your `$HOME`, no root needed. Run `which npm && npm config get prefix` to confirm. |

<a id="tools-fetch-failed-on-gitlab"></a>

### `! Connected · tools fetch failed` on GitLab — the archived-package issue

**Symptom:** `claude mcp list` shows the gitlab server as `! Connected · tools fetch failed`, but running the server manually (`GITLAB_PERSONAL_ACCESS_TOKEN=... GITLAB_API_URL=... npx @modelcontextprotocol/server-gitlab`) prints `GitLab MCP Server running on stdio` and hangs healthily. Curl-testing the token against the GitLab API also works fine.

**Cause:** `@modelcontextprotocol/server-gitlab` was one of Anthropic's original reference MCP servers and was archived in 2025. It still installs and its process starts fine, but it responds to the MCP handshake's tool-list request in a format that current Claude Code (which speaks a newer MCP protocol version) doesn't accept. The transport works; the handshake schema doesn't.

**Fix:** Swap to the community-maintained fork `@zereight/mcp-gitlab`:

```bash
claude mcp remove gitlab --scope user
claude mcp add --scope user gitlab \
  --env GITLAB_PERSONAL_ACCESS_TOKEN=YOUR_TOKEN \
  --env GITLAB_API_URL=https://git.ti2.in/api/v4 \
  -- npx -y @zereight/mcp-gitlab
claude mcp list
```

Expected: `✔ Connected · gitlab`.

**Diagnostic order that led to this fix** (save this thinking pattern for future MCP issues):

1. **Test the token independently** — `curl -H "PRIVATE-TOKEN: $TOKEN" https://git.ti2.in/api/v4/user` → if user JSON returns, auth is fine.
2. **Run the server manually** — if it prints "running on stdio" and hangs, the process is healthy and the issue is protocol-level, not process-level.
3. **Both above pass but Claude Code still fails** → server package is out of date. Swap to a maintained fork.

### "No MCP servers configured"

**Causes:**
- You added the server in a different project (local scope is project-specific)
- Server is at wrong scope, or you're in wrong directory

**Fixes:**
```bash
# Add the server with --scope user if you want it everywhere
claude mcp add --scope user --transport http <name> <url>

# Or navigate to the project where you added it
cd /path/to/project
claude mcp list
```

### "Failed to connect" or "Connection error"

For **HTTP servers**, test the URL:
```bash
curl -I https://mcp.sentry.dev/mcp
```
- **200 or 404**: URL reachable; check authentication
- **401 or 403**: Need to authenticate; use `/mcp` to sign in
- **No response**: Check URL and network

For **stdio servers**, run the command manually:
```bash
npx -y @playwright/mcp@latest
```
Check if the command starts, errors, or needs a dependency installed.

### "Connection timed out at startup"

First-time stdio installs can take 30+ seconds. Increase the timeout:
```bash
MCP_TIMEOUT=60000 claude
```
Or in PowerShell:
```powershell
$env:MCP_TIMEOUT = "60000"; claude
```

### Server connects but no tools appear

The server likely needs an environment variable (API key). Add it when registering:
```bash
claude mcp add --transport http myserver https://myserver.example.com \
  --env MY_API_KEY=secret123
```

Or in `.mcp.json`:
```json
{
  "mcpServers": {
    "myserver": {
      "type": "http",
      "url": "https://myserver.example.com",
      "env": {
        "MY_API_KEY": "${MY_API_KEY}"
      }
    }
  }
}
```

### Changes to .mcp.json don't take effect

Claude Code reads `.mcp.json` at session startup. Exit and restart your session after editing.

---

## Security Notes

- **Never commit `~/.claude.json`** — it contains your tokens.
- **For team-shared `.mcp.json`**, use `${GITLAB_TOKEN}` / `${REDMINE_KEY}` env-var references instead of hardcoded tokens, and have each teammate export the vars in their shell.
- **Rotate tokens** if you ever paste config into chat/screenshots.
- **Set expiry dates** on personal access tokens.
- **Minimum scope**: only grant the scopes you actually need (`api` for GitLab is usually the minimum required).

---

## Quick Reference Cheat Sheet

```bash
# Add servers
claude mcp add --transport http <name> <url>                    # HTTP server
claude mcp add --transport http <name> <url> --scope project    # Share with team
claude mcp add --scope user --transport http <name> <url>       # All your projects
claude mcp add <name> -- npx -y @package/mcp                    # Local stdio server
claude mcp add --transport http <name> <url> \
  --header "Authorization: Bearer $TOKEN"                       # With auth token

# Manage servers
claude mcp list                                                  # Show all servers
claude mcp get <name>                                            # View server config
claude mcp remove <name>                                         # Remove a server
claude mcp remove <name> --scope user                            # Remove from specific scope

# Use servers
claude                                                           # Start session
/mcp                                                             # Inside session: manage servers
/mcp authenticate <name>                                         # Inside session: OAuth sign-in

# Environment
MCP_TIMEOUT=60000 claude                                         # Increase startup timeout
CLAUDE_CONFIG_DIR=/custom/path claude                            # Custom config location
```

---

## Reference Links

- Official Claude Code MCP docs: `https://code.claude.com/docs/en/mcp.md`
- GitLab MCP server: `https://github.com/modelcontextprotocol/servers/tree/main/src/gitlab`
- Redmine MCP server: `https://pypi.org/project/mcp-redmine/`
- MCP specification: `https://modelcontextprotocol.io/`
