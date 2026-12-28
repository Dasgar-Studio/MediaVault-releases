# Changelog

All notable changes to **MediaVault** are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [1.0.4] - 2026-12-28

### Added
- **Clipboard Cover Copy & Paste:** Copy and paste cover images directly from the clipboard with `Ctrl + C` and `Ctrl + V`.
- **Movie Progress in Hours & Minutes:** Switched movie progress tracking from completed/uncompleted to hours and minutes.

### Changed
- **Sharper Images & Windows Icons:** Improved image resolution and regenerated `.ico` bundles with multi-size layers (`16` to `256` px) to prevent Windows scaling artifacts.
- **Confirmed Update Downloads:** Disabled automatic downloads in the updater, added explicit confirmation before downloading, and normalized `v` version prefixes across update notices and the release timeline.

### Fixed
- Fixed version interpolation in update prompts and modals (preventing literal `v{{version}}` strings) and resolved layer stacking (`z-index`) issues in `NewItemModal`.

---

## [1.0.3] - 2026-12-17

### Added
- **Minimum Star Rating Filter:** Quickly filter your library by a minimum star rating.
- **Custom Statuses & Completion Rules:** Create, rename, and reorder custom broadcast/publication statuses across views, filters, and boards. In **Settings → General**, choose whether reaching 100% progress updates the status and whether it saves no date, a date (`YYYY-MM-DD`), or a full timestamp.
- **Expanded Batch Actions:** When editing multiple items at once, you can now change their status, move them to a specific **Section + Category**, and add comma-separated tags with existing-tag suggestions.
- **One-Click Orphaned Cover Cleanup:** Added a cleanup button in **Settings → General** to remove unused cover images after checking active entries, the recycle bin, and unlocked private entries.

### Changed
- **Manual Completion & Clean Dates:** Reaching 100% progress or moving cards in Kanban no longer changes the status or sets a completion date automatically, and older date formats are cleaned up to `YYYY-MM-DD`.
- **Cleaner Settings & Appearance:** Reworked **Schemas** into cleaner tabs (with automatic lowercase section folders and fixed renaming for all Kanban columns), reorganized **General** settings, moved custom themes into 4-swatch cards under **Your Themes**, and made window control buttons easier to click.
- **Detail Layout & Updater Polish:** Moved the progress counter next to the title in detail sheets, fixed version labels and install button wording in the updater, and hid automatic updater options on Microsoft Store builds.

### Fixed
- Fixed a multi-select issue when switching views or tabs and resolved a missing banner image on the dashboard.

---

## [1.0.2] - 2026-11-28

### Added
- **Unified Filter & Sort Menu:** Combined sorting, ascending/descending toggles, status checkboxes, progress range sliders, tag filters, hidden-item visibility, and one-click reset into a single top-bar menu that remembers your choices per library.
- **Richer Detail Sheets:** Added start and end dates, release/publication status, clickable external links, links to related entries in your library, and collapsible/expandable toggles for synopsis and personal notes.
- **Safe Gallery Cover Deletion:** Delete images directly from the cover gallery with an automatic check that warns you if any active, trashed, or unlocked private entry still uses the image.
- **Quick Category & Section Management:** Rename or delete categories right from the sidebar menu, automatically remove empty category folders, and jump straight into sections that only have one category.
- **Plugin Language Packs:** Community language packs (such as Catalan) now stay selected across restarts, fall back cleanly if a text is missing, and unload properly when disabled or removed.

### Changed
- **Non-Intrusive Update Notifications:** Replaced automatic background updates in **MediaVault Edge** with a discreet bottom-right notification so you can choose when to update or dismiss it.
- **Cleaner Shelves & Adaptive Top Bar:** Removed category text labels from shelf cards, matched the hidden badge icon size to the favorite heart, and collapsed top-bar action buttons into icons on narrower windows.
- **Smoother Kanban Controls:** Replaced mid-board column folding with sticky side columns, clean column hiding/restoring without empty gaps, and smoother drag-and-drop movement.

---

## [1.0.1] - 2026-11-26

### Added
- **Top-Bar Multi-Edit & Hidden Controls:** Moved **Multi-Edit** and **Show/Hide Hidden Items** into the top toolbar, adapting automatically to the active view. Expanded bulk actions with category assignment, favorites, hide/unhide toggles, and update summaries.
- **Hidden Entries:** Hide or unhide individual entries from the card menu or bulk action bar, with a badge and indicator when hidden items are shown.
- **Collapsible Kanban Columns & Horizontal Scroll:** When a board has more than 5 status columns, you can collapse columns (saved per library) and scroll horizontally.
- **Edit Saved Custom Themes:** Edit the name, colors, and effects of existing custom themes right from **Settings → Appearance**, with a quick cancel option.

### Changed
- **Per-Library Sort Persistence:** Each library remembers its own sort criteria and direction, with a cleaner two-column direction selector.
- **Kanban Order & Search Reset:** Dragging cards preserves the active sort order (unless custom order is selected), and switching sections from the sidebar clears leftover search queries.
- **Localization Updates:** Added new translation keys across all 6 built-in languages (`en`, `es`, `fr`, `pt`, `de`, `ja`).

### Removed
- Removed the redundant percentage progress sort option in favor of sorting by unit count (episodes, chapters, pages, etc.).

---

## [1.0.0] - 2026-11-25

### Added
- **Initial Public Release:** Published **MediaVault Atlas** on the Microsoft Store (with Windows Update integration) and **MediaVault Edge** (Windows Installer and Portable Edition) on GitHub Releases.
- **Local-First Markdown Library:** Stores every entry as a human-readable Markdown file in local folders with instant caching, live two-way sync, automatic relocation on rename, duplicate name protection, and one-click `.zip` backups.
- **Shelves, Dashboard & Kanban Board:** Customizable 5-to-10-column shelves with half-star ratings, quick `+1` / `-1` progress buttons, automatic gradient covers, a dashboard with quick-resume, an interactive Kanban board, and detailed sheets with multi-season breakdowns and custom fields.
- **History, Quick Search & Recycle Bin:** Back/forward navigation (`Alt + Left/Right` or mouse side buttons) with unsaved-changes prompts, `Ctrl + K` Spotlight search, `Shift + Click` multi-selection, and a visual recycle bin with batch restore.
- **Encrypted Private Vault:** PIN-protected private space with local encryption, an offline recovery key (`VAULT-XXXX-XXXX-XXXX-XXXX`), a 10-minute inactivity auto-lock, and an instant `Ctrl + L` panic lock.
- **Themes, Icons, Plugins & 6 Languages:** 12 built-in themes plus a live custom theme studio, 150+ searchable section icons, an offline `.zip` plugin system with an Official Plugin Catalog, and support for English, Spanish, Japanese, French, German, and Portuguese.