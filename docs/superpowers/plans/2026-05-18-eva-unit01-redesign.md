# EVA Unit-01 Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the existing `eva` theme CSS with an aggressive EVA Unit-01 visual style using deep purple armor panels, neon green HUD signals, and orange warning accents.

**Architecture:** This is a CSS-only redesign of the existing `eva` theme. The theme is already registered, localized, listed in the dropdown, and forced dark in JavaScript, so implementation should only touch `style.css`.

**Tech Stack:** Static Vite site, plain HTML/CSS/JavaScript, CSS custom properties, CSS pseudo-elements, `clip-path`, media queries.

---

## File Structure

- Modify: `style.css`
  - Replace the existing `@keyframes nerv-flicker` and `@keyframes nerv-scan` animations with Unit-01-specific glitch and scan animations.
  - Replace the current `html[data-design-theme="eva"]` variable block.
  - Replace EVA title, controls, dropdown, card, footer, reduced-motion, and responsive rules.
- Do not modify: `theme.js`, `i18n.js`, `index.html`, `render.js`, `data.js`.

## Task 1: Replace EVA Animation Keyframes

**Files:**
- Modify: `style.css:739-774`

- [ ] **Step 1: Inspect current EVA animation names**

Run:

```bash
rtk rg -n "@keyframes nerv|nerv-flicker|nerv-scan" style.css
```

Expected: Current keyframes and EVA usage are visible.

- [ ] **Step 2: Replace current `nerv-*` keyframes with Unit-01 keyframes**

In `style.css`, replace the complete `@keyframes nerv-flicker` and `@keyframes nerv-scan` blocks with:

```css
@keyframes eva-unit01-glitch {
  0%,
  100% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
    text-shadow:
      4px 0 rgba(255, 122, 26, 0.9),
      -2px 0 rgba(91, 47, 154, 0.9),
      0 0 28px rgba(141, 214, 43, 0.36);
  }
  2% {
    opacity: 0.72;
    transform: translate3d(2px, 0, 0);
    text-shadow:
      -5px 0 rgba(255, 122, 26, 0.9),
      3px 0 rgba(141, 214, 43, 0.7),
      0 0 34px rgba(141, 214, 43, 0.5);
  }
  4% {
    opacity: 1;
    transform: translate3d(-1px, 0, 0);
  }
  6%,
  92% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
  94% {
    opacity: 0.82;
    transform: translate3d(1px, 0, 0);
  }
  96% {
    opacity: 1;
    transform: translate3d(0, 0, 0);
  }
}

@keyframes eva-unit01-scan {
  0% {
    top: 0;
    opacity: 0;
  }
  15% {
    opacity: 0.95;
  }
  100% {
    top: calc(100% - 2px);
    opacity: 0;
  }
}
```

- [ ] **Step 3: Verify old animation names are gone from keyframes**

Run:

```bash
rtk rg -n "@keyframes nerv" style.css
```

Expected: No output.

- [ ] **Step 4: Commit animation rename**

Run:

```bash
rtk git add style.css
rtk git commit -m "style: add unit-01 eva animations"
```

Expected: Commit succeeds.

## Task 2: Replace EVA Variables and Page Background

**Files:**
- Modify: `style.css:2936-2977`

- [ ] **Step 1: Replace the current EVA root block**

In `style.css`, replace the complete `html[data-design-theme="eva"] { ... }` block with:

