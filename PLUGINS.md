# MediaVault Plugin Developer Guide & API Reference

MediaVault includes a sandboxed, local-first plugin system that lets developers build custom tools, full-page views, metadata scrapers, UI actions, and runtime language packs without modifying the core application. All plugins reside inside `<VaultPath>/.plugins/<plugin-folder>/` so extensions remain portable per vault and compliant with desktop/Store distribution rules.

---

## 1. Directory Layout, Bundling & Installation

Each plugin lives in its own folder under `<VaultPath>/.plugins/`:

    <VaultPath>/
    └── .plugins/
        └── <plugin-folder>/
            ├── plugin.json       # Required manifest
            ├── main.js           # Self-contained ESM entry or bundle
            └── styles.css        # Optional stylesheet injected into document.head

### Bundling & Runtime Evaluation Rules
- MediaVault reads the entry file (`manifest.entry` or `manifest.main`, defaulting to `main.js`) as UTF-8 text in the renderer and evaluates it via `new Blob([jsSource], { type: 'application/javascript' })` + `URL.createObjectURL(...)` + `import(...)`, immediately revoking the `Blob URL`.
- Because evaluation happens from a `Blob URL`, relative `./` imports or unbundled external JSON/asset imports will fail at runtime. Bundle multi-file plugins into a single ESM `main.js` before packaging.
- `styles.css` is loaded separately when `plugin.hasStyles` is true and injected as `<style id="plugin-style-${plugin.id}">` inside `document.head` (avoiding duplicate injection if already present).

### Installation Paths in MediaVault
- **Local ZIP Picker & Drag-and-Drop:** Users can select or drag a `.zip` archive in `PluginsView`. The main process (`pluginService.js`) extracts into a temp directory (`Expand-Archive` on Windows; `unzip -o -q` on POSIX), resolves the root containing `plugin.json` (either at archive root or inside a single non-hidden subfolder excluding `__MACOSX`), validates `id`, `name`, `version`, and the entry JS file, sanitizes `manifest.id` (`[^a-zA-Z0-9_-]` -> `_`), replaces any existing folder under `.plugins/<safePluginId>`, and cleans up temp folders.
- **Remote ZIP Install:** `installPluginFromUrl` validates `http(s)` URLs, follows up to 5 `3xx` redirects with `User-Agent: MediaVault-PluginInstaller/1.1`, downloads the `.zip` to a temp folder, and delegates to `installPluginFromZip`.
- **Direct Folder Access:** `openPluginsFolder` ensures `<VaultPath>/.plugins` exists and opens it in the OS file explorer.

---

## 2. Manifest Specification (`plugin.json`)

| Field | Type | Required | Behavior & Notes |
| :--- | :--- | :--- | :--- |
| `id` | `string` | **Yes** | Plugin identifier. Also used in `${id}-view` slot naming and `plugin-style-${id}` style tags. |
| `name` | `string` | **Yes** | Display name in the Plugin Library and fallback label for registered actions. |
| `version` | `string` | **Yes** | Version string displayed on plugin cards and full views. |
| `author` | `string` | No | Author name shown in `PluginsView` (defaults to `"Unknown"`). |
| `description` | `string` | No | Summary shown on plugin cards and `PluginFullView` header. |
| `icon` | `string` | No | Icon identifier (defaults to `"Puzzle"`). |
| `main` / `entry` | `string` | No | Entry JS filename (reads `manifest.entry || manifest.main || 'main.js'`), normalized to prevent path traversal. |
| `styles` | `string` | No | When `styles.css` exists in the plugin folder, `hasStyles` is `true` and `plugins:load-styles` reads `styles.css`. |
| `slots` | `string[]` | No | Declared target slots (`"pluginsView"`, `"toolbar"`, `"detail"`, `"floating"`). |
| `permissions` | `string[]` | No | Declared permission strings (`"vault:read"`, `"vault:write"`, `"network:download"`). They are metadata declarations on the manifest; actual runtime capabilities come from `pluginApi` and `window.api`. |

---

