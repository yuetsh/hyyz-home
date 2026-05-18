# NieR: Automata Theme Design Spec

Date: 2026-05-18  
Status: Approved

## Overview

Add a `nier-automata` design theme to the existing theme system. Supports both dark and light modes — dark mode captures 2B's combat HUD aesthetic, light mode captures the in-game archive/data analysis aesthetic.

## Theme Registration

**theme.js changes:**
- Add `"nier-automata"` to `DESIGN_THEMES` array
- Do NOT add to `FORCED_DARK_DESIGN_THEMES` — both modes are supported
- Add i18n labels for all 11 language variants in `i18n.js`

## Color Palette

### Dark mode (战斗 HUD)
```
--page-gradient:    #080806          极深暖黑背景
--accent:           #c8a96e          琥珀金
--accent-rgb:       200, 169, 110
--accent-2:         #ffffff          纯白高光
--accent-3:         #e8dcc8          奶油前景色
--title-gradient:   #c8a96e → #ffffff → #c8a96e (金-白-金)
--control-bg:       rgba(8,8,6,0.92)
--control-border:   rgba(200,169,110,0.5)
--control-fg:       #e8dcc8
```

Background texture (two layers):
1. 水平扫描线：`repeating-linear-gradient(0deg, transparent 0px 2px, rgba(0,0,0,0.12) 2px 3px)`
2. 极淡点阵噪点：`repeating-linear-gradient(90deg, transparent 0px 3px, rgba(200,169,110,0.018) 3px 4px)`

### Light mode (档案库)
```
--page-gradient:    #ede8df          羊皮纸底
--accent:           #8b6914          深琥珀（高对比）
--accent-rgb:       139, 105, 20
--accent-2:         #2a1f0e          深棕
--accent-3:         #4a3520          中棕前景
--title-gradient:   #8b6914 → #2a1f0e → #8b6914
--control-bg:       rgba(237,232,223,0.95)
--control-border:   rgba(139,105,20,0.45)
--control-fg:       #2a1f0e
```

Background texture (two layers):
1. 极淡竖纹：`repeating-linear-gradient(90deg, transparent 0px 3px, rgba(42,31,14,0.03) 3px 4px)`
2. 极淡水平线：`repeating-linear-gradient(0deg, transparent 0px 4px, rgba(42,31,14,0.025) 4px 5px)`

## Animations

### `@keyframes nier-glitch`
Applied to `.title`, `animation: nier-glitch 5s infinite`.

```
0%, 88%, 100% { transform: none; text-shadow: none; }
90%  { transform: translateX(3px); text-shadow: -2px 0 rgba(255,0,60,0.7), 2px 0 rgba(0,180,255,0.7); }
92%  { transform: translateX(-2px); text-shadow: 2px 0 rgba(255,0,60,0.5), -1px 0 rgba(0,180,255,0.5); }
94%  { transform: none; text-shadow: none; }
```

### `@keyframes nier-scan`
Applied to `.card::after` on hover, sweeps a 1px amber line top→bottom.

```
0%   { top: 0%; opacity: 1; }
100% { top: 100%; opacity: 0; }
```
Duration: 0.4s, `steps(20, end)`, `forwards`.

### `@keyframes nier-lock`
Applied to `.card::before` (corner brackets) on hover via transition, not keyframe — use `opacity` + `transform` transition with `steps(3, end)`.

## Card Design

### Shape
```css
clip-path: polygon(
  14px 0%, calc(100% - 14px) 0%,
  100% 14px, 100% calc(100% - 14px),
  calc(100% - 14px) 100%, 14px 100%,
  0% calc(100% - 14px), 0% 14px
);
```

### `::before` — Corner targeting brackets
Four L-shaped brackets at card corners, drawn via multi-layer `background` gradients (same technique as Cyberpunk theme's corner brackets). Transparent at rest, amber/brown at hover, transitioning with `steps(3, end)`.

### `::after` — Scan line
1px absolute line, positioned `top: 0`, `left: 0`, `right: 0`, `height: 1px`. Triggered by hover, runs `nier-scan` once.

### Dark mode card
```
background:  rgba(8,8,6,0.92)
border:      1px solid rgba(200,169,110,0.35)
box-shadow:  0 0 12px rgba(200,169,110,0.12), 0 8px 24px rgba(0,0,0,0.6)
```
Hover: border brightens to `rgba(200,169,110,0.85)`, glow intensifies, h2 turns `#c8a96e`.

### Light mode card
```
background:  rgba(237,232,223,0.95)
border:      1px solid rgba(139,105,20,0.3)
box-shadow:  0 4px 16px rgba(42,31,14,0.12)
```
Hover: border darkens, h2 turns `#8b6914`.

### Transition
All card transitions use `steps(3, end)` or `steps(2, end)` — no smooth easing, mechanical digital feel.

## Controls (Buttons / Dropdown)

- `border-radius: 0` — no rounding, sharp rectangular
- `border-width: 1px`
- `font-weight: 600`, `letter-spacing: 0.08em`, `text-transform: uppercase`
- `transition: all 80ms steps(2, end)`
- Hover: background → accent color, text → dark (inverted)
- No skew (unlike Persona 5)

## i18n Labels

Add `"nier-automata"` key to all 11 language entries in `i18n.js`:
```
zh-cn:    "尼尔：机械纪元"
zh-tw:    "尼爾：機械紀元"
en:       "NieR: Automata"
ja:       "ニーア オートマタ"
ko:       "니어: 오토마타"
wenyan:   "机械纪元"
mars:     "机↗械★纪元"
garbled:  "▦¥◼ç"
binary:   "01001110"
meow:     "喵喵喵喵喵"
emoji:    "🤖"
```

## Files to Modify

1. `style.css` — add theme CSS (after persona-5 block, before reduced-motion block)
2. `theme.js` — add `"nier-automata"` to `DESIGN_THEMES`
3. `i18n.js` — add labels for all language variants

## Not in scope

- No new font imports
- No changes to existing themes
- No changes to HTML structure