```css
html[data-design-theme="eva"] {
  color-scheme: dark;

  --eva-bg: #07050b;
  --eva-panel: #10091c;
  --eva-panel-strong: #170d28;
  --eva-purple: #5b2f9a;
  --eva-purple-deep: #2a153f;
  --eva-green: #8dd62b;
  --eva-green-rgb: 141, 214, 43;
  --eva-orange: #ff7a1a;
  --eva-orange-rgb: 255, 122, 26;
  --eva-text: #f4efff;
  --eva-muted: rgba(244, 239, 255, 0.66);

  --accent: var(--eva-green);
  --accent-rgb: var(--eva-green-rgb);
  --accent-2: var(--eva-orange);
  --accent-3: var(--eva-text);
  --accent-secondary-rgb: var(--eva-orange-rgb);

  --page-gradient:
    linear-gradient(
      118deg,
      rgba(91, 47, 154, 0.95) 0%,
      rgba(91, 47, 154, 0.95) 24%,
      transparent 24.2%
    ),
    linear-gradient(
      118deg,
      transparent 33%,
      rgba(141, 214, 43, 0.86) 33.2%,
      rgba(141, 214, 43, 0.86) 37%,
      transparent 37.2%
    ),
    linear-gradient(
      302deg,
      transparent 0%,
      transparent 60%,
      rgba(255, 122, 26, 0.62) 60.2%,
      rgba(255, 122, 26, 0.62) 63%,
      transparent 63.2%
    ),
    radial-gradient(
      circle at 78% 24%,
      rgba(141, 214, 43, 0.24),
      transparent 30%
    ),
    var(--eva-bg);
  --page-texture:
    repeating-linear-gradient(
      0deg,
      transparent 0 8px,
      rgba(141, 214, 43, 0.08) 8px 9px
    ),
    repeating-linear-gradient(
      90deg,
      transparent 0 42px,
      rgba(255, 122, 26, 0.04) 42px 43px
    );
  --title-gradient: linear-gradient(
    90deg,
    var(--eva-green) 0%,
    #e9ffd1 45%,
    var(--eva-green) 100%
  );

  --control-bg: rgba(12, 7, 20, 0.94);
  --control-border: rgba(141, 214, 43, 0.58);
  --control-inset: rgba(255, 122, 26, 0.14);
  --control-fg: var(--eva-green);
}
```

- [ ] **Step 2: Add EVA body overlay rules after the root block**

Immediately after the root block, add:

```css
html[data-design-theme="eva"] body {
  color: var(--eva-text);
}

html[data-design-theme="eva"] body::before {
  opacity: 1;
}

html[data-design-theme="eva"] body::after {
  content: "";
  position: fixed;
  inset: 18px;
  border: 1px solid rgba(255, 122, 26, 0.28);
  box-shadow:
    inset 0 0 0 1px rgba(141, 214, 43, 0.08),
    0 0 34px rgba(141, 214, 43, 0.08);
  pointer-events: none;
  z-index: 0;
}
```

- [ ] **Step 3: Verify shared variables still exist**

Run:

```bash
rtk rg -n "--accent:|--page-gradient:|--control-bg:" style.css
```

Expected: The EVA block still defines shared variables used by global rules.

- [ ] **Step 4: Commit variable and background work**

Run:

```bash
rtk git add style.css
rtk git commit -m "style: redesign eva background as unit-01 armor"
```

Expected: Commit succeeds.

## Task 3: Replace EVA Title and Control Styles

**Files:**
- Modify: `style.css:2979-3022`

- [ ] **Step 1: Replace current EVA title, controls, and menu rules**

In `style.css`, replace the existing rules from `html[data-design-theme="eva"] .title` through the selected dropdown option rule with:

