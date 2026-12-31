# L4D2 Radial Studio

A single-file, browser-based visual editor for **Left 4 Dead 2** radial menus (`radialmenu.txt`) and keyboard bindings (`kb_act.lst`). Build, test, validate, and compile your custom vocalizer directly into a `.vpk` addon—no local installs required.

## Features

* **Visual Wheel Studio:** Edit all 9 wedges (`Center` + 8 directions), drag-and-drop to swap positions, browse built-in presets, and filter menus by `kb_act.lst` links, submenus, team/state tags, or warnings.
* **Interactive Test Mode:** Toggle Test Mode (`T`) to simulate mouse-flick navigation, dynamic `alias` switching, and submenu chains in real time.
* **Isolated Loadout Slots & Scratchpad:** Manage multiple saved setups in `localStorage` (with JSON export/import and full Undo/Redo) or experiment safely in the unsaved Ephemeral Scratchpad.
* **`kb_act.lst` Reader & Editor:** Edit sections and keybindings, link them directly to radial menus, and restore the vanilla L4D2 base with one click so your in-game Settings screen displays properly.
* **Diagnostics & Safe Auto-Fix:** Automatically detects duplicate headers, unescaped inner quotes, broken submenu links, `vocalize vocalize` typos, missing vanilla `kb_act.lst` bases, and `iMT_` vocalize dependencies.
* **Export & In-Browser `.vpk` Builder:**
  * Download `radialmenu.txt`, `kb_act.lst`, or an `autoexec.cfg` keybind snippet.
  * Compile a ready-to-use **Valve VPK v1** archive containing `scripts/radialmenu.txt`, `scripts/kb_act.lst`, `addoninfo.txt`, and an optional auto-cropped `128×128` `addonimage.jpg`.

## Quick Start

1. Open **`L4D2 Radial Studio.html`** in any modern web browser (or deploy it directly to Vercel / GitHub Pages).
2. Click **Import Files** to drag & drop your existing `radialmenu.txt` and `kb_act.lst`, or start from one of the built-in slots.
3. Edit your wheels, check the **Diagnostics** tab, and export your addon from **Export & Binds → Build .vpk**.
4. Place the generated `.vpk` into:

   ```text
   .../Left 4 Dead 2/left4dead2/addons/
   ```

## Note on `iMT_` Vocalize Commands

If your radial menu uses `iMT_` vocalize commands (e.g., from *ion's Vocalizer* or *Vox's*), the compiled `.vpk` will not work on its own without the corresponding talker files. Download the iMT files from this repository and compile your `.vpk` manually with them included.

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `T` | Toggle **Test** mode |
| `C` | Clear the selected wedge |
| `Ctrl + Z` | Undo |
| `Ctrl + Y` / `Ctrl + Shift + Z` | Redo |
| `Esc` | Close open modal |

## Demo Files

When hosted over HTTP/HTTPS (such as Vercel or GitHub Pages), the app automatically looks for optional demo loadouts inside a `demos/` folder on first visit (`radialmenu.txt` + `kb_act_2.lst`, plus `(1)`–`(4)` variants).