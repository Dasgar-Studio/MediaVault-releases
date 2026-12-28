# Troubleshooting & Error Handling

Quick solutions for common issues across storage, covers, encryption, plugins, and updates in **MediaVault**.

---

## Quick Diagnosis

| Symptom | Cause | Fast Fix |
| :--- | :--- | :--- |
| Cannot create a new library (`FOLDER_EXISTS`) | A folder with the same name already exists at that location | Pick a different library name or click **Open Library** to open the existing folder |
| External file edits do not appear right away | Short write-stability and sync delay (~1 second) | Wait 1 second after saving externally or switch sections to refresh |
| Restored item appeared in `Misc/General` | Its original section or category folder was deleted while the item was in Trash | Move or edit the item's section and category from its Detail sheet |
| Forgotten Private Vault PIN | PINs cannot be recovered directly due to zero-knowledge encryption | Click **Forgot PIN?** and enter your `VAULT-XXXX-XXXX-XXXX-XXXX` recovery key |
| Plugin `.zip` fails to install | Missing `plugin.json`, missing entry script, or nested too deep | Make sure `plugin.json` and `main.js` are at the zip root or inside a single top folder |
| No update notice on startup | Offline/timeout (`6s`), dev mode, or Microsoft Store edition | Check manually in **Settings → About** or via the **Microsoft Store** app |

---

## 1. Library & Markdown File Issues

### 1.1. Folder Name Collision (`FOLDER_EXISTS`)
- **Why it happens:** When creating a new library, MediaVault checks case-insensitively whether a folder with that name already exists so existing files are never overwritten.
- **How to fix it:** Choose a different name, or click **Open Library** if you want to open the existing folder.

### 1.2. External Edits Not Appearing Immediately
- **Why it happens:** MediaVault waits briefly after an external editor writes a `.md` file so it never reads half-saved changes.
- **How to fix it:** Wait ~1 second after saving externally. If a cloud sync client (OneDrive, Dropbox, Google Drive) temporarily locked the file, switch sections or restart MediaVault to rescan.

### 1.3. Malformed YAML Frontmatter
- **Why it happens:** If a `.md` file was edited manually and has broken YAML syntax, MediaVault skips that broken file so the rest of your library still loads normally.
- **How to fix it:**
  1. Open the affected `.md` file in a text editor.
  2. Check that the opening and closing `---` lines are intact and wrap values containing colons (`:`) in quotes (`"Title: Subtitle"`).

### 1.4. Missing or Unused Cover Images
- **Why it happens:** Cover images live inside `<VaultRoot>/.assets/` (or legacy `IMGs/`).
- **How to fix it:**
  - Make sure the image uses a supported format (`.jpg`, `.jpeg`, `.png`, `.webp`, `.gif`, `.svg`).
  - If a remote URL failed to download due to site restrictions, save the image locally, pick it from the file picker or **Vault Gallery Picker**, or paste it directly from the clipboard with `Ctrl + V`.
  - You can also delete unused or broken covers directly from **Vault Gallery Picker**—MediaVault will warn you if any active, trashed, or unlocked private entry still references that image.

### 1.5. Accidentally Deleted Entries or Categories
- **Deleted Entries:** Open **Trash** from the sidebar to restore deleted `.md` files back to their original folder.
- **Deleted Parent Folder:** If the original section or category folder no longer exists (or was auto-cleaned after becoming empty), restoring from Trash moves the entry to `<VaultRoot>/Misc/General/` so nothing is lost.

---

## 2. Encrypted Private Vault (`.secure_vault/`)

### 2.1. Wrong PIN
- **Why it happens:** The Private Vault uses **AES-256-GCM** encryption derived from your PIN (`100,000` PBKDF2-SHA256 iterations). An incorrect PIN fails verification immediately without exposing any data.
- **How to fix it:** Re-enter your 4-to-6-digit PIN carefully.

### 2.2. Forgotten PIN (Offline Recovery)
- **How to fix it:**
  1. Click **Forgot PIN?** on the PIN screen.
  2. Enter or paste your one-time recovery key (`VAULT-XXXX-XXXX-XXXX-XXXX`) from initial setup.
  3. Choose a new 4-to-6-digit PIN.
- **Important:** Because MediaVault is strictly zero-knowledge, if both your PIN and your `VAULT-XXXX-...` recovery key are lost, `.secure_vault/manifest.enc` **cannot** be decrypted.

### 2.3. Automatic Session Lock
- **Why it happens:** Unlocked sessions lock automatically after **10 minutes** of inactivity or immediately when pressing `Ctrl + L`, wiping the key from memory.
- **How to fix it:** Enter your PIN again to unlock a new session.

---

## 3. Plugins & Language Packs

### 3.1. Invalid Plugin Package (`.zip`)
- **Why it happens:** MediaVault expects `plugin.json` and the entry script (`main.js` by default) either at the root of the `.zip` archive or inside a single top-level folder.
- **How to fix it:**
  - Avoid nesting plugin files two or more folders deep inside the `.zip`.
  - Check that `id`, `name`, and `version` are present in `plugin.json` and that the entry file exists.

### 3.2. Remote Plugin Download Fails
- **Why it happens:** Downloads from the Official Plugin Catalog require an active internet connection and valid `http://` / `https://` links.
- **How to fix it:** Check your connection or download the `.zip` manually and drag it onto the **Plugins** dropzone.

### 3.3. Plugin Error or Custom Language Cleanup
- **How to fix it:**
  1. Open **Plugins** and toggle the plugin off to unload its styles, buttons, and any custom language pack (reverting automatically to English if that language was active).
  2. Click **Open Folder** to inspect or remove its folder inside `<VaultRoot>/.plugins/`.

---

## 4. Application Updates & UI Recovery

### 4.1. Updates in MediaVault Edge (GitHub Releases)
- **Behavior:** MediaVault Edge checks for new versions once shortly after launch (with a 6-second timeout so offline launches are never delayed) and displays a discreet bottom-right notification asking if you want to update.
- **Manual Check:** You can check manually anytime in **Settings → About**.

### 4.2. Updates in MediaVault Atlas (Microsoft Store)
- **Behavior:** Store builds delegate updates directly to the **Microsoft Store** and **Windows Update**.

### 4.3. Unsaved Changes & Crash Recovery
- **Unsaved Changes Prompt:** Leaving **Settings** or **Edit Details** with unsaved edits asks for confirmation so you do not lose work by accident.
- **Error Screen Recovery:** If an unexpected UI error occurs, MediaVault catches it safely and offers a one-click **Reload** button without touching your library files on disk.