```css
html[data-design-theme="eva"] .title {
  max-width: min(920px, 100%);
  color: transparent;
  font-weight: 800;
  letter-spacing: 0.08em;
  text-transform: uppercase;
  text-shadow:
    4px 0 rgba(255, 122, 26, 0.9),
    -2px 0 rgba(91, 47, 154, 0.9),
    0 0 28px rgba(141, 214, 43, 0.36);
  animation: eva-unit01-glitch 7s steps(2, end) infinite;
}

html[data-design-theme="eva"] .design-theme-button,
html[data-design-theme="eva"] .theme-toggle {
  border-radius: 0;
  border-width: 1px;
  background:
    linear-gradient(90deg, rgba(255, 122, 26, 0.26) 0 5px, transparent 5px),
    var(--control-bg);
  box-shadow:
    0 0 16px rgba(141, 214, 43, 0.1),
    inset 0 0 0 1px rgba(255, 122, 26, 0.08);
  color: var(--control-fg);
  font-weight: 800;
  letter-spacing: 0.12em;
  text-transform: uppercase;
  transition:
    background-color 90ms steps(2, end),
    border-color 90ms steps(2, end),
    color 90ms steps(2, end),
    box-shadow 90ms steps(2, end),
    transform 90ms steps(2, end);
}

html[data-design-theme="eva"] .design-theme-button {
  clip-path: polygon(0 0, calc(100% - 10px) 0, 100% 10px, 100% 100%, 10px 100%, 0 calc(100% - 10px));
}

html[data-design-theme="eva"] .theme-toggle {
  clip-path: polygon(0 0, calc(100% - 8px) 0, 100% 8px, 100% 100%, 8px 100%, 0 calc(100% - 8px));
}

html[data-design-theme="eva"] .design-theme-button:hover,
html[data-design-theme="eva"] .theme-toggle:hover,
html[data-design-theme="eva"] .design-theme-button:focus-visible,
html[data-design-theme="eva"] .theme-toggle:focus-visible {
  background:
    linear-gradient(90deg, var(--eva-orange) 0 5px, transparent 5px),
    rgba(141, 214, 43, 0.16);
  border-color: var(--eva-green);
  box-shadow:
    0 0 22px rgba(141, 214, 43, 0.22),
    inset 0 0 0 1px rgba(255, 122, 26, 0.28);
  color: var(--eva-text);
}

html[data-design-theme="eva"] .design-theme-button::after {
  color: var(--eva-orange);
}

html[data-design-theme="eva"] .design-theme-list {
  border-radius: 0;
  border: 1px solid var(--control-border);
  background: rgba(12, 7, 20, 0.98);
  box-shadow:
    0 14px 32px rgba(0, 0, 0, 0.55),
    0 0 20px rgba(141, 214, 43, 0.12);
  clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 12px, 100% 100%, 12px 100%, 0 calc(100% - 12px));
}

html[data-design-theme="eva"] .design-theme-list [role="option"] {
  border-radius: 0;
  color: var(--eva-muted);
  font-weight: 700;
  letter-spacing: 0.08em;
  transition:
    background-color 70ms steps(2, end),
    color 70ms steps(2, end);
}

html[data-design-theme="eva"] .design-theme-list [role="option"]:hover,
html[data-design-theme="eva"]
  .design-theme-list
  [role="option"][aria-selected="true"] {
  background:
    linear-gradient(90deg, var(--eva-orange) 0 5px, transparent 5px),
    rgba(141, 214, 43, 0.18);
  color: var(--eva-text);
}
```

- [ ] **Step 2: Verify new animation name is used**

Run:

```bash
rtk rg -n "eva-unit01-glitch|nerv-flicker" style.css
```

Expected: `eva-unit01-glitch` appears; `nerv-flicker` does not appear.

- [ ] **Step 3: Commit title and controls**

Run:

```bash
rtk git add style.css
rtk git commit -m "style: update eva title and controls for unit-01"
```

Expected: Commit succeeds.

## Task 4: Replace EVA Card and Footer Styles

**Files:**
- Modify: `style.css:3024-3119`

- [ ] **Step 1: Replace current EVA card and footer rules**

In `style.css`, replace the existing EVA card, hover, text, pin, and `.beian` rules with:

