# Getting Started with ValkyrieSSH

This guide walks you through installing ValkyrieSSH, importing or adding your first server, setting up passwordless SSH keys, and opening your first terminal and SFTP session.

---

## 1. Installation

### Windows
- **Installer (recommended):** Download `ValkyrieSSH-x86_64-setup.exe` from [**Releases**](https://github.com/mwbreur/ValkyrieSSH/releases/latest) and run it.
- **WinGet:** `winget install mwbreur.ValkyrieSSH` *(once the WinGet PR is merged)*.
- **Portable (USB) install:** Place an empty file named `Portable.dat` (or `VSK-PORTRABLE.txt`) next to `ValkyrieSSH.exe`. All config, hosts, snippets, vault, and logs will live beside the binary.

### macOS & Linux
One-line installer (auto-detects OS & architecture):
```bash
curl -fsSL https://raw.githubusercontent.com/mwbreur/ValkyrieSSH/main/install.sh | sh
```
- Want the terminal UI (TUI) instead, or both? Append `-s -- --tui` or `-s -- --both`.
- Prefer manual downloads? Grab `.dmg` (Apple Silicon / Intel), `.AppImage`, `.deb`, or `.rpm` from [**Releases**](https://github.com/mwbreur/ValkyrieSSH/releases/latest).
- **Nix:** `nix build github:mwbreur/ValkyrieSSH/packaging` (GUI) or `nix build github:mwbreur/ValkyrieSSH` (TUI). The built-in updater also detects Nix GUI installs automatically.

### Android (Preview APK)
- Download the sideloadable APK (`Valkyriessh(<version>).apk`) from [**Releases**](https://github.com/mwbreur/ValkyrieSSH/releases/latest) (`v2.7.3+` — note: `v2.7.2` had a startup crash on Android fixed in `#163`).
- Secrets integrate with the **Android Keystore** via the JNI `KeystoreBridge`.

---

## 2. First Launch & Automatic `~/.ssh/config` Import

When ValkyrieSSH starts, it **automatically reads** your existing OpenSSH config (read-only — it never modifies your file):
- **macOS / Linux:** `~/.ssh/config`
- **Windows:** `%USERPROFILE%\.ssh\config`

Supported directives include `Host` (including wildcards like `Host *.prod.internal`), `HostName`, `User`, `Port`, `IdentityFile`, `CertificateFile`, `ProxyJump`, `LocalForward`, and `DynamicForward`.

### Coming from PuTTY?
1. Export your PuTTY sessions (`Session → Saved Sessions → Export` as a `.reg` file).
2. Click **Import PuTTY** on the Dashboard, pick the `.reg` file, preview your sessions, and import them.
3. Encrypted `.ppk` (v2/v3) keys are supported natively — ValkyrieSSH prompts once for the passphrase in memory.

---

## 3. Adding a Server Manually

1. Click **Add host** on the Dashboard (or press `a` in the TUI).
2. Fill in **Name**, **Hostname / IP**, **User**, and **Port** (default `22`).
3. Optional fields you can configure right away:
   - **Identity File / Certificate File:** Path to your private key (or leave blank to use `ssh-agent` / Pageant / Windows OpenSSH Agent).
   - **Environment & Safety:** Tag as `Production`, `Staging`, or `Development`, and optionally mark as **Read-only** to block automated snippet runs.
   - **Tags:** Comma-separated tags (e.g. `gpu, homelab`) for one-click Dashboard filter chips.
   - **Default tmux session:** Automatically attach/create a named `tmux` session on connect so work survives disconnects.
   - **Local / Dynamic Tunnels:** Add `LocalForward` or `DynamicForward` (`SOCKS5`) rules.

---

## 4. Setting Up Passwordless SSH Keys

### Option A — One-click SSH Key Setup (in-app)
For any manually added host without a key, hover its card and click the **Key** icon (**Set up SSH key**):
1. Generates an Ed25519 key pair locally (your private key never leaves your machine).
2. Appends the public key to `~/.ssh/authorized_keys` on the server.
3. Verifies key login with a fresh connection before disabling password auth (backing up `sshd_config` first and rolling back automatically on any error).

### Option B — Manual setup on Windows (PowerShell)
```powershell
# 1. Generate an Ed25519 key
ssh-keygen -t ed25519 -f "$env:USERPROFILE\.ssh\id_ed25519"

# 2. Copy the public key to your server
Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub" | ssh user@192.168.1.50 "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```
Then add the host to `%USERPROFILE%\.ssh\config` and refresh ValkyrieSSH.

---

## 5. Your First Session

- **Terminal:** Click **sh** on any host card (or press `⌘K` / `Ctrl+K` to jump to any host or open tab).
- **SFTP File Browser:** Click **files** on any host card for dual-pane Local ↔ Remote file management, drag-and-drop uploads/downloads, and directory sync.
- **Server Management:** Hover a host card for quick access to **Docker/Podman containers**, **systemd services & journals**, **Metric history**, and **Alert thresholds**.

---

## 6. Updating

- **Desktop GUI:** Open **Settings → Updates → Check now** (or click the update banner when a new release is available). On Windows, running the new installer over an existing install preserves all hosts, settings, thresholds, and saved tabs.
- **TUI / Script installs:** Re-run `curl -fsSL https://raw.githubusercontent.com/mwbreur/ValkyrieSSH/main/install.sh | sh`.

---

**Next:** Explore [Features & Workflows](Features-and-Workflows) or review [Security & Vault](Security-and-Vault).
