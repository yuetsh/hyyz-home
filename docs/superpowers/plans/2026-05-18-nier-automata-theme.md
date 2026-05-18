# NieR: Automata Theme Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a `nier-automata` design theme supporting both dark (combat HUD) and light (archive) modes with scanline textures, glitch title animation, chamfered-rectangle cards with corner targeting brackets and scan-line sweep on hover.

**Architecture:** CSS-only theme using the existing CSS-variable + `data-design-theme` attribute pattern. Three files touched: `theme.js` (registration), `i18n.js` (labels), `style.css` (CSS variables + component overrides + keyframes).

**Tech Stack:** Vanilla CSS, no new dependencies.

---

### Task 1: Register theme in theme.js

**Files:**
- Modify: `theme.js`

- [ ] **Step 1: Add `"nier-automata"` to `DESIGN_THEMES`**

In `theme.js`, the array currently ends with `"persona-5"`. Add the new entry:

```js
const DESIGN_THEMES = [
  "fluent",
  "material-you",
  "terminal",
  "cyberpunk",
  "nord",
  "animal-crossing",
  "minecraft",
  "persona-5",
  "nier-automata",
]
```

Do NOT add it to `FORCED_DARK_DESIGN_THEMES` — this theme supports both light and dark modes.

- [ ] **Step 2: Verify dev server picks it up**

Run `npm start`, open the browser, open the theme picker dropdown. Confirm `"nier-automata"` appears as an option (label will show the raw key until Task 2 is done).

- [ ] **Step 3: Commit**

```bash
git add theme.js
git commit -m "feat: register nier-automata design theme"
```

---

### Task 2: Add i18n labels in i18n.js

**Files:**
- Modify: `i18n.js`

`DESIGN_THEME_LABELS` has 11 language keys. Add `"nier-automata"` to each one. The existing pattern ends every object with `"persona-5": "..."` — add the new entry immediately after.

- [ ] **Step 1: Add to `zh-Hans`**

```js
"zh-Hans": {
  // ...existing entries...
  "persona-5": "女神异闻录 5",
  "nier-automata": "尼尔：机械纪元",
},
```

- [ ] **Step 2: Add to `zh-Hant`**

```js
"zh-Hant": {
  // ...existing entries...
  "persona-5": "女神異聞錄 5",
  "nier-automata": "尼爾：機械紀元",
},
```

- [ ] **Step 3: Add to `en`**

```js
en: {
  // ...existing entries...
  "persona-5": "Persona 5",
  "nier-automata": "NieR: Automata",
},
```

- [ ] **Step 4: Add to `ja`**

```js
ja: {
  // ...existing entries...
  "persona-5": "ペルソナ5",
  "nier-automata": "ニーア オートマタ",
},
```

- [ ] **Step 5: Add to `ko`**

```js
ko: {
  // ...existing entries...
  "persona-5": "페르소나 5",
  "nier-automata": "니어: 오토마타",
},
```

- [ ] **Step 6: Add to `wenyan`**

```js
wenyan: {
  // ...existing entries...
  "persona-5": "异闻录五",
  "nier-automata": "机械纪元",
},
```

- [ ] **Step 7: Add to `mars`**

```js
mars: {
  // ...existing entries...
  "persona-5": "女↘神★异闻5",
  "nier-automata": "机↗械★纪元",
},
```

- [ ] **Step 8: Add to `garbled`**

```js
garbled: {
  // ...existing entries...
  "persona-5": "▦¥◼ç5",
  "nier-automata": "▦¥◼ç",
},
```

- [ ] **Step 9: Add to `bin`**

```js
bin: {
  // ...existing entries...
  "persona-5": "01010101",
  "nier-automata": "01001110",
},
```

- [ ] **Step 10: Add to `meow`**

```js
meow: {
  // ...existing entries...
  "persona-5": "喵喵喵喵喵",
  "nier-automata": "喵喵喵喵",
},
```

- [ ] **Step 11: Add to `emoji`**

```js
emoji: {
  // ...existing entries...
  "persona-5": "🎭",
  "nier-automata": "🤖",
},
```

