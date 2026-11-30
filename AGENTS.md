# AGENTS.md

Static, build-free papercraft site: one `index.html` plus four A4 SVG cut sheets. No package.json, test runner, linter, or CI — edit files directly and verify in a browser. Opening `index.html` from disk (`file://`) is supported.

## Read first

- `.agent/skills/papercraft-ui-ux/SKILL.md` — mandatory visual, SVG, and print rules for this project.
- UI copy and code comments are in Spanish; keep them that way.

## Layout

- `index.html` — single file with all CSS/JS inline. Tabs `3d`, `chico`, `chica`; inline isometric previews; zoomable sheet viewers; dedicated `#print-stage`; checklist persisted in `localStorage`.
- `marioneta_chico_hoja{1,2}.svg` / `marioneta_chica_hoja{1,2}.svg` — print masters. Sheet 1 holds head, torso, and details; sheet 2 holds limbs, shoes, and cruceta. Tabs run T1–T26 on sheet 1 (chica ends at T25) and T30–T99 on sheet 2. The skill's "T1..T85" is stale.
- `imagenes titeres/` — photos of the physical puppets, used as appearance reference and as the source for the “Las originales” polaroids. The page loads three copies from `fotos/` (a curated subset); keep that folder in sync when changing them.
- Narrative: the site is a personal gift from Jeffry to Marta (“Cantaribeños”). Tab labels are “Los dos / Cantaribeño / Cantaribeña”, but internal keys (`3d`, `chico`, `chica`) and `PUPPET_SHEETS` are unchanged. The four SVG masters stay untouched; only `index.html` carries the narrative.

## Template invariants

- Each sheet is exact A4 at 1:1: `width="210mm" height="297mm" viewBox="0 0 210 297"`. One SVG unit = 1 mm; keep all geometry inside 210×297 mm and keep the legend and 5 cm control ruler on every sheet.
- Stroke semantics live in each SVG's `<style>`: `.cut` black outline, `.mountain` red dashed fold, `.valley` blue dash-dot fold, `.tab` gray 5 mm glue flap, `.thread` magenta thread hole. Never add `fill:none` to `.cut` — it overrides the shape's `fill` attribute and erases the piece color; use `.cut-outline` only for legend samples.
- Keep every `<text>` self-contained: inline `fill="#111111"`, `font-family="Arial, sans-serif"`, `font-size="3.2"` (`2.5` for `T#` tab numbers), `dominant-baseline="middle"`, and `text-anchor="middle"`. Do not rely on SVG `<style>` classes for typography, and avoid overlaps between pieces, tabs, and page margins.
- Template colors are duplicated in the inline 3D SVGs, spec chips, and copy in `index.html`; update all of them when changing a puppet's design.

## Page and print wiring

- Load sheets in viewers and the print queue with `<img src="*.svg">`. `<object>`/`<iframe>` fail under `file://` and during printing; inline SVG is only for the 3D gallery and legend icons.
- Printing goes through `#print-stage`: `printFiles()` waits for `populatePrintStage()` to load images before calling `window.print()`. `@media print` hides everything except `#print-stage`; each `.print-page` is exactly 210×297 mm, and the last page removes `page-break-after` to avoid a blank trailing page.
- When adding or renaming a sheet, update `PUPPET_SHEETS` (`chico`, `chica`, `all`), its viewer card, and the hard-coded sheet-count text. `switchTab()` queues the selected puppet's sheets, or all four for the 3D tab.
- Checklist state uses localStorage key `origami_papercraft_checklist_v1`. Deep links `#3d`, `#chico`, and `#chica` are read only at page load.

## Verify (no automated tests)

- Open `index.html`; check the three tabs, zoom controls, print buttons, and checklist persistence.
- Print preview must be A4 at 100% with no margins. The 5 cm ruler on the sheet must measure 5.0 cm, and only the selected 1, 2, or 4 pages should be queued, with no blank page at the end.
