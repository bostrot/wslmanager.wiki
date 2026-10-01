# Features

A tour of the app, page by page. Features marked **BETA** in the UI are new and still settling — they work, but expect rough edges and please [report anything odd](https://github.com/bostrot/wsl2-distro-manager/issues).

This page describes the **Windows** build. On a Mac the same screens manage virtual machines instead of WSL distros — the differences are collected on the **[macOS](v2-macOS)** page.

- [Installation](#installation)
- [Managing instances](#managing-instances)
- [Creating an instance](#creating-an-instance)
- [Service recipes](#service-recipes)
- [Snippets](#snippets)
- [Community snippets and sharing](#community-snippets-and-sharing)
- [Distro packages (.wsl)](#distro-packages-wsl)
- [Templates (deprecated on Windows)](#templates-deprecated-on-windows)
- [Mount Disk](#mount-disk)
- [Settings](#settings)
- [Turnkey images](#turnkey-images)
- [Docker images](#docker-images)

See also: **[AI Assistant](v2-AI-Assistant)** · **[AI Workspace](v2-AI-Workspace)** · **[MCP Server](v2-MCP-Server)** · **[Remote WSL](v2-Remote-WSL)** · **[Containers](v2-Containers)** · **[Free vs Pro](v2-Pro-Version)**

---

## Installation

**Windows** (Windows 10 1903+ or Windows 11, with WSL 2):

| Method | How |
| --- | --- |
| Microsoft Store *(recommended, unlocks Pro)* | [WSL Manager on the Store](https://apps.microsoft.com/store/detail/wsl-manager/9NWS9K95NMJB) |
| winget | `winget install Bostrot.WSLManager` |
| Scoop | `scoop install extras/wsl2-distro-manager` |
| Chocolatey *(community package by @mikeee)* | `choco install wsl2-distro-manager` |
| Portable / installer | zip, MSIX and `.exe` on the [Releases](https://github.com/bostrot/wsl2-distro-manager/releases) page |
| Nightly | artifact of the *releaser* workflow, or [this link](https://nightly.link/bostrot/wsl2-distro-manager/workflows/releaser/main/wsl2-distro-manager-nightly-archive.zip) |

**macOS** *(beta)*: a `.dmg` / `.zip` is attached to each GitHub release and produced as a nightly artifact of the *macOS* workflow. See **[macOS → Install](v2-macOS#install)** for requirements and the first-launch Gatekeeper step.

---

## Managing instances

The Home page lists every WSL distro on your machine with its size on disk, and a **Recommendations** strip above the list that points out things worth doing (an instance over 10 GB that could be compacted, a service that needs systemd, …). Recommendations can be dismissed.

![Instance actions](v2/images/02-distro-actions.png)

Each row starts with a ▶ / ⏹ button to start or stop the instance, followed by a **terminal** button and the action row:

| Action | What it does |
| --- | --- |
| **Open terminal** | Starts a shell in the distro (uses your configured terminal, default Windows Terminal) |
| **Open with VS Code** | Launches VS Code attached to the distro |
| **Save as template** | Exports the instance as a reusable template (see [Templates](#templates-deprecated-on-windows)) |
| **Open with File Explorer** | Opens the distro's filesystem in Explorer |
| **Copy** | Duplicates the instance (disk included) under a new name — the source is stopped first |
| **Rename** | Changes the label shown in the app (the WSL name stays the same) |
| **Disk usage** | Shows used vs. allocated space, lets you **resize** (grow) the virtual disk and toggle **sparse** mode |
| **Cleanup** | Compacts the virtual disk to reclaim space WSL never gives back on its own. Checks for enough free space first |
| **Run a snippet** | Executes one of your saved [snippets](#snippets) inside the distro |
| **Settings** | Per-instance settings (below) |
| **Delete** | Unregisters the distro — irreversible, export or package it first if unsure |

**Per-instance settings** write the distro's `/etc/wsl.conf` for you: default user, systemd, start command and start directory, automount root and options, `/etc/fstab` mounting, interop and `PATH` appending, hostname and `hosts`/`resolv.conf` generation, GPU, Windows time zone, and a download override for the rootfs URL. The same dialog holds **Move** — on a current WSL it runs `wsl --manage --move`, a single supported operation where the distro is never unregistered; on older WSL versions it falls back to export → unregister → import — and **Sync**, which serves the instance to another PC running the app (see [Settings → Sync](#settings)).

Long operations (copy, move, cleanup, package, …) show progress in the status bar and can be stopped.

---

## Creating an instance

**Add an instance** opens the creation page.

![Create a new instance](v2/images/10-add-instance.png)

Pick a **Source Type**:

- **Download from Repo** — pick a distro from the built-in catalogue (Debian, Ubuntu, Alpine, Kali, openSUSE, Fedora, Arch and more — every entry is install-tested). The catalogue is a JSON file you can replace with your own repository under Settings.
- **Turnkey Linux (LXC)** — see [Turnkey images](#turnkey-images)
- **Local RootFS File** — import a `.tar`/`.tar.gz`/`.tar.xz` rootfs you already have
- **Docker Image** — see [Docker images](#docker-images)
- **Import VHDX** — attach an existing virtual disk in place, nothing is copied

Optionally set a custom install path, have the app create a default (non-root) user — works on Debian/Ubuntu-based images — and pick a **service recipe** to install on first run.

---

## Service recipes

One-click, Docker-based installs of common development services into any instance. Choose one on the create page (installs the first time the instance runs) or ask the [AI assistant](v2-AI-Assistant) for it. The app installs Docker inside the instance if it is missing, starts the container and reports where the service is reachable plus its dev credentials.

| Recipe | Image | Reachable at | Dev credentials |
| --- | --- | --- | --- |
| MinIO (S3) | `minio/minio` | console on `:9001` | shown after install |
| PostgreSQL | `postgres:16` | `:5432` | user `postgres`, password `postgres`, db `postgres` |
| MySQL | `mysql:8` | `:3306` | user `root`, password `root`, db `app` |
| ClickHouse | `clickhouse/clickhouse-server` | HTTP `:8123` (+ native port) | default user, no password |
| Redis | `redis:7` | `:6379` | — |
| RabbitMQ | `rabbitmq:3-management` | management UI `:15672` (+ AMQP port) | shown after install |
| Kafka (Redpanda) | `redpandadata/redpanda` | `:9092` | — |

These are meant for local development — the credentials are deliberately trivial. The same catalogue is exposed to AI agents as the `wsl_list_recipes` / `wsl_install_service` MCP tools, and it is backend-agnostic, so it works in a Linux VM on macOS as well.

---

## Snippets

_Formerly "Quick Actions"_

Snippets are small bash scripts you can run inside any instance — handy for setting up a predefined environment or doing repetitive maintenance across several distros at once. They run **as root** inside the instance you pick.

![Snippets](v2/images/08-snippets.png)

Create one with **Add a snippet**. The **snippet editor** has the same fields the community repository expects (name, description, version, author, licence, project URL, the distros it works on, and the script), so a snippet can later be shared without rewriting anything. A snippet named "Test" might look like:

```bash
apt-get update
apt-get install python

echo "test" > /tmp/testfile
```

Run it from any distro's action row → **Run a snippet** → *Test*. The [AI assistant](v2-AI-Assistant) and [MCP clients](v2-MCP-Server) can list, read, create and delete snippets too.

Here's a short video of the workflow:

https://user-images.githubusercontent.com/7342321/204082323-7b8061b4-8e56-4c32-8ebf-65c6bdec3d0a.mp4

## Community snippets and sharing

**Add community snippets** opens the **Community snippets** screen: ready-made scripts from [bostrot/wsl-scripts](https://github.com/bostrot/wsl-scripts), with filters. Pick the ones you want and they are added to your snippets.

**Share with community** on one of your own snippets opens a pull request on that repository adding it as `info.yml` + `script.noshell`. You sign in to GitHub once through GitHub's **device flow** (a code you confirm in the browser); the app never sees your password and ships no secret.

> If sharing answers *"Device Flow must be explicitly enabled for this App"*, the GitHub OAuth app hasn't been switched on yet on GitHub's side — it is a configuration step on the project, not something you can fix locally. Please report it.

---

## Distro packages (.wsl)

**Distro packages** turn a configured instance into a portable **`.wsl` file** — Microsoft's official custom-distribution format: a root filesystem archive plus an `/etc/wsl-distribution.conf` that tells WSL how to set the distro up. A package installs on **any** machine with a current WSL (`wsl --install --from-file`, or just double-click it), not only through this app.

- **Package as .wsl** — exports the selected distro (it is stopped first; the file is about as large as the distro). Set the default name, default user ID, first-run (OOBE) command and an optional shortcut icon. gzip is the recommended format.
- **Readiness** — before packaging, the distro is checked against Microsoft's recommendations: is there a `wsl.conf` stating whether systemd starts, is the first-run command present and executable, is a stray `/etc/resolv.conf` about to bake in wrong DNS settings, and so on.
- **Install package** — installs a `.wsl` file, honouring the settings the package carries.

Building and installing packages needs the **Microsoft Store build of WSL** (update it from Settings → Global configuration if the page says so).

## Templates (deprecated on Windows)

![Templates](v2/images/09-templates.png)

A template is a saved instance image you can stamp new instances from (**Save as template** in a distro row, then **Create from template**). On Windows templates are **deprecated**: [Distro packages](#distro-packages-wsl) do the same job in the official format and install anywhere. Existing templates keep working, but expect them to be removed or merged into packages in a later release.

On **macOS** templates stay first-class: a template there is a saved VM disk image (see [macOS](v2-macOS#templates-export-and-import)).

---

## Mount Disk

Attach a physical disk, a VHD image, or unmount something you previously attached.

![Mount Disk](v2/images/11-mount-disk.png)

- **Physical Disk** — pick a drive detected on your system
- **VHD Image** — mount a `.vhd`/`.vhdx` file
- **Unmount** — detach a previously mounted disk

Optional fields let you pin a partition number, filesystem type (e.g. `ext4`), and mount options. **Bare** attaches the disk to WSL without mounting a filesystem, which is what you want if you plan to handle mounting yourself inside Linux. Mounting needs administrator rights — Windows prompts for them.

---

## Settings

![Settings](v2/images/04-settings.png)

| Section | Contents |
| --- | --- |
| **General settings** | Default distro/data locations, default editor, terminal and VS Code command, custom rootfs repository, [Remote WSL over SSH](v2-Remote-WSL), and app language |
| **Docker settings** | Docker registry mirror and repository used for [Docker images](#docker-images) |
| **Bring Your Own AI Key** *(BETA, Pro)* | The AI provider for the [AI assistant](v2-AI-Assistant): your own OpenAI-compatible key, or *Sign in with Claude* |
| **MCP Server (WSL API)** *(BETA, Pro)* | Expose WSL to AI agents, connect Claude Desktop, optional Cloudflare tunnel — see [MCP Server](v2-MCP-Server) |
| **Sync settings** | Copy a whole instance between two PCs running the app on the same network (one serves it, the other downloads it; password protected) |
| **Global configuration** | Writes `.wslconfig`: memory, processors, swap, networking mode, firewall, DNS, nested virtualization, VM idle timeout, debug console and more. Values are validated before they are written |
| **Experimental settings** | WSL's own experimental flags: auto memory reclaim, sparse VHD, DNS tunneling, ignored ports, etc. |

Changing the **language** requires an app restart. **Stop WSL** shuts down the whole WSL subsystem; **Edit .wslconfig directly** opens the raw config in your editor. Changes to `.wslconfig` apply after the next `wsl --shutdown`.

---

## Turnkey images

[Turnkey Linux](https://www.turnkeylinux.org/) images can be used to create instances quickly.

**turnkey-init** — Turnkey instances can be initialised by running `turnkey-init` in the console. This lets you choose new passwords for the bundled services.

**fake_systemd** — as systemd isn't officially supported in WSL, [fake_systemd](https://github.com/bostrot/fake-systemd) (a fork from @kvaps adapted for WSL) makes Turnkey services actually start when you open the instance.

---

## Docker images

_Since v1.7.0_

You can use a rootfs from Docker Hub as your distro — Docker itself is **not** required. Choose **Docker Image** as the source type, or type the reference directly:

```
dockerhub:image_to_use:tag_to_use
```

for example:

```
dockerhub:ubuntu:latest
```

Browse available images on [Docker Hub](https://hub.docker.com/). You can point the app at a different registry or a pull-through mirror under **Settings → Docker settings**.
