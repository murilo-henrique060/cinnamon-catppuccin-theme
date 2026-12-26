# Cinnamon Catppuccin Theme

Soothing pastel **Catppuccin** themes for the **Cinnamon** desktop environment — covering Cinnamon Shell, GTK 2, GTK 3, GTK 4, and Metacity across all **4 flavors × 14 accents (56 variants)**, built with the [`cinnamon-theme-builder`](https://www.npmjs.com/package/cinnamon-theme-builder) (`ctb`) CLI.

## Included Variants (56)

All **4 official Catppuccin flavors** × **14 accents**, mapped following the Catppuccin Style Guide (`src/_catppuccin.scss`):

| Pattern | Style | Description |
| --- | --- | --- |
| `catppuccin-latte-<accent>` | Light | Lightest flavor harmoniously inverting Catppuccin's dark palettes |
| `catppuccin-frappe-<accent>` | Dark | Subdued, muted dark palette |
| `catppuccin-macchiato-<accent>` | Dark | Medium-contrast soothing dark palette |
| `catppuccin-mocha-<accent>` | Dark | Deepest original Catppuccin dark palette |

**Available `<accent>` values (14):** `rosewater`, `flamingo`, `pink`, `mauve`, `red`, `maroon`, `peach`, `yellow`, `green`, `teal`, `sky`, `sapphire`, `blue`, `lavender`.

---

## Installing a Theme Permanently

### Option 1: Download from GitHub Releases (Recommended)

1. Go to the [Releases](https://github.com/murilo-henrique060/cinnamon-catppuccin-theme/releases) page and download either:
   - A single variant archive: `catppuccin-<flavor>-<accent>.zip` (e.g. `catppuccin-mocha-mauve.zip`)
   - All 56 variants in one archive: `catppuccin-all.zip`
2. Extract the `.zip` into `~/.themes/` (or `/usr/share/themes/` for system-wide installation):

```bash
mkdir -p ~/.themes
unzip catppuccin-mocha-mauve.zip -d ~/.themes/
# Or install all 56 variants at once:
unzip catppuccin-all.zip -d ~/.themes/
```

### Option 2: Build from Source

**Prerequisites:** Node.js 18+ and the global `ctb` CLI:

```bash
npm install -g cinnamon-theme-builder
```

Then build or live-test directly from this repository:

```bash
# Build all 56 variants into dist/ and zipped releases into dist/release/
ctb build

# Build specific variants only
ctb build catppuccin-mocha-mauve catppuccin-latte-blue

# Build without generating .zip files
ctb build --no-zip

# Live-test a variant (symlink + watch + auto-reload; Ctrl+C to restore)
ctb dev catppuccin-mocha-mauve

# Remove dist/
ctb clean
```

Copy any built folder from `dist/` into `~/.themes/`:

```bash
mkdir -p ~/.themes
cp -r dist/catppuccin-mocha-mauve ~/.themes/catppuccin-mocha-mauve
```

Then open **System Settings → Themes** and select your chosen variant (e.g. **Catppuccin-Mocha-Mauve**) for **Desktop**, **Applications**, and **Window Borders**.

---

## Project Structure

```text
cinnamon-catppuccin-theme/
├── theme.json                      # Root metadata for index.theme & release bundle naming
├── src/
│   ├── _catppuccin.scss            # Official Catppuccin palettes (4 flavors) & style-guide helpers
│   ├── _colors.scss                # Core palette + derived semantic tokens (!default)
│   ├── _common.scss                # Stage, buttons, entries, scrollbars, sliders, checks, tooltip
│   ├── _menu.scss                  # Popup menus, submenus & Application Menu
│   ├── _panel.scss                 # Panel, window list, grouped window list, launchers, applets
│   ├── _overview.scss              # Expo, workspace overview, Alt-Tab switcher & desklets
│   ├── _dialogs.scss               # Modal, Run, Mount/Process dialogs, About, LookingGlass, Keyboard
│   ├── _calendar.scss              # Calendar & events applet
│   ├── _notifications.scss         # Notifications, OSD & notification applet
│   ├── _sound.scss                 # Sound applet & media player
│   ├── _cinnamon.scss              # Entrypoint aggregating all partials in cascade order
│   ├── assets/                     # Cinnamon SVG templates
│   ├── templates/                  # GTK 2/3/4 and Metacity templates recolored during build
│   └── variants/                   # All 56 Catppuccin variants (4 flavors × 14 accents)
└── dist/                           # Generated themes & release zips (git-ignored)
    ├── catppuccin-<flavor>-<accent>/
    └── release/                    # Per-variant .zip files + catppuccin-all.zip
```