## 3. Lifecycle Hooks & Host Execution Flow

Plugins can export named ESM functions and/or a default export object:

- `activate(api)`: Runs when an enabled plugin is activated (on vault load/mount, when toggled on, or after re-activation). Register slot views, auto-fill handlers, UI buttons, and custom languages here.
- `deactivate()`: Runs when a plugin is disabled, uninstalled, or reloaded before re-installing a ZIP. Clean up any external state, timers, or listeners you created.
- `mount(container, api)` & `unmount()`: Used when rendering a full-screen plugin view (`PluginFullView`).

### How `PluginFullView` Renders a Plugin
1. Clears `targetContainer.innerHTML = ''`.
2. Checks `registeredSlotViews.get(`${plugin.id}-view`)` first and invokes `slotRender(targetContainer)` if present.
3. Otherwise falls back to `instance.module.mount(targetContainer, instance.api)` if exported.
4. If neither exists, renders a fallback message indicating no registered view interface.
5. On unmount or `pluginId` change, calls `instance.module.unmount()` (if exported) and clears `targetContainer.innerHTML = ''`.

### Teardown Behavior (`deactivatePlugin`)
When deactivating a plugin:
- Calls `module.deactivate()` if defined.
- Unregisters every custom language code recorded for that `pluginId` (reverting active language to `'en'` if one of those custom codes was active).
- Removes all `floatingActions`, `toolbarActions`, and `detailActions` registered with `pluginId`.
- Removes `<style id="plugin-style-${pluginId}">` from `document.head`.
- Deletes `pluginId` from `loadedInstances`.

---

## 4. Runtime API (`pluginApi`) Reference

### Context & State Properties
- `pluginId`: Active plugin ID string.
- `vaultPath`: Current vault root path on disk.
- `language`: Active locale code (`'en'` fallback if unset).
- `setLanguage(code)`: Switches active UI language if the code exists in built-in or custom registered languages.
- `items`: Array of normalized vault items available at activation time.
- `customTypes`: Array of configured section definitions at activation time.
- `nativeApi`: Direct reference to `window.api` (Electron preload bridge).

### Vault & Asset Methods
- `saveItem(payload)`: Calls `savePluginItem(pluginId, payload)`, which normalizes and sanitizes metadata via `VaultContext` (`sanitizeMetadataForSave` + `normalizeMetadata`) and isolates plugin-specific data under `metadata.plugin_data[pluginId]` (using `payload.pluginData` if provided, otherwise `existingMeta.plugin_data?.[pluginId]`, sanitized via `sanitizePluginNamespaceData`).
- `deleteItem(id, isSecure)`: Deletes an item from the vault or secure vault.
- `refreshVault()`: Reloads vault configuration, scans items and physical category folders from disk, and updates `VaultContext`.
- `navigate(filterObj)`: Clears `selectedItem` (`null`) and updates `activeFilter` (for example `{ type: 'plugin-view', pluginId: api.pluginId }` or `{ type: 'plugins', category: null }`).
- `openItem(targetItem)`: Sets `selectedItem` to open the item inside `DetailView`.
- `downloadCover(imageUrl, title)`: Invokes `window.api.downloadPluginAsset({ vaultBasePath, url, title })`, downloading from Node.js (`http`/`https` with redirect handling up to 5 hops) into `<VaultPath>/.assets/<safePrefix>_<timestamp>.<ext>` and returning `".assets/<fileName>"` (or `null` on failure).

### UI & Extension Registration Hooks
- `registerSlotView(slotId, renderFn)`: Registers `(container) => ...` in `registeredSlotViews` (typically `${api.pluginId}-view`).
- `registerAutoFill(handler)`: Attaches `handler` as `plugin._autoFillHandler`. When `NewItemModal` triggers auto-fill for a title and `selectedType`, it invokes `handler(trimmedTitle, selectedType)` on active plugins supporting auto-fill (`plugin._autoFillHandler` or `instance.module?.autoFillItem`) and populates `title`, `category`, `rating`, `totalProgress`/`total`, and cover (downloading `cover_url` / `coverUrl` via `instance.api.downloadCover` when present).
- `registerFloatingAction({ id, label, icon, onClick })`: Registers a floating action button (`icon` defaults to `'Puzzle'`).
- `registerToolbarButton({ id, label, icon, onClick })`: Registers a toolbar action button (`icon` defaults to `'Puzzle'`).
- `registerDetailButton({ id, label, icon, onClick })`: Registers a button in `DetailView`'s action bar (`icon` defaults to `'Puzzle'`). Clicking it invokes `action.onClick(currentItem)`.

