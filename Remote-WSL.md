# Remote WSL over SSH

Manage WSL on a **different Windows machine** from this app — useful for a home server, a workstation you keep headless, or a lab box.

> **Important:** this connects over SSH to a remote **Windows** host and runs `wsl.exe` there. It is *not* for SSH-ing into a Linux machine.

## Requirements

On the remote Windows machine:

1. **OpenSSH Server** installed and running
   ```powershell
   Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
   Start-Service sshd
   Set-Service -Name sshd -StartupType Automatic
   ```
2. **WSL2 installed**, with the distros you want to manage
3. **Key-based SSH authentication** set up for your user — the app does not prompt for passwords, so your key must let you connect non-interactively

Verify from your local machine before enabling it in the app:

```powershell
ssh user@192.168.1.20 wsl --list --verbose
```

If that prints the remote distro list without asking for a password, you're ready.

## Enabling it

**Settings → General Settings → Remote WSL over SSH**

- Turn on **Use remote WSL over SSH**
- Set **Remote SSH target** to `user@host` (e.g. `user@192.168.1.20`)
- Save

The app now routes distro operations to the remote machine instead of your local WSL.

## What works remotely

Listing, starting, stopping, creating, copying, moving, deleting and exporting distros, opening a terminal, and mounting all operate against the remote host.

**Moving a distro remotely** goes through the same safety checks as locally: export first, verify the exported file is a plausible size, only then unregister and re-import — with recovery markers written along the way so an interrupted move can be recovered.

## Notes and limitations

- **Paths are remote paths.** Install locations you enter refer to the remote machine's filesystem.
- **Performance depends on your link.** Large exports/imports move real data over SSH.
- If the target is malformed or the toggle is off, the app quietly falls back to local WSL rather than failing.
- A slow or unreachable host will surface as a timeout with a clear message naming the target.

## Troubleshooting

**"Remote WSL host unreachable: timed out"**
The SSH connection didn't establish in time. Check the host is up, `sshd` is running, and that `ssh user@host` works from a terminal without prompting.

**Commands fail with an authentication error**
Key-based auth isn't set up for the user you specified. The app can't answer a password prompt.

**Nothing happens / it still shows local distros**
Double-check the toggle is on and the target is in `user@host` form — an invalid target silently disables remote mode.