```css
html[data-design-theme="eva"] .card {
  background:
    linear-gradient(135deg, rgba(91, 47, 154, 0.28), transparent 58%),
    rgba(16, 9, 28, 0.92);
  border: 1px solid rgba(141, 214, 43, 0.46);
  border-radius: 0;
  backdrop-filter: none;
  -webkit-backdrop-filter: none;
  box-shadow:
    inset 5px 0 0 rgba(255, 122, 26, 0.86),
    0 0 18px rgba(141, 214, 43, 0.08),
    0 10px 28px rgba(0, 0, 0, 0.58);
  clip-path: polygon(0 0, calc(100% - 16px) 0, 100% 16px, 100% 100%, 12px 100%, 0 calc(100% - 12px));
  overflow: hidden;
  position: relative;
  transition:
    border-color 120ms steps(3, end),
    box-shadow 120ms steps(3, end),
    color 120ms steps(3, end),
    transform 120ms steps(3, end);
}

html[data-design-theme="eva"] .card.pin {
  background:
    linear-gradient(135deg, rgba(255, 122, 26, 0.18), transparent 58%),
    rgba(16, 9, 28, 0.95);
  border-color: rgba(255, 122, 26, 0.5);
}

html[data-design-theme="eva"] .card::before {
  content: "";
  position: absolute;
  inset: 0;
  background:
    linear-gradient(var(--eva-green), var(--eva-green)) top left / 22px 2px
      no-repeat,
    linear-gradient(var(--eva-green), var(--eva-green)) top left / 2px 22px
      no-repeat,
    linear-gradient(var(--eva-green), var(--eva-green)) top right / 22px 2px
      no-repeat,
    linear-gradient(var(--eva-green), var(--eva-green)) top right / 2px 22px
      no-repeat,
    linear-gradient(var(--eva-orange), var(--eva-orange)) bottom left / 22px
      2px no-repeat,
    linear-gradient(var(--eva-orange), var(--eva-orange)) bottom left / 2px
      22px no-repeat,
    linear-gradient(var(--eva-green), var(--eva-green)) bottom right / 22px
      2px no-repeat,
    linear-gradient(var(--eva-green), var(--eva-green)) bottom right / 2px
      22px no-repeat;
  opacity: 0.42;
  pointer-events: none;
  z-index: 1;
  transition: opacity 120ms steps(3, end);
}

html[data-design-theme="eva"] .card::after {
  content: "";
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 2px;
  background: linear-gradient(
    90deg,
    transparent,
    rgba(141, 214, 43, 0.95),
    rgba(255, 122, 26, 0.9),
    transparent
  );
  opacity: 0;
  pointer-events: none;
  z-index: 2;
}

html[data-design-theme="eva"] .card h2 {
  color: var(--eva-text);
  font-weight: 800;
  letter-spacing: 0.06em;
  text-transform: uppercase;
}

html[data-design-theme="eva"] .card p {
  color: var(--eva-muted);
}

html[data-design-theme="eva"] .card .title-icon img {
  filter:
    drop-shadow(0 0 6px rgba(141, 214, 43, 0.16))
    saturate(1.08);
}

html[data-design-theme="eva"] .card:hover,
html[data-design-theme="eva"] .card:focus {
  border-color: rgba(141, 214, 43, 0.85);
  box-shadow:
    inset 5px 0 0 var(--eva-orange),
    0 0 24px rgba(141, 214, 43, 0.2),
    0 12px 34px rgba(0, 0, 0, 0.68);
  color: var(--eva-green);
  transform: translateY(-2px);
}

html[data-design-theme="eva"] .card:hover::before,
html[data-design-theme="eva"] .card:focus::before {
  opacity: 1;
}

html[data-design-theme="eva"] .card:hover::after,
html[data-design-theme="eva"] .card:focus::after {
  animation: eva-unit01-scan 280ms steps(16, end) forwards;
}

html[data-design-theme="eva"] .card:hover h2,
html[data-design-theme="eva"] .card:focus h2 {
  color: var(--eva-green);
  text-shadow: 2px 0 rgba(255, 122, 26, 0.68);
}

html[data-design-theme="eva"] .card:hover p,
html[data-design-theme="eva"] .card:focus p {
  color: rgba(244, 239, 255, 0.86);
}

html[data-design-theme="eva"] .beian a {
  color: rgba(244, 239, 255, 0.5);
}

html[data-design-theme="eva"] .beian a:hover {
  color: var(--eva-green);
}
```

- [ ] **Step 2: Verify new scan animation name is used**

Run:

```bash
rtk rg -n "eva-unit01-scan|nerv-scan" style.css
```

Expected: `eva-unit01-scan` appears; `nerv-scan` does not appear.

- [ ] **Step 3: Commit card work**

Run:

```bash
rtk git add style.css
rtk git commit -m "style: rebuild eva cards as unit-01 sync panels"
```

Expected: Commit succeeds.

## Task 5: Replace EVA Reduced-Motion and Add Responsive Rules

**Files:**
- Modify: `style.css:3121-3133`

- [ ] **Step 1: Replace the current EVA reduced-motion block**

In `style.css`, replace the current EVA `@media (prefers-reduced-motion: reduce)` block with:

```css
@media (prefers-reduced-motion: reduce) {
  html[data-design-theme="eva"] .title {
    animation: none !important;
    transform: none !important;
  }
  html[data-design-theme="eva"] .card,
  html[data-design-theme="eva"] .card::before,
  html[data-design-theme="eva"] .design-theme-button,
  html[data-design-theme="eva"] .theme-toggle,
  html[data-design-theme="eva"] .design-theme-list [role="option"] {
    transition-duration: 0.01ms !important;
  }
  html[data-design-theme="eva"] .card::after {
    animation: none !important;
  }
}
```

