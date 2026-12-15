# Troubleshooting

Quick answers to the most common platform and SSH quirks.

---

## Windows

### `.ssh/config` hosts aren't showing up
- Make sure your config file is at `%USERPROFILE%\.ssh\config` (no `.txt` extension!).
- Check that each entry has a `Host <alias>` and `HostName <ip-or-domain>`.
- If you edited `.ssh/config` while ValkyrieSSH was open, restart or refresh the Dashboard.

### Windows OpenSSH Agent keys aren't detected
- Verify the **OpenSSH Authentication Agent** service is running (`Get-Service ssh-agent` in PowerShell).
- Confirm your key is loaded with `ssh-add -l`.
- PuTTY's **Pageant** is also supported automatically if running.

### Config file locations on Windows
- Standard install: `%APPDATA%\valkyriessh\`
- Portable install (`Portable.dat` next to `ValkyrieSSH.exe`): same folder as the executable.

---

## macOS

### "No route to host" for local LAN servers
macOS blocks local network access until explicitly granted:
1. Open **System Settings → Privacy & Security → Local Network**.
2. Toggle **ValkyrieSSH** on (if it is already on, toggle it off and back on).
3. Relaunch ValkyrieSSH. For the TUI (`valkyriessh`), grant the permission to your terminal app.

---

## Linux

### Wayland / KDE Plasma titlebar or window button quirks
- ValkyrieSSH builds against `tao 0.36+`, which fixes the upstream KDE/Wayland server-side decoration issue.
- At startup, ValkyrieSSH logs the detected display backend to stderr.
- If you hit compositor or WebKitGTK rendering issues, see [doc/linux-wayland.md](https://github.com/mwbreur/ValkyrieSSH/blob/main/doc/linux-wayland.md) — you can force XWayland (`GDK_BACKEND=x11 valkyriessh`) or software rendering (`WEBKIT_DISABLE_DMABUF_RENDERER=1`).

---

## Remote Servers

### Synology NAS: "Permission denied, please try again" right after password
Synology DSM only allows interactive SSH shells for users in the **administrators** group, and only when **Control Panel → Terminal & SNMP → Enable SSH service** is checked. Non-admin users can still use SFTP.

### Terminal selection across wrapped lines after resize
This is a known upstream xterm.js behavior when scrollback rows wrap across a window resize (or with ligature fonts under WebGL). Reprinting the output after resizing or switching to a non-ligature monospace font in **Settings → Terminal font** resolves it. See [doc/wrapped-line-selection.md](https://github.com/mwbreur/ValkyrieSSH/blob/main/doc/wrapped-line-selection.md) for details.
