# AI Workspace

> **Pro feature · BETA** — see [Free vs Pro](Pro-Version). It works, but it's new; [bug reports](https://github.com/bostrot/wsl2-distro-manager/issues) are very welcome.

AI Workspace installs and runs local AI tools for you — inside a **dedicated, isolated WSL distro**, so nothing lands in the distros you actually work in.

![AI Workspace](images/03-ai-workspace.png)

## The tools

| Tool | What it is | Dashboard |
| --- | --- | --- |
| **[Hermes Agent](https://github.com/NousResearch/hermes-agent)** | Self-improving AI agent from Nous Research with persistent memory | `http://127.0.0.1:9119` |
| **[OpenClaw](https://github.com/openclaw/openclaw)** | Personal AI assistant with a web Control UI | `http://127.0.0.1:18789` |
| **[Open WebUI](https://github.com/open-webui/open-webui)** | Self-hosted chat UI for local and remote models | `http://localhost:8083` |

These are independent third-party projects — this app just installs and supervises them.

## How it works

Everything runs in a distro called **`ai-workspace`**, created automatically the first time you use the page (`wsl --install Ubuntu --name ai-workspace`). It is deliberately separate from any existing `Ubuntu` distro you may have — tools installed here are invisible to your other instances and vice versa.

Open WebUI runs in Docker. The base Ubuntu image doesn't ship Docker, so the app installs `docker.io` on first use of a Docker-backed tool and starts the daemon when needed.

## Using it

Each tool card has four actions:

- **Install** — downloads and installs the tool inside the `ai-workspace` distro
- **Start** / **Stop** — runs or stops the tool's background service
- **Open Dashboard** — appears once a tool is running; opens its web UI in your browser
- **Uninstall** — removes the tool (asks for confirmation first)

The status dot and badge show whether a tool is *Not Installed*, *Stopped*, or *Running*.

**Open Dashboard** waits until the web UI actually answers before opening your browser. Hermes and OpenClaw each start their own dashboard server on demand (OpenClaw's link is a single-use pairing URL, so the app fetches a fresh one each time); Open WebUI is served on a fixed port.

## Good to know

- **First install takes a while.** Creating the distro plus installing a tool can take several minutes — Hermes pulls Python, Node, ffmpeg and a sizeable git checkout.
- **Watch your disk space.** These installs are not small, and Docker images add more on top. Open WebUI in particular does write-heavy first-run database setup and will fail (container exits) if the drive is nearly full. If a tool keeps dying right after starting, check free space on `C:` first.
- **Status is checked in the background at app start,** and the last confirmed state is remembered between launches — so the page usually shows real status immediately instead of a spinner.
- **Removing everything:** uninstall the tools you no longer want, or delete the whole `ai-workspace` distro from the Home page to reclaim all the space at once.

## Troubleshooting

**"Not installed" even though I installed it**
Usually the Docker daemon wasn't running when the check ran. The app now starts it before checking, so reopening the page (or hitting Retry) should sort it out.

**Install reports success but nothing is there**
Older versions could report success when the download actually failed. Update to the latest version — installs now fail loudly instead.

**Dashboard opens but shows an empty response**
The tool's web server hadn't finished starting. The app now waits for the URL to respond before opening it; if it still fails, the tool likely crashed — check free disk space and try Stop → Start.