- [ ] **Step 2: Add mobile-specific EVA rules immediately after the reduced-motion block**

Add:

```css
@media (max-width: 640px) {
  html[data-design-theme="eva"] {
    --page-gradient:
      linear-gradient(
        128deg,
        rgba(91, 47, 154, 0.78) 0%,
        rgba(91, 47, 154, 0.78) 22%,
        transparent 22.2%
      ),
      radial-gradient(
        circle at 84% 18%,
        rgba(141, 214, 43, 0.16),
        transparent 34%
      ),
      var(--eva-bg);
    --page-texture: repeating-linear-gradient(
      0deg,
      transparent 0 10px,
      rgba(141, 214, 43, 0.06) 10px 11px
    );
  }

  html[data-design-theme="eva"] body::after {
    inset: 10px;
  }

  html[data-design-theme="eva"] .title {
    font-size: 2rem;
    letter-spacing: 0.04em;
    text-shadow:
      2px 0 rgba(255, 122, 26, 0.75),
      -1px 0 rgba(91, 47, 154, 0.8),
      0 0 20px rgba(141, 214, 43, 0.28);
  }

  html[data-design-theme="eva"] .design-theme-button {
    min-width: 104px;
    max-width: 38vw;
    padding-left: 12px;
    padding-right: 28px;
    letter-spacing: 0.06em;
  }

  html[data-design-theme="eva"] .card {
    clip-path: polygon(0 0, calc(100% - 12px) 0, 100% 12px, 100% 100%, 10px 100%, 0 calc(100% - 10px));
  }
}
```

- [ ] **Step 3: Verify no old EVA animation names remain**

Run:

```bash
rtk rg -n "nerv-flicker|nerv-scan|@keyframes nerv" style.css
```

Expected: No output.

- [ ] **Step 4: Commit reduced-motion and responsive work**

Run:

```bash
rtk git add style.css
rtk git commit -m "style: tune eva motion and mobile layout"
```

Expected: Commit succeeds.

## Task 6: Format, Build, and Verify

**Files:**
- Modify after formatting if needed: `style.css`

- [ ] **Step 1: Format CSS**

Run:

```bash
rtk npm run fmt
```

Expected: Prettier completes and may reformat `style.css`.

- [ ] **Step 2: Build the static site**

Run:

```bash
rtk npm run build
```

Expected: Vite build succeeds and writes `dist`.

- [ ] **Step 3: Inspect working tree**

Run:

```bash
rtk git status --short
```

Expected: Only intentional files are modified. `dist` may be ignored. `.superpowers/brainstorm/...` may appear as untracked from brainstorming and should not be committed.

- [ ] **Step 4: Commit formatting changes if any**

If `style.css` changed during formatting, run:

```bash
rtk git add style.css
rtk git commit -m "style: format eva unit-01 redesign"
```

Expected: Commit succeeds. If there were no formatting changes, skip this commit.

- [ ] **Step 5: Manual browser verification**

Run a local server in the foreground:

```bash
rtk npm run start -- --host 127.0.0.1 --port 3000
```

Open the local URL shown by Vite and verify:

1. Select `Evangelion` from the design theme dropdown.
2. Page is forced dark and the dark/light toggle is disabled.
3. Theme reads as Unit-01: purple armor, neon green HUD, orange warning accents.
4. Card hover/focus shows HUD corners, scanline, green glow, and readable text.
5. Theme and language dropdowns match the Unit-01 visual system.
6. At 375px width, controls fit, title does not overlap controls, and card text remains readable.
7. With reduced motion enabled, title glitch and card scan animation stop.
8. Switch to another theme and back; EVA styles do not leak.

- [ ] **Step 6: Stop local server**

Stop the foreground Vite server by sending `Ctrl-C` in the terminal session where Step 5 is running.

- [ ] **Step 7: Final status check**

Run:

```bash
rtk git status --short
```

Expected: Only intentional source changes are tracked or staged. Do not add `.superpowers/brainstorm/...`.
