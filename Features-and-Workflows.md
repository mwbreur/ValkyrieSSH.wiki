# Features & Workflows

A quick tour of ValkyrieSSH's core workflows and power-user features.

---

## Dashboard & Telemetry
- **Live host cards:** CPU, RAM, Disk, **NVIDIA GPU & VRAM** (`nvidia-smi`), uptime, distro, top processes, and container count.
- **Custom alert thresholds & Ignore toggles:** Click the **Settings (gear)** icon on any host card to override warn/critical thresholds or ignore a metric (ideal for AI/ML servers intentionally holding 90%+ VRAM).
- **Metric history (`1h` / `24h` / `7d`) & desktop alerts:** Local-only historical charts with min/avg/max summaries, hysteresis, cooldown, recovery notifications, and per-host mute.
- **Fleet filtering & layout:** Clickable tag filter chips, **Online only** toggle, per-card **Hide/Unhide**, sorting, and drag-and-drop card ordering.
- **Multi-address failover:** Manual entries in `hosts.toml` can list multiple `addresses` — ValkyrieSSH falls through on TCP connect failures while surfacing auth/host-key errors immediately.

---

## Fleet Health Scans (terminal app & desktop GUI)
Read-only multi-host health snapshots — press `5`/`F5` to open the fleet screen, then `r`:
- **Scope = dashboard tag filter:** scan every host in scope, or apply tag chips to probe a group. `x` cancels an in-flight scan; hosts that had not reported are marked `Cancelled`, never silently dropped.
- **Health matrix & drill-down:** per-host status using the same warn/critical thresholds as your dashboard cards; `Enter` opens the drill-down pane, `Esc` returns to the dashboard.
- **Safe by construction:** manual-run only, bounded fan-out and short probe timeouts, and no command execution anywhere on this path. The desktop app ships the same matrix with dedicated layouts (#221), and approved multi-host snippet operations run on the same scan scope with preview → confirm gating (#222) — both shipped in v2.9.0.

---

## Split-Pane Terminals & `tmux`
- **Layouts:** Switch between **1×1**, **1×2**, **2×1**, and **2×2** without dropping active sessions, with draggable dividers.
- **Broadcast input:** Opt-in toggle (off by default) to type into multiple panes simultaneously, clearly indicated by a status banner.
- **Reconnect & `tmux`:** Disconnected or restored tabs stay readable and offer one-click **Reconnect** or **Reconnect + tmux**. Tabs restore in a disconnected state across app restarts (never silently auto-connecting).
- **Typography & clipboard:** Customize terminal font family & size in **Settings → Terminal font** (with Nerd Font fallbacks), configure PuTTY-style or Windows Terminal-style copy/paste, and use **OSC 52** so remote `tmux`/`vim`/TUI apps write straight to your local clipboard.
- **Tab protection:** Enable **Confirm before closing tabs** in Settings to prevent accidental `Ctrl+W` / `⌘W` closes.

---

## Dual-Pane SFTP, Transfer Queue & Directory Sync
- **Global transfer queue:** Track progress, cancel transfers, and recover from transient errors with bounded automatic retries.
- **Recursive Directory Sync:** Compare Local ↔ Remote directories with optional **SHA-256 hash comparison**, grouped into `New`, `Changed`, `Unchanged`, and `Target only`. Target-only files are never deleted by default, and overwriting changed files requires explicit confirmation.
- **External file editing:** Configure your preferred editor (e.g. `code --wait`, `zed --wait`, `nvim`), large-file threshold, and auto-upload preferences in **Settings → File Editing**.

---

## Docker/Podman & systemd Management
No server-side agent required — everything runs over your existing SSH connection:
- **Containers:** Auto-detects Docker or Podman, filters by `All` / `Running` / `Stopped` / `Unhealthy`, supports confirmed Start/Stop/Restart, and streams bounded searchable logs.
- **systemd:** Lists units with search and a **Failed only** filter, supports confirmed Start/Stop/Restart, and opens a severity-filtered `journalctl` viewer.

---

## Snippets & Fleet Execution
- Create reusable command templates with `{{parameter}}` placeholders.
- Search hosts or use **Select all / Deselect all** in the Snippet Runner.
- Output streams **live** per host with a **Stop** button for long-running commands.

---

## Port Forwarding (`ssh -L` and `ssh -D`)
- **LocalForward:** Forward local ports to remote services.
- **DynamicForward (`SOCKS5`):** Spin up a local `127.0.0.1` SOCKS5 proxy per configured port over `russh` `direct-tcpip` channels.

---

## Encrypted Cloud Config Sync (Optional)
Disabled by default. Configure in **Settings → Cloud Sync**:
- Supports **Local folder** (e.g. Dropbox/Syncthing folder) or **WebDAV** (HTTPS required for remote endpoints).
- Encrypts non-secret config (`hosts`, `snippets`, `app_config`) client-side with AES-256-GCM before upload — **vault secrets and master passwords never sync**.
- Incoming changes show a preview and require confirmation before applying, and partial pushes or missed restore points surface clear warnings.

---

## Optional Local AI Assistant
Disabled by default. Configure in **Settings → AI Assistant** (provider settings stay reopenable at any time after enabling):
- Point it at any **OpenAI-compatible endpoint** (loopback-only by default; remote endpoints require **HTTPS** and reject credentials embedded in the URL).
- Optionally store an **endpoint API key** securely inside your encrypted **Vault** (never in plaintext `config.toml`).
- Every suggested config change requires explicit **per-change approval** before anything is applied.

---

## Language & Themes
- Switch between **Light** and **Dark** themes from the sidebar or Settings.
- Switch interface language (**English** / **中文**) in **Settings**.
