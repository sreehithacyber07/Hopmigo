# Design system

How Hopmigo looks, and how that look is implemented. The screenshots in the [README](../../README.md#product-showcase) show the result.

## Two themes

| | Autumn Moonlight (dark) | Morning Meadow (light) |
|---|---|---|
| Scene | A moonlit autumn valley with drifting leaves and distant houses | A morning meadow with grass, wildflowers and trees |
| Surfaces | Charcoal with a forest undertone | Warm cream with deep forest structure |
| Accent | Lime for primary actions | Lime for key moments, forest green for structure |

The theme follows the system setting until someone chooses one. It is applied by a script in the page head before anything is painted, so a dark-mode visitor never sees a light flash.

## Animated environments

- **SVG plus canvas.** Hills, trees, houses and the moon are SVG. Grass, foliage and leaves are drawn on canvas layers, which is cheaper than animating hundreds of DOM nodes.
- **GSAP timelines** drive both scenes. The opening animation does not use GSAP; it runs on a small custom clock.
- **Mounted once.** One scene instance lives beside the routes and is never remounted, so changing pages doesn’t restart it.
- **Paused when unseen.** The scene stops when the tab is hidden (`visibilitychange`) or the scene is scrolled off screen (`IntersectionObserver`).
- **Held still** under the system reduced-motion setting, under Data Saver, or when *Moving scenery* is off in Preferences.
- **Late start.** Decorative scenes start after the page has loaded and the browser is idle (`requestIdleCallback`), so they never delay the first screen.
- **Decorative only.** Scenes are hidden from assistive technology and carry no information.

## Translucent surfaces

Panels sit over the scenery as frosted glass (`backdrop-filter`). When the system asks for reduced transparency (`prefers-reduced-transparency`), those surfaces become opaque.

## Semantic tokens

Colour, spacing, radius, elevation and motion durations are CSS custom properties defined once per theme (`--surface`, `--text-muted`, `--accent`, and so on). Components use tokens, never raw colours, so both themes come from one set of components. Tailwind utilities sit on top of the same tokens.

## Typography

Geist is the only typeface, on one scale defined in a single place.

| Role | Size |
|---|---|
| Page title | 24–32 px (fluid) |
| Section heading | 17–20 px (fluid) |
| Row or card title | 16 px |
| Body, buttons, inputs | 15 px |
| Dense body | 14 px |
| Label | 13 px, semibold |
| Supporting text | 12 px |
| Overline | 11 px |

Display density (Comfortable, Cozy, Compact) changes only gaps and padding, never type size or target size.

## Responsive layout

| Range | Layout |
|---|---|
| 320–479 px | Phone: one column, bottom navigation, sheets instead of side panels |
| 480–639 px | Large phone: wider rows, same navigation |
| 640–1023 px | Tablet: two-column rows where content allows, bottom navigation |
| 1024–1439 px | Laptop: sidebar, collapsible to an icon rail with tooltips |
| 1440–1919 px | Desktop: comfortable reading width |
| 1920 px and up | Content width capped so lines stay readable |

- **Container queries** size components by the space they have (journey rows, the journey overview, the trip form), so one component works in a sidebar, a sheet or a full page.
- **Safe areas.** `safe-area-inset` padding and dynamic viewport units keep controls clear of notches, home indicators and browser bars, including in landscape.
- **No overflow hacks.** Nothing is hidden with `overflow: hidden` to mask a layout bug; text reflows at 320 px (WCAG 1.4.10).

## Interaction

- **Touch targets** are at least 44 × 44 px; small switches extend their hit area with a pseudo-element.
- **Inputs are 16 px on phones**, so iOS never zooms the page on focus.
- **Hover only where it exists.** Hover styles are gated behind `(hover: hover)`, so a tap on a phone never leaves a button stuck in its hover state.
- **Visible focus** on every control, in both themes.
- **Motion** uses shared presets on transform and opacity, under `MotionConfig reducedMotion="user"`. There is no perpetual animation on informational text.

## Stable route transitions

- The app shell (sidebar, bottom navigation, scene) stays mounted; only the page content fades in.
- Scroll position is remembered per history entry and restored on Back.
- Redirects use `location.replace`, so Back never lands on a page that immediately sends you forward again.
- Guest Sign-in and Discover are prerendered and handed over to the app in one commit, with no blank frame in between.

## Information-design rules

1. **No default cards.** A section is a heading, then rows divided by hairlines; never a card inside a card.
2. **Concise hierarchy:** page title, section heading, row title, one line of description.
3. **Icons on rows.** Each row opens with an icon.
4. **Consistent sizing** from tokens, with no zoom or scale transforms.
5. **Important actions stay on the row** they act on.
6. **Centred standalone states** for empty, error and loading pages.
7. **No duplicated information.** Each fact has one home.
8. **Progressive disclosure** for “how it works”, limits and history.
9. **Accessibility:** contrast in both themes, labelled regions, real counts only.
10. **Truthfulness:** state only what exists and what the server enforces.

## Dialogs

Every dialog follows one order: icon, heading, a one-sentence description, essential facts as icon rows, primary action, secondary action, and details behind a disclosure.

## Hoppie

Hoppie, the rabbit guide, has its own page: [Hoppie](hoppie.md).

## Verification

A geometry suite measures every route on 13 viewports from 320 × 568 to 3840 × 2160 for horizontal overflow, small targets, small inputs and off-screen fixed controls. Component tests include axe-core accessibility assertions. Neither proves full accessibility conformance; no external accessibility audit has been done. See [Testing](../engineering/testing.md).
