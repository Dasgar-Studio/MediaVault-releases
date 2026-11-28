# Security & Privacy Policy

## Local-First & Zero-Telemetry Promise
**MediaVault** is built so your library stays exclusively on your device:
- **No Cloud & No Accounts:** All catalogs, covers, themes, and notes are stored locally on your computer in standard files and folders.
- **Zero Telemetry:** MediaVault collects no analytics, usage tracking, crash reports, or personal identifiers.
- **External Link Protection:** Opening web links stored inside your entries shows a confirmation prompt with the full destination URL unless you explicitly choose to trust links in that library.
- **Minimal, User-Controlled Network Access:** Network connections only happen when you explicitly open the Official Plugin Catalog or check for updates:
  - In **MediaVault Edge** (GitHub Releases), a single check runs after startup without sending any personal or library data, and asks for your confirmation before downloading or installing an update.
  - In **MediaVault Atlas** (Microsoft Store), all updates are managed directly by Windows Update.

## Encrypted Private Vault
- Entries in your Private Vault are encrypted locally inside `.secure_vault/manifest.enc` using **AES-256-GCM** authenticated encryption derived from your security PIN via PBKDF2-SHA256 (`100,000` iterations).
- When you lock the Private Vault (`Ctrl + L`), close the app, or remain inactive for 10 minutes, decrypted data is cleared from the interface and the 32-byte master key buffer is zero-filled (`0x00`) in memory.
- Your one-time **Recovery Key** (`VAULT-XXXX-XXXX-XXXX-XXXX`) is the only way to reset a forgotten PIN offline—store it safely outside your library folder. See [Troubleshooting & Error Handling](TROUBLESHOOTING.md#2-encrypted-vault-secure_vault-errors) for step-by-step recovery instructions.

## Plugins & Extensions
- Plugins run locally inside your library's `.plugins/` folder and cannot modify the installed application files.
- Only install plugins from trusted sources and review their description and requested permissions before enabling them.

## Reporting a Security Issue
If you discover a security or privacy vulnerability, please **do not post it publicly on GitHub**.

Send the details and steps to reproduce to:
- **Security Contact:** [dasgarstudio@gmail.com](mailto:dasgarstudio@gmail.com)

We will respond within 48–72 hours and coordinate a fix before public disclosure.