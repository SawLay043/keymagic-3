# Pull Request Summary (GUI Improvements)

**Suggested Title:** `gui: multi-file import, keyboard refresh/in-place update, multi-select removal, reordering, and dark mode toggle`

---

## Overview

This PR adds quality-of-life improvements to the KeyMagic 3 GUI (`keymagic-shared/gui`) for keyboard management and appearance:

1. **Multi-file `.km2` import**
   - Enabled `multiple: true` in the file picker (`addKeyboardFromFile`) so multiple `.km2` files can be imported in a single action, auto-activating the first keyboard if the list was empty.

2. **Keyboard Refresh & In-place `.km2` Update (with confirmation + status)**
   - Added `source_path` tracking (`InstalledKeyboard.source_path` / `KeyboardInfo.source_path`, persisted in Windows Registry `SourcePath` and config with `#[serde(default)]` backward compatibility).
   - Added a **Refresh** button in the Keyboards header (`refresh_keyboards` command) with a confirmation dialog, spinning loading indicator, reload timestamp status, and `Updated` row badge. It checks each keyboard's `source_path` (if present and changed) or reloads from `keyboards_dir`, refreshes metadata/icons/hashes, and reloads the active engine.
   - Added an **Update .km2…** button in the keyboard detail footer (`update_keyboard_from_file` command) with confirmation to replace an installed keyboard's `.km2` file in-place while preserving its ID, hotkey, enabled state, and active status.

3. **Multi-select & Bulk Removal**
   - Added `Ctrl`/`Cmd+Click` (toggle) and `Shift+Click` (range) multi-selection in the installed keyboards list.
   - Added a bulk selection summary view with **Clear selection** and **Remove selected (N)…** (with confirmation), automatically activating another enabled keyboard if the active one was removed.

4. **Rearrangeable Keyboard List Order**
   - Added `sort_order` (`InstalledKeyboard.sort_order` / `KeyboardInfo.sort_order`, persisted in Windows Registry `SortOrder`) and `reorder_keyboards` command.
   - Added drag-and-drop row reordering and `↑` / `↓` buttons in the keyboard detail footer, persisted across restarts and reflected in the tray menu.

5. **Manual Dark Mode Toggle & Windows 11 DWM Sync**
   - Added a **Dark mode** toggle in **Settings → General** (persisted in `localStorage` via `data-theme`, alongside `prefers-color-scheme` system fallback).
   - Updated `.backdrop-mica` styles so the sidebar and titlebar follow the selected theme even when the OS theme differs, refined dark palette tokens, and added `set_window_theme` (`window.set_theme`) so Windows 11 DWM / WebView2 updates the native window frame and border.

## Changed Files (`e1bb56b..ed46173`)
- `keymagic-shared/gui/src-tauri/src/commands.rs`
- `keymagic-shared/gui/src-tauri/src/core/keyboard_manager.rs`
- `keymagic-shared/gui/src-tauri/src/lib.rs`
- `keymagic-shared/gui/src-tauri/src/platform/mod.rs`
- `keymagic-shared/gui/src-tauri/src/platform/windows.rs`
- `keymagic-shared/gui/src/index.html`
- `keymagic-shared/gui/src/main.js`
- `keymagic-shared/gui/src/styles.css`

## Scope & Testing
- The GUI frontend and core Rust commands live in the shared `keymagic-shared/gui` codebase (cross-platform), with Windows Registry persistence for `SourcePath` and `SortOrder` added in `platform/windows.rs`.
- **Built and tested on Windows (`x86_64-pc-windows-msvc`) only** — macOS and Linux builds/behavior have not been tested.
