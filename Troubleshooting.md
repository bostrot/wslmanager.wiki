# Troubleshooting

Common problems and how to deal with them. If none of this helps, please [open an issue](https://github.com/bostrot/wsl2-distro-manager/issues/new?assignees=bostrot&labels=bug%2Cneeds+triage&template=bug_report.yml&title=%5BBUG%5D+%3Ctitle%3E) — including your app version (shown in the title bar) and what you were doing.

## General

**The app shows no distros**
Check WSL itself works first: run `wsl --list --verbose` in PowerShell. If that's empty or errors, the problem is with your WSL installation, not the app. `wsl --install` sets it up on a clean machine.

**A distro won't stop**
Something still has a session open — close terminals and editors (VS Code in particular) attached to it. **Settings → Stop WSL** shuts down the entire subsystem, which always works but stops everything.

**Paths look wrong / instances point at folders that don't exist**
This can happen after moving things around manually. The app stores a path per instance; deleting and re-adding the instance re-syncs it.

## Disk space

Several of the heavier operations — copying, moving, exporting, and especially [AI Workspace](AI-Workspace) installs — need substantial free space, and failures under low disk conditions can be confusing (containers exiting immediately, installs stopping midway, WSL becoming unresponsive).

If something large fails for no obvious reason, check free space on `C:` first. WSL virtual disks also don't shrink automatically when you delete files inside them; you can compact one with:

```powershell
wsl --shutdown
Optimize-VHD -Path "C:\path\to\ext4.vhdx" -Mode Full   # needs an elevated shell + Hyper-V module
```

## WSL misbehaving

**Commands hang or fail with odd errors**
Orphaned `wsl.exe` / `wslhost.exe` processes can wedge WSL. A clean restart usually fixes it:

```powershell
wsl --shutdown
```

Then reopen the app. This is safe — it just stops running distros.

**Nested virtualization warnings**
Harmless on most setups; it only matters if you're running WSL inside a VM.

## Moving instances

Moves are deliberately cautious: the app exports, checks the export looks plausible, and only then unregisters and re-imports. If a move is interrupted, it leaves recovery markers and reports where your exported data is. **Don't delete that export file** until you've confirmed the instance is back.

If a move fails complaining the export is too small, the export genuinely didn't produce a usable file — usually low disk space or a permissions problem on the target path.

## AI Workspace

See the [AI Workspace troubleshooting section](AI-Workspace#troubleshooting) for "not installed" detection issues, installs that appear to succeed but don't, and dashboards returning an empty response.

## MCP Server

**My MCP client can't connect**
Confirm the server toggle is on, and that your client sends `Authorization: Bearer <token>` with the exact token shown in Settings. Regenerating the token invalidates old clients.

**Port already in use**
Something else is on `59133`. Stop that process; the app leaves the server disabled rather than failing loudly if the port can't be bound.

## Remote WSL

See [Remote WSL troubleshooting](Remote-WSL#troubleshooting).

## Reporting a bug

The in-app bug report button (the small icon in the title bar) pre-fills useful context. Otherwise, please include:

- App version (title bar, e.g. `v1.11.0`)
- Whether you installed from the Microsoft Store or a GitHub release
- Output of `wsl --list --verbose` and `wsl --version`
- What you did, what you expected, what happened