### Custom Language Hooks
- `registerLanguage({ code, label, flag, translations })`: Registers a custom runtime locale in `LanguageContext` and tracks `code` under `plugin.id` for automatic cleanup on deactivation. Rejects empty codes, built-in locale codes (`en`, `es`, `ja`, `fr`, `de`, `pt`), or invalid `translations` objects. Missing keys automatically fall back to English (`en`) and support `{{variable}}` interpolation.
- `unregisterLanguage(code)`: Removes a custom locale and reverts active language to `'en'` if that locale was active.
- `getBaseTranslations()`: Returns a deep clone (`structuredClone(baseTranslations)`) of the English base dictionary.

---

## 5. Item Metadata, Paths & Theme Tokens

### Item Structure & File Paths
Each markdown entry has `{ id, filePath, metadata, content, isSecure }`. Key `metadata` fields include `title`, `type`, `category`, `status`, `rating`, `favorite`, `release_year`, `creator`, `studio`, `cover_local`, `cover_url`, `tags`, `synopsis`, `personal_review`, `seasons`, `custom_fields`, `created_at`, `updated_at`, and `progress: { mode, current, total, unit }`.

Use `window.api.joinPath` when building new file paths so path separators match the host OS:

    const safeFileName = `${cleanTitle.replace(/[^a-zA-Z0-9_-]/g, '_')}.md`;
    const filePath = await window.api.joinPath(
        api.vaultPath,
        sectionFolder,
        categoryFolder,
        safeFileName
    );

### Theme CSS Variables, RGB Channels & Finish Attributes
In addition to core variables (`--bg-main`, `--bg-surface`, `--bg-card`, `--bg-card-hover`, `--bg-chrome`, `--bg-chrome-gradient`, `--bg-elevated`, `--shelf-wood`, `--text-main`, `--text-muted`, `--accent-primary`, `--accent-secondary`, `--accent-glow`, `--accent-danger`, `--accent-success`, `--border-subtle`, `--border-focus`), `ThemeContext` injects space-separated RGB channels (`--bg-main-rgb`, `--bg-surface-rgb`, `--bg-card-rgb`, `--bg-chrome-rgb`, `--bg-chrome-gradient-rgb`, `--bg-elevated-rgb`, `--shelf-wood-rgb`, `--accent-primary-rgb`, `--accent-secondary-rgb`, `--accent-glow-rgb`, `--border-subtle-rgb`) for `rgba(var(--...-rgb), alpha)` usage, plus root attributes `data-ambient-glow`, `data-accent-gradient`, and `data-surface-depth`.

### Practical Gotchas for Plugin Authors
1. **`pluginApi.items` and `pluginApi.language` are passed at activation:** If your plugin needs the latest vault items or active language later during user interaction, read from `api.refreshVault()` / `api.nativeApi` or re-query state inside your handlers rather than relying solely on stale initial references.
2. **Avoid `undefined` inside metadata payloads:** Always sanitize or omit `undefined` properties before saving items so YAML frontmatter serialization never encounters unexpected undefined values.
3. **Keep styles scoped by prefix:** Because all enabled plugins share `document.head` and the renderer DOM, prefix CSS classes and IDs (such as `.imdb-...`) to prevent collisions with MediaVault or other plugins.
4. **Return clean teardown from `mount`:** Even when `PluginFullView` clears `containerRef.current.innerHTML` on unmount, implementing `unmount()` lets your plugin release any internal timers, observers, or references cleanly.