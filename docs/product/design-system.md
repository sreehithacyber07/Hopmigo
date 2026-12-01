# Design system

## Foundations

- **Colour:** semantic tokens for both themes. Light uses a warm cream canvas with deep forest structure. Dark uses charcoal surfaces with a forest undertone. Lime marks primary actions in dark mode and key moments in light mode. Coral is used only for destructive feedback.
- **Type:** Geist only, on one scale defined in a single place.

| Role | Size |
|---|---|
| Page title | 24–32px (fluid) |
| Section heading | 17–20px (fluid) |
| Row or card title | 16px |
| Body, buttons, inputs | 15px |
| Dense body | 14px |
| Label | 13px, semibold |
| Supporting text | 12px |
| Overline | 11px |

- **Targets:** every action is at least 44px tall, and keyboard focus is always visible.
- **Motion:** shared presets, transform and opacity only, and the user's reduced-motion setting is respected. There is no perpetual animation on informational text.
- **Density:** Comfortable, Cozy and Compact change only gaps and padding. They never change type size or target size.

## Information-design rules

1. **No default cards.** A section is a heading, then rows divided by hairlines. Never a card inside a card.
2. **Concise hierarchy.** Page title, section heading, row title, and one line of description.
3. **Icons on rows.** Each row opens with an icon in a 36px tinted square.
4. **Consistent sizing** from tokens, with no zoom or scale transforms.
5. **Important actions stay reachable** on the row they act on.
6. **Centred standalone states** for empty, error and loading pages.
7. **No duplicated information.** Each fact has one home.
8. **Progressive disclosure** for "how it works", limits and history.
9. **Accessibility:** contrast in both themes, labelled regions, and real counts only.
10. **Truthfulness:** state only what exists and what the server enforces.

## Hoppie

Hoppie is Hopmigo's original rabbit guide, drawn as a set of raster frames. It floats in a fixed layer above the page. People can drag it anywhere, set it to Small, Medium or Large, reduce or turn off its animation, set how often it offers tips, or hide it. It hides itself while a dialog is open.

## Responsive layout

| Range | Layout |
|---|---|
| 320–479 px | Phone: one column, bottom navigation, sheets instead of side panels |
| 480–639 px | Large phone: wider rows, same navigation |
| 640–1023 px | Tablet: two-column rows where content allows, bottom navigation |
| 1024–1439 px | Laptop: sidebar (collapsible to an icon rail with tooltips) |
| 1440–1919 px | Desktop: comfortable reading width |
| 1920 px and up | Large screens: content width capped so lines stay readable |

- **Container queries** size components by the space they actually have (journey rows, the journey overview), so the same component works in a sidebar, a sheet or a full page.
- **Safe areas and dynamic viewport units** (`dvh`) keep controls clear of notches, home indicators and mobile browser bars, including in landscape.
- **No zoom or overflow hacks.** Nothing is hidden with `overflow: hidden` to mask a layout bug; text reflows at 320 px (WCAG 1.4.10).
- **Touch targets** are at least 44 × 44 px; small switches extend their hit area with a pseudo-element.
- **Inputs are 16 px on phones**, so iOS never zooms the page on focus.
- **Reduced motion and reduced transparency** are honoured: blur and glass surfaces become opaque.

A geometry suite measures every route on 13 viewports from 320 × 568 to 3840 × 2160 for horizontal overflow, small targets, small inputs and off-screen fixed controls. See [TESTING.md](../engineering/testing.md).

## Dialogs

Every dialog follows one hierarchy: icon, heading, one-sentence description, essential facts as icon rows, primary action, secondary action, and details behind a disclosure.
