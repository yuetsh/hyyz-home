# EVA (NERV) Theme Design Spec

Date: 2026-05-18  
Status: Approved

## Overview

Add an `eva` design theme based on NERV's command center UI from Neon Genesis Evangelion. Forced dark mode only — EVA's UI has no light variant. Orange-on-black terminal aesthetic with mechanical `steps()` transitions throughout.

## Theme Registration

**theme.js changes:**
- Add `"eva"` to `DESIGN_THEMES` array (after `"nier-automata"`)
- Add `"eva"` to `FORCED_DARK_DESIGN_THEMES` Set — dark only, toggle disabled
- Add i18n labels for all 11 language variants in `i18n.js`

## Color Palette

### Dark mode only (NERV Command Center)

```
--page-gradient:    #050505          接近纯黑，极轻微暖调
--accent:           #d94e00          NERV 橙红
--accent-rgb:       217, 78, 0
--accent-2:         #ff8c1a          高光橙（悬停/激活）
--accent-3:         #f0b060          琥珀白（终端文字色）
--title-gradient:   #d94e00 → #ff8c1a → #d94e00
--control-bg:       rgba(5,5,5,0.96)
--control-border:   rgba(217,78,0,0.5)
--control-inset:    rgba(217,78,0,0.06)
--control-fg:       #f0b060
```

### Background texture

Three layers:
1. 中央暗角：`radial-gradient(ellipse at 50% 50%, transparent 25%, rgba(0,0,0,0.75) 100%)`
2. 水平扫描线：`repeating-linear-gradient(0deg, transparent 0px 2px, rgba(217,78,0,0.035) 2px 3px)`
3. 顶/底橙色边框线：`linear-gradient(to bottom, rgba(217,78,0,0.25) 0px, rgba(217,78,0,0.25) 1px, transparent 1px, transparent calc(100% - 1px), rgba(217,78,0,0.25) calc(100% - 1px), rgba(217,78,0,0.25) 100%)`

## Animations

### `@keyframes nerv-flicker`
Applied to `.title`, `animation: nerv-flicker 8s infinite`. Boot/power-on flicker effect.

```
0%, 100%  { opacity: 1; text-shadow: none; }
2%        { opacity: 0.6; text-shadow: 0 0 8px rgba(217,78,0,0.9); }
4%        { opacity: 1; text-shadow: 0 0 4px rgba(217,78,0,0.6); }
6%        { opacity: 0.85; }
8%        { opacity: 1; text-shadow: none; }
```

### `@keyframes nerv-scan`
Applied to `.card::after` on hover, sweeps orange line top→bottom.

```
0%   { top: 0; opacity: 0.9; }
100% { top: calc(100% - 2px); opacity: 0; }
```
Duration: 0.25s, `steps(15, end)`, `forwards`. Faster than NieR (0.4s) for more aggressive feel.

## Card Design

### Shape
`border-radius: 0` — sharp corners, no chamfer. Pure NERV terminal aesthetic.

### `::before` — Corner targeting brackets
Four L-shaped brackets at card corners via multi-layer `background` gradients (same technique as Cyberpunk/NieR corner brackets). Color: `rgba(217,78,0,0.9)`. `opacity: 0` at rest → `opacity: 1` on hover. `transition: opacity 120ms steps(3, end)`.

### `::after` — Scan line
2px absolute orange line, `position: absolute`, `top: 0`, `left: 0`, `right: 0`, `height: 2px`. `opacity: 0` at rest → triggers `nerv-scan` animation on hover.

### `::after` — ACCESSING label
A second pseudo-element approach is not possible (only `::before` and `::after` exist). The `[ ACCESSING ]` text is rendered via the `::after` content property when not in scan state, or overlaid as a `content: "[ ACCESSING ]"` on a different element. 

**Revised approach:** Use `::after` exclusively for the scan line. The `[ ACCESSING ]` text effect is achieved via `.card h2` color transition on hover — h2 turns `#ff8c1a` (bright orange) with a `content`-free indicator. This keeps the implementation clean.

### Dark mode card
```
background:  rgba(5,5,5,0.95)
border:      1px solid rgba(217,78,0,0.3)
box-shadow:  0 0 10px rgba(217,78,0,0.08), 0 8px 24px rgba(0,0,0,0.7)
```
Hover: border → `rgba(217,78,0,0.8)`, glow → `0 0 20px rgba(217,78,0,0.2)`, h2 → `#ff8c1a`.

### Transition
All card transitions use `steps(3, end)` or `steps(2, end)` — no smooth easing.

## Controls (Buttons / Dropdown)

- `border-radius: 0` — no rounding
- `border-width: 1px`
- `font-weight: 600`, `letter-spacing: 0.12em`, `text-transform: uppercase`
- `transition: all 80ms steps(2, end)`
- Hover: background → `#d94e00`, text → `#050505` (inverted, dark text on orange)

## i18n Labels

Add `"eva"` key to all 11 language entries in `i18n.js`:

```
zh-Hans:  "新世纪福音战士"
zh-Hant:  "新世紀福音戰士"
en:       "Evangelion"
ja:       "エヴァンゲリオン"
ko:       "에반게리온"
wenyan:   "福音战士"
mars:     "福↗音★战士"
garbled:  "▦◼§ç"
bin:      "01000101"
meow:     "喵喵喵喵"
emoji:    "🔶"
```

## Files to Modify

1. `style.css` — add theme CSS (after nier-automata block, before reduced-motion block)
2. `theme.js` — add `"eva"` to `DESIGN_THEMES` and `FORCED_DARK_DESIGN_THEMES`
3. `i18n.js` — add labels for all language variants
4. `index.html` — add `<li role="option" data-value="eva">` to dropdown

## Not in scope

- No new font imports
- No SEELE variant (single NERV aesthetic)
- No light mode
- No changes to existing themes
