# Security & Credential Vault

ValkyrieSSH is designed to be **fail-closed**, **local-first**, and **zero-telemetry**.

---

## Explicit SSH Host-Key Verification
- Unknown host keys are **never** silently accepted.
- Before authentication begins, ValkyrieSSH pauses and shows the hostname, key algorithm, and **SHA-256 fingerprint** so you can choose **Trust & Save**, **Trust Once** (session-only), or **Cancel**.
- A changed host key for an already-known server is treated as a strict hard failure.

---

## Encrypted Credential Vault
- Host login passwords are **never** stored in plaintext in `hosts.toml` (saving a host automatically scrubs any legacy plaintext password).
- Secrets are encrypted locally in `vault.bin` using **AES-256-GCM** with a fresh nonce per write, keyed by your master password via **Argon2id** (OWASP-recommended parameters).
- A wrong master password is cryptographically indistinguishable from tampered data.
- **SSH key passphrases** are never written to disk — they are held in memory only for the lifetime of the app session (or delegated to your OS `ssh-agent` / Pageant / Windows OpenSSH Agent).

---

## SSH Certificates & 2FA
- **OpenSSH User Certificates (`CertificateFile`):** Configure `CertificateFile` in `~/.ssh/config` or the Host Editor (or place `<identity>-cert.pub` beside your key for automatic discovery).
- **Interactive 2FA / TOTP:** Servers using `keyboard-interactive` challenges (e.g. PAM + Google Authenticator / Duo) prompt directly in-app in both GUI and TUI.

---

## Production & Read-Only Safeguards
- Mark hosts as **Production** (`PROD`) or **Read-only** (`RO`) in the Host Editor.
- **Read-only** hosts block automated snippet execution.
- Any multi-host snippet run targeting **Production** hosts requires an explicit confirmation listing the exact production targets — enforced in both the UI and the Rust backend.

---

## Local File & Webview Hardening
- Config files (`config.toml`, `hosts.toml`, `snippets.toml`) are written atomically with owner-only permissions (`0700` directory / `0600` file, `O_NOFOLLOW`) and serialized read-modify-write locking.
- SFTP downloads guard against symlink and parent-directory TOCTOU races (`openat`/`mkdirat` + `O_NOFOLLOW` on Unix; symlink & post-open metadata verification on Windows).
- The Tauri desktop app ships with a restrictive Content Security Policy (CSP) and zero remote analytics.

---

## Optional AI Assistant Privacy Guard
- **Disabled by default** — no models are bundled, downloaded, or polled in the background.
- Point it at any OpenAI-compatible endpoint you control (loopback-only by default; remote endpoints require **HTTPS** and reject secrets embedded in URLs).
- Optional **endpoint API keys** are stored inside the encrypted **Credential Vault** (backed by platform-neutral secret storage, including **Android Keystore** on mobile), never in plaintext `config.toml`.
- Before any request leaves your machine, a built-in **privacy guard** redacts private keys, passwords, tokens, and sensitive fields from your input, treats user-supplied logs as untrusted data, and requires explicit **per-change approval** for any suggested edit.
