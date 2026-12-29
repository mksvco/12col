# 12col

Browser tool that draws column/row grid guides for any canvas size, previews them live, and exports PNG or SVG. Live at https://12col.xyz. `README.md` covers the user-facing features.

## Layout

- `index.html`: the whole app (CSS, markup and one IIFE of vanilla JS).
- `CNAME`: custom domain, `12col.xyz`.
- `_config.yml`: Jekyll settings for GitHub Pages; `exclude` lists repo files that must not be published.
- `CLAUDE.md`: symlink to this file. Edit `AGENTS.md`.

There is no local build step, package manager, dependency, test suite, linter or CI. The page makes no external requests: no CDN scripts, web fonts or analytics. Keep it that way unless asked.

## Run and check

Open `index.html` directly, or run `python3 -m http.server` and use `http://localhost:8000`. Clipboard buttons need a secure context: HTTPS, localhost and `file://` work, plain HTTP on a LAN address does not.

With no tests, check changes in a browser: preview, Export PNG, Copy PNG, Copy SVG, the Slides guides panel, and reloading a copied link. Also check below 720px wide, where the panel stacks above the canvas.

## Deploy

GitHub Pages serves the root of `main`, so a push to `main` goes live. Pages builds with Jekyll, which copies `index.html` unchanged and leaves out the files under `exclude` in `_config.yml`.

`AGENTS.md` and `CLAUDE.md` must stay off the public site. Add any other internal file to `exclude`, and don't add `.nojekyll` back: it turns the exclusions off.

## How it works

Inputs → `read()` (parse and clamp) → `geometry()` (cell spans in canvas px) → `build(s, k)` (shapes at scale `k`) → `paint()` for canvas or `toSvg()` for SVG. `draw()` runs on every input and refreshes the readouts, preview, Slides panel and saved state.

- **One geometry for all outputs.** Preview, PNG and SVG all use `build()`; change shapes there, not in a renderer. The exception is `slideStops()`, which computes guide positions separately, so a new or changed guide must be updated in both.
- **Scale.** Exports use `k = 1`. The preview is drawn at on-screen resolution, with lines at least 1px, so thin lines survive scaling down.
- **Lines** are whole-pixel rects centred on their position and clamped inside the canvas. `v` marks vertical ones so the SVG can emit real `<line>`s, which stay editable in Figma and Illustrator.
- **SVG groups** have the ids `Background`, `Fill`, `Grid` and `Guides`; empty ones are left out.
- **Grid lines** run the full canvas, through the margins. Fills stay inside the margins.
- **Line thickness 0** hides grid lines but keeps guides at 1px, so a grid can be fills only.
- **Fills** alternate full and half strength (checkerboard for cells).
- **0 or 1 columns/rows**, or gutters that don't fit, collapse that axis to the whole content box. Bad margins or gutters show a warning in the toolbar.
- **Safe areas** are 93% (action) and 90% (title) of the canvas.
- **Copy PNG** passes a promise to `ClipboardItem` so Safari keeps the click's permission while encoding. Don't `await` the blob first.

## Settings and shared links

`fields` lists the input ids that are saved. State goes to `localStorage` (`12col:v1`) and the URL hash; on load the hash wins over `localStorage`.

The hash holds only values that differ from the defaults, and the defaults are the initial values in the HTML. So:

- Changing a default in the markup changes what existing shared links show.
- Field ids are the hash keys. Renaming one breaks existing links.
- Select option values (such as `columns`) are stored in links too.

To add a setting: add the input to the markup with its default, add its id to `fields`, parse and clamp it in `read()`, then use it in `build()`. Inputs inside `aside` redraw automatically; a new `<select>` or a control elsewhere needs its own listener (see `#fill` and `#slideW`).

Hash values are untrusted. `read()` clamps numbers and whitelists `fill`; keep raw values out of `innerHTML` and the SVG string.

## UI conventions

- Compact design-tool look: 248px left panel, 12px system font, 28px controls, one accent colour. Use the CSS variables in `:root`.
- Controls are grouped by section: Canvas, Grid, Margins, Style, Guides, with export buttons in the footer. Copy link, Slides guides and the size readout live in the toolbar.
- Short inline labels, with a `title` tooltip for the full meaning.
- UI text uses US spelling ("color", "center").