- [ ] **Step 12: Verify in browser**

With dev server running, switch to `nier-automata` theme and cycle through languages. The dropdown label should show the correct name in each language.

- [ ] **Step 13: Commit**

```bash
git add i18n.js
git commit -m "feat: add nier-automata i18n labels for all language variants"
```

---

### Task 3: Add keyframe animations to style.css

**Files:**
- Modify: `style.css` — insert after line 692 (end of `@keyframes cyberpunk-corner-pulse {}`)

The insertion point is directly after the closing `}` of `cyberpunk-corner-pulse` at line 692, before the blank line that follows.

- [ ] **Step 1: Insert `@keyframes nier-glitch`**

Add immediately after line 692:

```css
@keyframes nier-glitch {
  0%,
  86%,
  100% {
    transform: none;
    clip-path: inset(0 0 0 0);
    text-shadow: none;
  }
  87% {
    transform: translateX(3px);
    clip-path: inset(15% 0 70% 0);
    text-shadow:
      -2px 0 rgba(255, 0, 60, 0.8),
      2px 0 rgba(0, 180, 255, 0.8);
  }
  89% {
    transform: translateX(-2px);
    clip-path: inset(60% 0 10% 0);
    text-shadow:
      2px 0 rgba(255, 0, 60, 0.6),
      -1px 0 rgba(0, 180, 255, 0.6);
  }
  91% {
    transform: translateX(1px);
    clip-path: inset(35% 0 45% 0);
    text-shadow: -1px 0 rgba(255, 0, 60, 0.4);
  }
  93% {
    transform: none;
    clip-path: inset(0 0 0 0);
    text-shadow: none;
  }
}

@keyframes nier-scan {
  0% {
    top: 0;
    opacity: 0.9;
  }
  100% {
    top: calc(100% - 2px);
    opacity: 0;
  }
}
```

- [ ] **Step 2: Commit**

```bash
git add style.css
git commit -m "feat: add nier-glitch and nier-scan keyframe animations"
```

---

### Task 4: Add dark mode CSS (variables + all components)

**Files:**
- Modify: `style.css` — insert after the closing `}` of the persona-5 `@media (prefers-reduced-motion: reduce)` block (the one containing `.card`, `.design-theme-button`, `.theme-toggle` for `data-design-theme="persona-5"`), before the universal `html[data-theme][data-design-theme] .theme-toggle:disabled` ruleset

- [ ] **Step 1: Insert dark mode CSS**

Add the following block after the closing `}` of the persona-5 reduced-motion media query (after line 2408):

