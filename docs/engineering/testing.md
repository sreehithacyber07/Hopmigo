# Testing

Hopmigo is tested at five levels. Figures come from runs on 30 Nov 2026 unless marked otherwise. Nothing here is estimated, and no coverage percentage is published because none is measured.

## 1. Unit and component tests

Vitest with Testing Library and axe-core in jsdom. They cover matching presentation, forms, the Journey Planner, journey details, dialogs, preferences, safety counts, the Quick Tour, Hoppie geometry, accessibility helpers and more. One test proves the Quick Tour makes no network requests; another proves sidebar rail icons are named in a tooltip on keyboard focus.

**Latest run (1 Dec 2026):** 1,978 tests in 212 files, all passing. The gate (`npm run check`) also runs ESLint with zero warnings allowed and the production build.

## 2. Database tests

SQL assertion suites run against a local Supabase stack, each inside a transaction that is rolled back. They cover access control, matching, the planner and route fit, guest discovery, moderation and reviewers, safety, Realtime authorisation and account deletion.

Denied-access cases use genuine JWTs for anonymous, unconfirmed, under-18, incomplete-profile, non-member, blocked and wrong-audience callers. Race tests use competing real sessions.

## 3. API privacy check

`qa-identity-privacy` signs in real sessions on the demonstration stack and reads raw API responses as a guest, a signed-in non-member and an accepted member. **19 of 19 checks passed.** Details in [SAFETY_AND_PRIVACY.md](../security/safety-and-privacy.md#verified-at-the-api-not-in-the-ui).

## 4. Browser tests

Playwright drives the real app against an isolated local stack with fictional accounts and a captured mailbox.

**Responsive geometry** (`qa-responsive-geometry`) measures every route on 13 viewports — 320 × 568, 375 × 667, 390 × 844, 430 × 932, 568 × 320 landscape, 600 × 960, 768 × 1024, 1024 × 768, 1280 × 800, 1440 × 900, 1920 × 1080, 2560 × 1440 and 3840 × 2160 — for:

- horizontal overflow (WCAG 1.4.10 reflow at 320 CSS px);
- touch targets under 44 × 44 px on touch layouts (inline links in running text are exempt, WCAG 2.5.8);
- text inputs under 16 px on phones;
- fixed or sticky controls placed off-screen.

| Run | Checks | Clean |
|---|---|---|
| Guest pages, dark, 13 viewports × 12 routes | 156 | 156 |
| Signed-in pages, dark, 13 viewports × 10 routes | 130 | 130 |
| Guest and signed-in, light, 5 viewports | 110 | 110 |
| **Total** | **396** | **396** |

Each run also saves a screenshot gallery for review. Earlier suites (29 Nov) remain in place: Hoppie position and drag (54 checks) and a site-wide visual audit (702 checks).

Tested in Chromium-based Microsoft Edge. Firefox and WebKit engines were not installed for this run, so they are not claimed.

## 5. Release checks

- Type check (`tsc -b`) and ESLint with zero warnings.
- A production build, followed by a secret scan of the output.
- A deploy step that refuses any page whose inline scripts don’t match the Content Security Policy.
- A guest smoke test against production after each promotion, with the previous deployment kept for instant rollback.
