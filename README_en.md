# OMP Status Line Creator

[🇫🇷 FR](README.md) · [🇬🇧 EN](README_en.md)

![OMP Status Line Creator](icon.png)

Compose [Oh My Pi (OMP)](https://omp.sh/)'s status line with the mouse, preview it, and export the config — without editing YAML blind.

![Configurator preview](store/screenshots/01-configurateur.png)

Light theme: ![Configurator in light theme](store/screenshots/02-configurateur-clair.png)

## ✅ Features

- **Full catalog**: all 29 OMP segments (`pi`, `status`, `model`, `mode`, `path`, `git`, `pr`,
  `subagents`, `session`, `session_name`, `collab`, `stream`, `vim`, `tree`, `hostname`, `token_in`,
  `token_out`, `token_total`, `token_rate`, `cache_read`, `cache_write`, `cache_hit`, `cache`,
  `cost`, `context_pct`, `context_total`, `time_spent`, `time`, `usage`) — description, sample
  rendering, left/right toggle, click to add.
- **Stock presets** copied verbatim (`default`, `minimal`, `compact`, `full`, `nerd`, `ascii`,
  `custom`) as pills, active preset highlighted — plus the **customPK1** and **customPK2** pills,
  your own selections. A local preset serialises to `preset: custom`, the only form OMP reads
  back.
- **Real options**: only `pi`, `model`, `path`, `git`, `time`, and `usage` read options; the app
  edits them with OMP's defaults shown.
- **Faithful preview**: two rows like the TUI (metrics embedded in the top border, identity under
  the editor), three data sets — **`rich sample` by default** (everything that can show up),
  `my typical session` (what you actually see) and `empty session` (which segments hide themselves) —
  with real glyphs for the `nerd` / `unicode` / `ascii` symbol presets.
- **Catalog with previews and usage state**: every row shows the **segment's actual rendering**
  (glyph of the selected preset + sample value, ellipsised when long), then a badge `◀`/`▶`/`◀▶`
  plus `×n` when already present, the `n/29` counter, a **“hide already used segments”**
  filter and a hover detail (“used: left ×2”).
- **Bilingual EN / FR UI**: `FR` / `EN` switcher in the header (auto-detected from browser
  language or `?lang=en|fr`, persisted in `localStorage`).
- **Visible version**: the current version is always shown in the header (a `v…` badge); it comes
  from `VERSION` at the repo root and is rewritten into `Web/index.html` by
  `python3 scripts/bump.py` (cross-check: `python3 scripts/bump.py --check`).
- **Displayed OMP version**: the subtitle shows the OMP build **the glyphs were extracted from**
  (read by `scripts/extract-symbols.py` from `omp --version`, written into `Web/symbols.js`), with
  binary and date in the tooltip — no version baked into the HTML anymore.
- **Responsive layout**: three columns above 1240 px, two above 1040, stacked below; the two lists
  collapse to a single column under 780 px, where the drawer also takes the full width. No
  horizontal overflow from 420 px to 1500 px.
- **Two distinct surfaces**: `Export ▾` (primary action, `⌘E`) opens **export** only;
  `Import` opens **import** only — same drawer, exclusive views, matching title.
- **Light / dark theme**: `Auto` (follows the system), `Light`, `Dark` — the dark theme is
  **Catppuccin Frappé** (`#303446`, text `#c6d0f5`, accent `#8caaee`), remembered in the browser.
  The preview deliberately stays terminal-dark — it mimics the TUI.
- **Two-column composer**: `leftSegments` on the left, `rightSegments` on the right, each tile
  showing its **actual rendering** (glyph + sample value). While dragging, a **dashed “drop here”
  marker** shows the exact landing position (the dragged tile turns translucent); dropping into
  the other column flips its side. `Alt`+`↑`/`↓` reorders the selected tile from the keyboard.
- **Automatic switches**: `preset` flips to `custom` as soon as a list or an option is touched
  (outside `custom`, OMP ignores the file's `leftSegments`/`rightSegments`/`segmentOptions`).
- **Guard rails**: empty-list warning (`[]` inherits no preset → empty bar), unknown segment ids
  reported on import.
## 🧠 Usage

1. Open `Web/index.html`; the app starts from the current config (`My current config`).
   Panels: catalog on the left, preview + lists in the middle, presets / settings / options on the right.
2. Click segments from the catalog, reorder by drag and drop, `⇄` flips side, `×` removes.
3. Check the preview, then open **Export / Import** in the header, pick the **Commands** tab,
   copy and apply.
4. Restart the OMP session: **the status line is not hot-reloaded**.

## ⚙️ Settings

Exported settings are the OMP schema keys: `preset`, `separator`, `contextLine`, `sessionAccent`,
`transparent`, `compactThinkingLevel`, `showHookStatus`, `leftSegments`, `rightSegments`,
`segmentOptions`.
Two facts verified in the binary, both surfaced in the UI:

- `separator` has **no effect** in `plain-*` display modes (the terminal one): the separator there
  is a hardcoded `·`; the setting only applies in `box`/`band` modes.
- the `usage` segment always renders the plan label ("OpenCode Go"): no option turns it off.

## 🧾 Commands

```bash
open Web/index.html                      # run the app (no server, no dependency)
python3 scripts/extract-symbols.py       # regenerate Web/symbols.js from the `omp` on PATH
python3 scripts/extract-symbols.py /path/to/omp
python3 scripts/bump.py                  # CalVer bump: VERSION + Web/index.html (+ READMEs if applicable)
python3 scripts/bump.py 2026.10.01       # force a version
python3 scripts/bump.py --check          # verify VERSION <-> Web/index.html

omp config get statusLine.leftSegments          # check what is applied
omp config set statusLine.preset custom         # what the “Commands” tab produces
```

## 📦 Build & Package

No build: `Web/index.html` + `Web/symbols.js` are served as-is (opening the file is enough).
`Web/symbols.js` is **generated** — do not edit it by hand. The `APP_VERSION` constant in
`Web/index.html` is written by `scripts/bump.py` (it feeds the header version badge) — do not edit
that either. `Web/icon.png` (copy of `Web/icon2.png`) is the app icon; a copy is kept at the repo
root (convention). `Web/icon2b.png` is the high-res source.

## 🧪 Installation

Nothing to install: clone the repository and open `Web/index.html`. The composer state lives in the
browser's `localStorage`; the app never writes to disk.

## 🔗 Links

- [Oh My Posh Configurator](https://github.com/jamesmontemagno/ohmyposh-configurator) — the equivalent that inspired this tool.
- [omp.sh](https://omp.sh) — Oh My Pi.
- `omp://settings.md` and `omp://models.md` — docs embedded in the OMP app.

## 🚧 Known limits

- What OMP cannot do, the configurator does not invent: a preview option contradicting the real
  terminal rendering (hiding the `usage` segment's `5h/7d/mo` labels, for example) has no place
  here.
- The preview reproduces **the layout**, not ANSI escape codes: colors follow the `titanium`
  theme schematically.
- `nerd` glyphs need a Nerd Font installed to render; the `unicode` and `ascii` presets work
  everywhere.
- If Stencil adds or renames a segment, the catalog must be updated by hand
  (`scripts/extract-symbols.py` only refreshes glyphs).