```css
/* ─── NieR: Automata — dark (combat HUD) ─── */

html[data-theme="dark"][data-design-theme="nier-automata"] {
  color-scheme: dark;

  --accent: #c8a96e;
  --accent-rgb: 200, 169, 110;
  --accent-2: #ffffff;
  --accent-3: #e8dcc8;
  --accent-secondary-rgb: 255, 255, 255;

  --page-gradient: #080806;
  --page-texture:
    repeating-linear-gradient(
      0deg,
      transparent 0px 2px,
      rgba(0, 0, 0, 0.12) 2px 3px
    ),
    repeating-linear-gradient(
      90deg,
      transparent 0px 3px,
      rgba(200, 169, 110, 0.018) 3px 4px
    );
  --title-gradient: linear-gradient(90deg, #c8a96e 0%, #ffffff 50%, #c8a96e 100%);

  --control-bg: rgba(8, 8, 6, 0.92);
  --control-border: rgba(200, 169, 110, 0.5);
  --control-inset: rgba(200, 169, 110, 0.06);
  --control-fg: #e8dcc8;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .title {
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
  animation: nier-glitch 6s steps(1, end) infinite;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .design-theme-button,
html[data-theme="dark"][data-design-theme="nier-automata"] .theme-toggle {
  border-radius: 0;
  border-width: 1px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  transition: all 80ms steps(2, end);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .design-theme-button:hover,
html[data-theme="dark"][data-design-theme="nier-automata"] .theme-toggle:hover {
  background: var(--accent);
  border-color: var(--accent);
  color: #080806;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .design-theme-list {
  border-radius: 0;
  border: 1px solid var(--control-border);
  background: var(--control-bg);
}

html[data-theme="dark"][data-design-theme="nier-automata"]
  .design-theme-list
  [role="option"] {
  border-radius: 0;
  font-weight: 600;
  letter-spacing: 0.06em;
  transition: all 60ms steps(2, end);
}

html[data-theme="dark"][data-design-theme="nier-automata"]
  .design-theme-list
  [role="option"]:hover,
html[data-theme="dark"][data-design-theme="nier-automata"]
  .design-theme-list
  [role="option"][aria-selected="true"] {
  background: var(--accent);
  color: #080806;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card {
  clip-path: polygon(
    14px 0%,
    calc(100% - 14px) 0%,
    100% 14px,
    100% calc(100% - 14px),
    calc(100% - 14px) 100%,
    14px 100%,
    0% calc(100% - 14px),
    0% 14px
  );
  background: rgba(8, 8, 6, 0.92);
  border: 1px solid rgba(200, 169, 110, 0.35);
  border-radius: 0;
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
  box-shadow:
    0 0 12px rgba(200, 169, 110, 0.08),
    0 8px 24px rgba(0, 0, 0, 0.6);
  transition: all 120ms steps(3, end);
  position: relative;
  overflow: hidden;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(var(--accent), var(--accent)) top left / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) top left / 1px 12px no-repeat,
    linear-gradient(var(--accent), var(--accent)) top right / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) top right / 1px 12px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom left / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom left / 1px 12px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom right / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom right / 1px 12px no-repeat;
  opacity: 0;
  pointer-events: none;
  z-index: 1;
  transition: opacity 150ms steps(3, end);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: rgba(200, 169, 110, 0.9);
  pointer-events: none;
  opacity: 0;
  z-index: 2;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card h2 {
  color: #e8dcc8;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card p {
  color: rgba(232, 220, 200, 0.65);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card:hover,
html[data-theme="dark"][data-design-theme="nier-automata"] .card:focus {
  border-color: rgba(200, 169, 110, 0.85);
  box-shadow:
    0 0 20px rgba(200, 169, 110, 0.18),
    0 12px 32px rgba(0, 0, 0, 0.7);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card:hover::before,
html[data-theme="dark"][data-design-theme="nier-automata"] .card:focus::before {
  opacity: 0.9;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card:hover::after,
html[data-theme="dark"][data-design-theme="nier-automata"] .card:focus::after {
  animation: nier-scan 0.4s steps(20, end) forwards;
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card:hover h2,
html[data-theme="dark"][data-design-theme="nier-automata"] .card:focus h2 {
  color: var(--accent);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .card:hover p,
html[data-theme="dark"][data-design-theme="nier-automata"] .card:focus p {
  color: rgba(232, 220, 200, 0.85);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .beian a {
  color: rgba(232, 220, 200, 0.5);
}

html[data-theme="dark"][data-design-theme="nier-automata"] .beian a:hover {
  color: var(--accent);
}

@media (prefers-reduced-motion: reduce) {
  html[data-theme="dark"][data-design-theme="nier-automata"] .title {
    animation: none !important;
  }
  html[data-theme="dark"][data-design-theme="nier-automata"] .card,
  html[data-theme="dark"][data-design-theme="nier-automata"] .design-theme-button,
  html[data-theme="dark"][data-design-theme="nier-automata"] .theme-toggle {
    transition-duration: 0.01ms !important;
  }
  html[data-theme="dark"][data-design-theme="nier-automata"] .card::after {
    animation: none !important;
  }
}
```

- [ ] **Step 2: Verify dark mode visually**

With dev server running (`npm start`), switch to `nier-automata` theme in dark mode. Check:
- Background has horizontal scanlines (subtle, not harsh)
- Title is cream/amber, glitches every ~6s with RGB channel split
- Buttons are rectangular with amber border; hover inverts to amber bg + dark text
- Cards have chamfered corners, amber border glow; hover shows corner brackets + scan line sweep

- [ ] **Step 3: Commit**

