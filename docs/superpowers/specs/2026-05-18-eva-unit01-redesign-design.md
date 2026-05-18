# EVA Unit-01 Theme Redesign Spec

Date: 2026-05-18
Status: Approved

## Goal

Redesign the existing `eva` theme from a black/orange NERV command terminal into an aggressive EVA Unit-01 interface. The theme should read as Unit-01 immediately through deep purple armor shapes, neon green HUD signals, and orange warning accents while preserving the current learning portal structure.

The redesign replaces the visual language of the current `eva` CSS block. It does not add a new theme key.

## Scope

In scope:

- Replace the current `html[data-design-theme="eva"]` CSS variables and component overrides in `style.css`.
- Keep `eva` as a forced dark design theme.
- Keep existing HTML, rendering, routing, data, and i18n structure unchanged.
- Preserve accessibility basics: focus states, readable text contrast, and `prefers-reduced-motion` support.

Out of scope:

- No copyrighted EVA character or mecha images.
- No external font import.
- No new JavaScript behavior.
- No changes to other design themes.
- No light-mode variant.

## Visual Direction

The theme should feel like an EVA Unit-01 sync monitor rather than a generic terminal.

Primary visual ingredients:

- Deep purple armor surfaces as the dominant background and panel color.
- Neon green as the main signal color for title, hover, focus, and scan details.
- Orange as a warning color for left-side card rails, small labels, and alert borders.
- Black-violet base layer to keep contrast high.
- Aggressive angled panel geometry using `clip-path` and layered gradients.
- HUD grid and scanline texture in the background.

Recommended palette:

```css
--eva-bg: #07050b;
--eva-panel: #10091c;
--eva-purple: #5b2f9a;
--eva-purple-deep: #2a153f;
--eva-green: #8dd62b;
--eva-green-rgb: 141, 214, 43;
--eva-orange: #ff7a1a;
--eva-orange-rgb: 255, 122, 26;
--eva-text: #f4efff;
--eva-muted: rgba(244, 239, 255, 0.66);
```

Map shared variables so existing component rules continue to work where possible:

```css
--accent: var(--eva-green);
--accent-rgb: var(--eva-green-rgb);
--accent-2: var(--eva-orange);
--accent-3: var(--eva-text);
--accent-secondary-rgb: var(--eva-orange-rgb);
```

## Page Background

Use a dark base with multiple CSS background layers:

- Large diagonal purple armor block from the upper left.
- Thin neon green diagonal slash crossing the viewport.
- Orange warning slash from lower right.
- Soft radial green glow near the upper right.
- Subtle horizontal scanline layer.
- Subtle vertical grid layer.

The background must remain decorative and should not reduce readability behind cards. Use pseudo-elements for stronger geometry only if needed; keep them `pointer-events: none` and behind content.

## Title

The `.title` should become a major Unit-01 identity element:

- Uppercase treatment where language allows, while still displaying localized text.
- Heavy weight, wider tracking, neon green fill.
- Orange and purple offset shadows for a controlled glitch effect.
- Short mechanical flicker/glitch animation, less than once every few seconds.

The title animation must be disabled under `prefers-reduced-motion: reduce`.

## Cards

Cards should look like aggressive sync panels:

- Dark violet panel background.
- Neon green border.
- Orange inset rail on the left.
- Angled shape with `clip-path`, with stable sizing so hover does not shift layout.
- HUD corner marks via `::before`.
- Fast scanline sweep via `::after` on hover/focus.
- Hover/focus increases green glow and shifts title text to green or orange.

Cards must keep current content structure:

- Icons remain visible.
- `h2`, description, and URL line remain readable.
- `.pin.card` receives the same visual system with slightly stronger orange emphasis.

## Controls

Theme selector, language selector, and disabled dark toggle should match the Unit-01 HUD:

- Rectangular or angled dark panels.
- Neon green border.
- Orange left rail or underline.
- Uppercase, compact text.
- `steps()` transitions for mechanical interaction.
- Hover/focus inverts to green or orange without hiding the button label.

The dark/light toggle remains disabled for `eva` because the theme is forced dark.

## Motion

Use stronger motion than the current EVA theme, but keep it brief:

- Title glitch/flicker: infrequent, sharp, `steps()`.
- Card scanline: fast sweep, around 240-320ms.
- Hover transitions: mechanical `steps(2, end)` or `steps(3, end)`.
- No continuous large movement in the background.

Reduced motion behavior:

- Disable title animation.
- Disable scanline animation.
- Reduce transitions to near-instant.

## Responsive Behavior

Desktop:

- Allow stronger diagonal armor geometry and glow.
- Cards retain their existing flex layout and max width.

Mobile:

- Reduce background density and glow intensity.
- Avoid large decorative pseudo-elements covering the title or controls.
- Keep controls usable within the fixed top-right layout.
- Ensure long localized labels wrap or fit without overflow.

## Files

Expected implementation file:

- `style.css`

No expected changes:

- `theme.js`
- `i18n.js`
- `index.html`
- `render.js`
- `data.js`

## Verification

Manual checks:

1. Select `Evangelion` from the design theme dropdown.
2. Confirm the page is forced dark and the dark/light toggle is disabled.
3. Confirm the new visual identity reads as Unit-01: purple armor, neon green HUD, orange warning accents.
4. Hover and focus cards: scanline, corner HUD marks, and text color changes should be visible.
5. Open dropdowns: controls and menu items should match the Unit-01 style.
6. Test mobile width around 375px: no text overlap, controls remain usable, cards remain readable.
7. Enable reduced motion: title flicker and card scan animation should stop.
8. Switch to another theme and back: styles should not leak into other themes.

Automated checks:

- Run the project formatter if CSS formatting changes are substantial.
- Run `npm run build` to verify Vite can compile the static site.
