# Features

A tour of the app, page by page. Features marked **BETA** in the UI are new and still settling — they work, but expect rough edges and please [report anything odd](https://github.com/bostrot/wsl2-distro-manager/issues).

- [Managing instances](#managing-instances)
- [Creating an instance](#creating-an-instance)
- [Snippets (Quick Actions)](#snippets-quick-actions)
- [Templates](#templates)
- [Mount Disk](#mount-disk)
- [Settings](#settings)
- [Turnkey images](#turnkey-images)
- [Docker images](#docker-images)

See also: **[AI Workspace](AI-Workspace)** · **[MCP Server](MCP-Server)** · **[Remote WSL](Remote-WSL)** · **[Free vs Pro](Pro-Version)**

---

## Managing instances

The Home page lists every WSL distro on your machine with its current size. Click the chevron on the right of an entry to reveal its actions.

![Instance actions](images/02-distro-actions.png)

From left to right, the actions are:

| Action | What it does |
| --- | --- |
| **Open in Explorer** | Opens the distro's filesystem in Windows Explorer |
| **Open terminal** | Starts a shell in the distro (uses your configured terminal, default `wt.exe`) |
| **Open in VS Code** | Launches VS Code attached to the distro |
| **Copy** | Duplicates the instance under a new name |
| **Move** | Relocates the instance's disk to another folder |
| **Run snippet** | Executes one of your saved [snippets](#snippets-quick-actions) inside the distro |
| **Delete** | Unregisters the distro (irreversible — export first if unsure) |
| **Settings** | Per-instance settings: default user, `wsl.conf` values, and more |

The ▶ / ⏹ button at the left of each row starts or stops the instance.

> **Moving instances is safe by design.** A move exports the distro, verifies the export is a plausible size, and only then unregisters and re-imports it. If anything fails in between, the app leaves recovery markers and tells you exactly where your exported data is — it will never delete the original without a verified export.

---

## Creating an instance

**Add an Instance** opens the creation dialog.

![Create a new instance](images/10-add-instance.png)

Pick a **Source Type**:

- **Download from Repo** — pick a distro from the built-in list (Debian, Ubuntu, Alpine, Kali, and more)
- **Turnkey Linux (LXC)** — see [Turnkey images](#turnkey-images)
- **Local RootFS File** — import a `.tar.gz` rootfs you already have
- **Docker Image** — see [Docker images](#docker-images)
- **Import VHDX** — attach an existing virtual disk

Optionally set a custom install path and have the app create a default (non-root) user — the latter works on Debian/Ubuntu-based images.

---

## Snippets (Quick Actions)

_Since v1.4.0 (previously called "Quick Actions")_

Snippets are small command scripts you can run inside any instance — handy for setting up a predefined environment or doing repetitive maintenance across several distros at once.

![Snippets](images/08-snippets.png)

Each line is interpreted as a single command, so you can define routines that work across all your instances. Create one with **Add a snippet**, or pull in ready-made ones with **Add Community snippets**.

A snippet named "Test" might look like:

```bash
apt-get update
apt-get install python

echo "test" > /tmp/testfile
```

Run it from any distro's action row → **Run snippet** → *Test*.

> Each command currently has a 15-second timeout. Anything that runs longer without producing output may not show up in the console, though it will still be executed by the instance.

Here's a short video of the workflow:

https://user-images.githubusercontent.com/7342321/204082323-7b8061b4-8e56-4c32-8ebf-65c6bdec3d0a.mp4

_Want to share a snippet? Open a PR at [bostrot/wsl-scripts](https://github.com/bostrot/wsl-scripts)._

---

## Templates

Templates let you snapshot a configured instance and stamp out new ones from it — much faster than repeating a fresh install plus setup every time.

![Templates](images/09-templates.png)

Create a template from an existing distro, then use it as the source when creating new instances.

---

## Mount Disk

Attach a physical disk, a VHD image, or unmount something you previously attached.

![Mount Disk](images/11-mount-disk.png)

- **Physical Disk** — pick a drive detected on your system
- **VHD Image** — mount a `.vhd`/`.vhdx` file
- **Unmount** — detach a previously mounted disk

Optional fields let you pin a partition number, filesystem type (e.g. `ext4`), and mount options. **Bare** attaches the disk to WSL without mounting a filesystem, which is what you want if you plan to handle mounting yourself inside Linux.

---

## Settings

![Settings](images/04-settings.png)

| Section | Contents |
| --- | --- |
| **General Settings** | Default distro/data locations, editor, terminal, VS Code command, [Remote WSL over SSH](Remote-WSL), and app language |
| **Docker Settings** | Docker registry mirror and repository used for [Docker images](#docker-images) |
| **Bring Your Own AI Key** *(BETA, Pro)* | Your own OpenAI-compatible API key — **required** for AI Chat and the other AI assistant features; the app hosts no AI service. See [Pro Version](Pro-Version#ai-chat-byok) |
| **MCP Server (WSL API)** *(BETA, Pro)* | Expose WSL to AI agents — see [MCP Server](MCP-Server) |
| **Sync Settings** | Sync a distro between machines over your network |
| **Global Configuration** | Writes to `.wslconfig`: memory, processors, swap, networking mode, firewall, DNS, nested virtualization, and more |
| **Experimental Settings** | WSL's own experimental flags: auto memory reclaim, sparse VHD, DNS tunneling, ignored ports, etc. |

Changing the **language** requires an app restart to take effect. **Stop WSL** shuts down the whole WSL subsystem; **Edit .wslconfig directly** opens the raw config in your editor.

---

## Turnkey images

[Turnkey Linux](https://www.turnkeylinux.org/) images can be used to create instances quickly.

**turnkey-init** — Turnkey instances can be initialised by running `turnkey-init` in the console. This lets you choose new passwords for the bundled services.

**fake_systemd** — as systemd isn't officially supported in WSL, [fake_systemd](https://github.com/bostrot/fake-systemd) (a fork from @kvaps adapted for WSL) makes Turnkey services actually start when you open the instance.

---

## Docker images

_Since v1.7.0_

You can use a rootfs from Docker Hub as your distro. Choose **Docker Image** as the source type, or type the reference directly:

```
dockerhub:image_to_use:tag_to_use
```

for example:

```
dockerhub:ubuntu:latest
```

Browse available images on [Docker Hub](https://hub.docker.com/). You can point the app at a different registry or a pull-through mirror under **Settings → Docker Settings**.