```bash
git add style.css
git commit -m "feat: add nier-automata dark mode CSS (HUD theme)"
```

---

### Task 5: Add light mode CSS (variables + all components)

**Files:**
- Modify: `style.css` — append after the dark mode reduced-motion block added in Task 4

- [ ] **Step 1: Insert light mode CSS**

Add directly after the dark mode `@media (prefers-reduced-motion)` block:

```css
/* ─── NieR: Automata — light (archive) ─── */

html[data-theme="light"][data-design-theme="nier-automata"] {
  color-scheme: light;

  --accent: #8b6914;
  --accent-rgb: 139, 105, 20;
  --accent-2: #2a1f0e;
  --accent-3: #4a3520;
  --accent-secondary-rgb: 42, 31, 14;

  --page-gradient: #ede8df;
  --page-texture:
    repeating-linear-gradient(
      90deg,
      transparent 0px 3px,
      rgba(42, 31, 14, 0.03) 3px 4px
    ),
    repeating-linear-gradient(
      0deg,
      transparent 0px 4px,
      rgba(42, 31, 14, 0.025) 4px 5px
    );
  --title-gradient: linear-gradient(90deg, #8b6914 0%, #2a1f0e 50%, #8b6914 100%);

  --control-bg: rgba(237, 232, 223, 0.95);
  --control-border: rgba(139, 105, 20, 0.45);
  --control-inset: rgba(139, 105, 20, 0.06);
  --control-fg: #2a1f0e;
}

html[data-theme="light"][data-design-theme="nier-automata"] .title {
  font-weight: 700;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

html[data-theme="light"][data-design-theme="nier-automata"] .design-theme-button,
html[data-theme="light"][data-design-theme="nier-automata"] .theme-toggle {
  border-radius: 0;
  border-width: 1px;
  font-weight: 600;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  transition: all 80ms steps(2, end);
}

html[data-theme="light"][data-design-theme="nier-automata"] .design-theme-button:hover,
html[data-theme="light"][data-design-theme="nier-automata"] .theme-toggle:hover {
  background: var(--accent);
  border-color: var(--accent);
  color: #ede8df;
}

html[data-theme="light"][data-design-theme="nier-automata"] .design-theme-list {
  border-radius: 0;
  border: 1px solid var(--control-border);
  background: var(--control-bg);
}

html[data-theme="light"][data-design-theme="nier-automata"]
  .design-theme-list
  [role="option"] {
  border-radius: 0;
  font-weight: 600;
  letter-spacing: 0.06em;
  transition: all 60ms steps(2, end);
}

html[data-theme="light"][data-design-theme="nier-automata"]
  .design-theme-list
  [role="option"]:hover,
html[data-theme="light"][data-design-theme="nier-automata"]
  .design-theme-list
  [role="option"][aria-selected="true"] {
  background: var(--accent);
  color: #ede8df;
}

html[data-theme="light"][data-design-theme="nier-automata"] .card {
  clip-path: polygon(
    14px 0%,
    calc(100% - 14px) 0%,
    100% 14px,
    100% calc(100% - 14px),
    calc(100% - 14px) 100%,
    14px 100%,
    0% calc(100% - 14px),
    0% 14px
  );
  background: rgba(237, 232, 223, 0.95);
  border: 1px solid rgba(139, 105, 20, 0.3);
  border-radius: 0;
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
  box-shadow: 0 4px 16px rgba(42, 31, 14, 0.1);
  transition: all 120ms steps(3, end);
  position: relative;
  overflow: hidden;
}

html[data-theme="light"][data-design-theme="nier-automata"] .card::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(var(--accent), var(--accent)) top left / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) top left / 1px 12px no-repeat,
    linear-gradient(var(--accent), var(--accent)) top right / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) top right / 1px 12px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom left / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom left / 1px 12px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom right / 12px 1px no-repeat,
    linear-gradient(var(--accent), var(--accent)) bottom right / 1px 12px no-repeat;
  opacity: 0;
  pointer-events: none;
  z-index: 1;
  transition: opacity 150ms steps(3, end);
}

html[data-theme="light"][data-design-theme="nier-automata"] .card::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: rgba(139, 105, 20, 0.8);
  pointer-events: none;
  opacity: 0;
  z-index: 2;
}

html[data-theme="light"][data-design-theme="nier-automata"] .card h2 {
  color: #2a1f0e;
  font-weight: 700;
  letter-spacing: 0.04em;
  text-transform: uppercase;
}

html[data-theme="light"][data-design-theme="nier-automata"] .card p {
  color: rgba(42, 31, 14, 0.65);
}

html[data-theme="light"][data-design-theme="nier-automata"] .card:hover,
html[data-theme="light"][data-design-theme="nier-automata"] .card:focus {
  border-color: rgba(139, 105, 20, 0.7);
  box-shadow:
    0 0 12px rgba(139, 105, 20, 0.12),
    0 8px 24px rgba(42, 31, 14, 0.15);
}

html[data-theme="light"][data-design-theme="nier-automata"] .card:hover::before,
html[data-theme="light"][data-design-theme="nier-automata"] .card:focus::before {
  opacity: 0.8;
}

html[data-theme="light"][data-design-theme="nier-automata"] .card:hover::after,
html[data-theme="light"][data-design-theme="nier-automata"] .card:focus::after {
  animation: nier-scan 0.4s steps(20, end) forwards;
}

html[data-theme="light"][data-design-theme="nier-automata"] .card:hover h2,
html[data-theme="light"][data-design-theme="nier-automata"] .card:focus h2 {
  color: var(--accent);
}

html[data-theme="light"][data-design-theme="nier-automata"] .card:hover p,
html[data-theme="light"][data-design-theme="nier-automata"] .card:focus p {
  color: rgba(42, 31, 14, 0.85);
}

html[data-theme="light"][data-design-theme="nier-automata"] .beian a {
  color: rgba(42, 31, 14, 0.5);
}

html[data-theme="light"][data-design-theme="nier-automata"] .beian a:hover {
  color: var(--accent);
}

@media (prefers-reduced-motion: reduce) {
  html[data-theme="light"][data-design-theme="nier-automata"] .card,
  html[data-theme="light"][data-design-theme="nier-automata"] .design-theme-button,
  html[data-theme="light"][data-design-theme="nier-automata"] .theme-toggle {
    transition-duration: 0.01ms !important;
  }
  html[data-theme="light"][data-design-theme="nier-automata"] .card::after {
    animation: none !important;
  }
}
```

