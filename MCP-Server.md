# MCP Server (WSL API)

> **Pro feature · BETA** — see [Free vs Pro](Pro-Version).

The MCP server exposes your WSL environment to AI agents through the [Model Context Protocol](https://modelcontextprotocol.io/) — think of it as a terminal, but for your agent. Claude Desktop and other MCP-compatible clients can list your distros, run commands in them, and drive real interactive shell sessions.

Enable it under **Settings → MCP Server (WSL API)**.

![MCP settings](images/06-mcp.png)

Once enabled, the app shows the server URL and an access token:

![MCP server enabled](images/07-mcp-enabled.png)

## Connecting a client

The server listens on **`http://127.0.0.1:59133/mcp`** and every request must carry the access token as a bearer token:

```
Authorization: Bearer <your token>
```

Copy both values with the buttons next to them. The eye icon reveals the token; the circular arrow generates a new one (any client using the old token stops working immediately).

## Available tools

| Tool | Purpose |
| --- | --- |
| `wsl_list_distros` | List installed distros and which are running |
| `wsl_run_command` | Run a shell command in a distro and return its output |
| `wsl_stop_distro` | Terminate a running distro |
| `wsl_terminal_start` | Open a persistent shell session, returns a `session_id` |
| `wsl_terminal_send` | Send a line of input to an open session |
| `wsl_terminal_read` | Poll an open session for new output |
| `wsl_terminal_list` | List open sessions |
| `wsl_terminal_close` | Close a session |

**One-shot vs. sessions:** `wsl_run_command` runs a command and returns when it finishes. The `wsl_terminal_*` tools keep a real shell alive across calls, which is what you want for a REPL, a build watcher, or anything that needs input after it has started.

**Deliberately not exposed:** creating, deleting, exporting and moving distros are GUI-only. Those are one-way or disk-heavy operations that should have a human confirming them, not an agent.

Closing the server (or quitting the app) closes any open terminal sessions, so nothing is left running in the background.

## Exposing it publicly (Cloudflare Tunnel)

By default the server is bound to `127.0.0.1` and is unreachable from any other machine — including others on your LAN.

If you need a remote client to reach it, the **Expose via Cloudflare Tunnel** toggle creates a temporary public HTTPS URL that forwards to your local server. No Cloudflare account is needed; the app downloads the `cloudflared` helper on first use.

> ⚠️ **Understand what this does.** It puts your MCP server — and everything it can do, including running commands on your machine — on the public internet. Your access token is the *only* thing protecting it. Treat that token like a password, only enable this when you actually need remote access, and turn it off when you're done. Stopping the MCP server also tears down the tunnel.

## Security summary

- Local-only by default (`127.0.0.1`), never LAN-exposed unless you opt in
- Bearer token required on every request, regenerable at any time
- Destructive distro operations are not available to agents
- The token is stored locally on your machine only
