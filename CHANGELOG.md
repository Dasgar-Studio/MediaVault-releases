# Changelog

All notable changes to **MediaVault** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.2] - 2026-11-28

### Added
- **Unified Filter, Sort & Hidden Items Funnel:**
  - Combined sorting criteria, icon-based ascending/descending toggles, multi-status checkboxes, watched and total progress range sliders, tag filters, hidden-item visibility, and one-click reset into a single top-bar filter menu that remembers your active filters per library.
- **Richer Media Detail Sheets & Editor:**
  - Added support for start and end dates, release/publication status, clickable external links, navigable relations to other entries in your library, and independent collapsible or expanded toggles for synopsis and personal notes.
- **Safe Gallery Cover Deletion:**
  - Added the ability to delete images directly from the vault cover gallery, automatically checking whether any active, trashed, or unlocked private entry still uses the image and warning before removing it.
- **Inline Category Manager & Smart Section Navigation:**
  - Added inline category renaming and deletion right from the sidebar category menu, automatic cleanup of empty category folders (including `General` when emptied), and direct navigation into sections that only have one category.
- **Plugin Language Pack Support:**
  - Refined custom language registration so community language packs (such as Catalan) stay selectable across restarts, fall back cleanly when a key is missing, and unload cleanly when the plugin is disabled or removed.

### Changed
- **User-Prompted Update Notifications:**
  - Replaced automatic background updates in **MediaVault Edge** with a discreet bottom-right notification that lets you choose when to update or dismiss it.
- **Cleaner Shelf Cards & Adaptive Top Bar:**
  - Removed category text labels from shelf cover cards, matched the hidden badge icon size to the favorite heart icon, and made top-bar action buttons collapse cleanly to icons on narrower windows.
- **Improved Kanban Board Controls:**
  - Replaced mid-board column folding with sticky horizontal pinning for key columns, clean column hiding and restoring without empty gaps, and smoother drag-and-drop card movement.

---

## [1.0.1] - 2026-11-26

### Added
- **Multi-Edit Mode & Hide Controls in Top Bar:**
  - Moved **Multi-Edit** and **Show/Hide Hidden Items** controls into the top toolbar, adapting automatically to the active view.
  - Expanded bulk actions with batch category assignment, favorite toggles, hide/unhide toggles, and confirmation summaries showing how many entries were updated.
- **Hidden Entries Support:**
  - Added the ability to hide or unhide individual entries from the card context menu or bulk action bar, with a badge and indicator when hidden entries are visible.
- **Collapsible Kanban Columns & Horizontal Scrolling:**
  - Added column collapse toggles when a board has more than 5 status columns, saving collapsed states per library and enabling horizontal scrolling.
- **Edit Saved Custom Themes:**
  - Added inline editing in **Settings → Appearance** to update both the name and colors/effects of existing custom themes, with a quick cancel button.

### Changed
- **Per-Library Sort Persistence & Two-Column Direction Selector:**
  - Saved and restored sort criteria and direction independently per library, with a cleaner two-column direction selector.
- **Kanban Sort Preservation & Search Reset:**
  - Kept the active sort order intact when dragging cards on the board unless custom order is selected, and cleared residual search queries when switching sections from the sidebar.
- **Localization Updates:**
  - Added 30 new translation keys across all 6 built-in languages (`en`, `es`, `fr`, `pt`, `de`, `ja`).

### Removed
- **Percentage Progress Sort Option:**
  - Removed the redundant percentage progress sort option in favor of unit-based progress sorting.

---

## [1.0.0] - 2026-11-25

### Added
- **Initial Public Release (Microsoft Store & Windows x64):**
  - Published **MediaVault Atlas** on the Microsoft Store with Windows Update integration, alongside **MediaVault Edge** (Windows Installer and Portable Edition) on GitHub Releases.
- **Local-First Markdown Library:**
  - Stores every entry as a clean, human-readable Markdown file inside local folders with instant incremental caching, live two-way sync, automatic file relocation on rename, duplicate name protection, and one-click `.zip` backups.
- **Shelves, Dashboard & Kanban Board:**
  - Customizable 5-to-10-column shelves with half-star ratings, quick `+1` / `-1` progress buttons, automatic gradient covers, an executive dashboard with quick-resume, an interactive Kanban board, and detailed media sheets with multi-season breakdowns and custom fields.
- **Browser-Style History, Spotlight Search & Recycle Bin:**
  - Back/forward navigation (`Alt + Left/Right` or mouse side buttons) with unsaved-changes prompts, `Ctrl + K` Spotlight search, `Shift + Click` multi-selection, and a visual recycle bin with batch restore.
- **Zero-Knowledge Encrypted Private Vault:**
  - PIN-protected private space secured with **AES-256-GCM** encryption, an offline recovery key (`VAULT-XXXX-XXXX-XXXX-XXXX`), a 10-minute inactivity auto-lock, and an instant `Ctrl + L` panic lock.
- **Themes, Icons, Plugins & 6 Languages:**
  - 12 built-in themes plus a live custom theme studio, 150+ searchable section icons, an offline `.zip` plugin system with an on-demand Official Plugin Catalog, and support for English, Spanish, Japanese, French, German, and Portuguese.