- [ ] **Step 2: Verify light mode visually**

Switch to `nier-automata` + light mode. Check:
- Parchment background with subtle grid texture
- Title shows amber→dark-brown→amber gradient
- Cards are chamfered parchment-toned with brown border
- Hover shows corner brackets + scan line

- [ ] **Step 3: Toggle between light and dark**

Click the dark/light toggle while on `nier-automata` theme. Confirm the toggle is enabled (not disabled — this theme is NOT in `FORCED_DARK_DESIGN_THEMES`) and the page transitions correctly between HUD and archive aesthetics.

- [ ] **Step 4: Commit**

```bash
git add style.css
git commit -m "feat: add nier-automata light mode CSS (archive theme)"
```

---

### Task 6: Format and final check

**Files:**
- All three modified files

- [ ] **Step 1: Run Prettier**

```bash
npm run fmt
```

Expected: no errors. If Prettier reformats anything, review that the CSS logic is unchanged.

- [ ] **Step 2: Stage any fmt changes**

```bash
git add theme.js i18n.js style.css
git diff --cached --stat
```

- [ ] **Step 3: Final visual check**

With `npm start` running, verify:
1. Theme picker shows `"nier-automata"` in correct language for each language setting
2. Dark mode: scanlines visible, title glitches ~every 6s, card hover shows brackets + scan
3. Light mode: parchment bg, title gradient, card hover works
4. Toggle between light/dark while on nier-automata — works without forcing dark
5. Switch to another theme (e.g. Fluent) and back — no style leakage

- [ ] **Step 4: Commit**

```bash
git commit -m "style: format nier-automata theme files with Prettier"
```

(Skip this commit if `npm run fmt` produced no changes.)
