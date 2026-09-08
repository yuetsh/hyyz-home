# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm start          # Dev server (production mode)
npm run build      # Production build
npm run build:staging  # Staging build
npm run fmt        # Format with Prettier (*.js, style.css, index.html)
```

No test suite exists. Prettier is the only code quality tool.

## Architecture

This is a static IoT learning portal — a single-page app built with vanilla JS and Vite. No framework.

**Module responsibilities:**
- `main.js` — entry point, calls `initApp()`
- `app.js` — application lifecycle: reads localStorage, wires event listeners, orchestrates everything
- `data.js` — registry of external learning platform links (OJ, code runners, books, etc.)
- `render.js` — generates HTML for site cards and pins from `data.js` entries
- `i18n.js` — translation system with a `t()` function; supports 11 language variants (Chinese variants, EN, JA, KO, plus joke languages: wenyan, mars, garbled, binary, meow, emoji)
- `theme.js` — registry of the design themes (`DESIGN_THEMES`) plus the dark/light toggle; each theme is a block of CSS in `style.css`, and its display name lives in `DESIGN_THEME_LABELS` in `i18n.js` (one entry per language) with a matching `<li role="option">` in `index.html`

**Data flow:** `app.js` → reads prefs from `localStorage` → calls `render.js` to build the card grid from `data.js` → applies theme via `theme.js` → uses `i18n.js` for all UI strings.

**State persistence:** language, design theme, and dark/light preference are all stored in `localStorage`.

**Site URLs** are injected at build time via `import.meta.env.VITE_*` environment variables.

**Themes:** the themes listed in `FORCED_DARK_DESIGN_THEMES` (Terminal, Cyberpunk, Persona 5, Vaporwave) force dark mode and disable the light/dark toggle.

Theme CSS follows two selector conventions. Older themes scope each mode separately
(`html[data-theme="dark"][data-design-theme="x"]`). Newer ones use
`html[data-theme][data-design-theme="x"]` for rules shared by both modes — `[data-theme]` is always
present, and including it raises specificity above the generic dark-mode block near the top of
`style.css`, which would otherwise win. Per-mode differences are then expressed through the theme's
own CSS variables.

**Background patterns:** a theme can lay a tiled motif over the page by setting `--pattern`
(a seamless SVG in `public/textures/`), `--pattern-size`, `--pattern-color`, and optionally
`--pattern-speed` / `--pattern-drift-to` for the slow drift. The shared `#app::before` layer applies
the SVG as a *mask* and paints `--pattern-color` through it, so one tile serves both light and dark —
only the colour variable changes. Themes that set no `--pattern` get a transparent, unmasked,
0s-duration layer, i.e. no cost. (Animal Crossing predates this and tiles its own raster image on
`body::before` instead.)
