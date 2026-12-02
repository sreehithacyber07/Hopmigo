# Testing

Hopmigo is tested at five levels. Every result below gives its date and where it ran. Nothing is estimated, and no code-coverage percentage is published because none is measured. Passing tests show the behaviour they check; they do not prove that the app is free of security, accessibility or performance problems.

| Level | Latest result | Where |
|---|---|---|
| Unit and component (Vitest) | 2,009 of 2,009 tests in 218 files | Local, 2 Dec 2026 |
| Database (SQL assertions) | 40 suites, over 1,400 assertions | Local stack, rolled back after each run |
| API privacy check | 19 of 19 | Demonstration stack, 30 Nov 2026 |
| Signed-in end-to-end | 55 of 55 | Isolated stack, 1 Dec 2026 |
| Responsive geometry | 396 of 396 | Local stack, 30 Nov 2026 |
| Production guest checks | 180 of 180 | Production, 30 Nov 2026 |

## 1. Unit and component tests

Vitest with Testing Library and axe-core in jsdom. They cover matching presentation, forms, the trip form and Journey Planner, journey details, dialogs, preferences, safety counts, the Quick Tour, Hoppie (placement, dragging, preferences, help matching), the prerendered first-screen hand-off, accessibility helpers and more. One test proves the Quick Tour makes no network requests.

**Latest run (2 Dec 2026):** 2,009 tests in 218 files, all passing, on a machine with nothing else running. (A first attempt the same day, run while screenshot jobs loaded the machine, failed to start 22 test workers and timed out one test; it was discarded, not counted.) The gate, `npm run check`, also runs ESLint with zero warnings allowed and the production build.

## 2. Database tests

SQL assertion suites run against a local Supabase stack, each inside a transaction that is rolled back. They cover access control, matching, the planner and route fit, partial routes, Journey Watch, Smart Pools, guest discovery, moderation and reviewers, safety check-ins, Realtime authorisation and account deletion.

Denied-access cases use genuine JWTs for anonymous, unconfirmed, under-18, incomplete-profile, non-member, blocked and wrong-audience callers.

## 3. API privacy check

`qa-identity-privacy` signs in real sessions on the demonstration stack and reads raw API responses as a guest, a signed-in non-member and an accepted member. **19 of 19 checks passed** on 30 Nov 2026. Details in [Safety and privacy](../security/safety-and-privacy.md#verified-at-the-api-not-in-the-ui).

## 4. Browser tests

Playwright drives the real app against an isolated local stack with fictional accounts and a captured mailbox. Sign-in goes through the real form with Cloudflare’s official Turnstile test keys.

**Signed-in end-to-end** (`qa-isolated-e2e`): ten scenarios with new test accounts, real emailed codes from the local mailbox and real routing through the local Edge Function: new and existing accounts, duplicate sign-up, guest to member, publishing a journey, a part-route request through acceptance and the Trip Room, fares, a concurrent request for the last seat, safety, moderation and appeals, and the journey lifecycle. 55 of 55 passed on 1 Dec 2026, on a re-run after Cloudflare’s test widget failed to answer within 30 seconds in the first run.

**Responsive geometry** (`qa-responsive-geometry`) measures every route on 13 viewports (320 × 568, 375 × 667, 390 × 844, 430 × 932, 568 × 320 landscape, 600 × 960, 768 × 1024, 1024 × 768, 1280 × 800, 1440 × 900, 1920 × 1080, 2560 × 1440 and 3840 × 2160) for:

- horizontal overflow (WCAG 1.4.10 reflow at 320 CSS px);
- touch targets under 44 × 44 px on touch layouts (inline links in running text are exempt);
- text inputs under 16 px on phones;
- fixed or sticky controls placed off screen.

| Run (30 Nov 2026) | Checks | Clean |
|---|---|---|
| Guest pages, dark, 13 viewports × 12 routes | 156 | 156 |
| Signed-in pages, dark, 13 viewports × 10 routes | 130 | 130 |
| Guest and signed-in, light, 5 viewports | 110 | 110 |
| **Total** | **396** | **396** |

Earlier suites remain in place: Hoppie position and drag (54 checks) and a site-wide visual audit (702 checks), both 29 Nov.

**Engines.** The suites above run in Chromium-based Microsoft Edge. On 1 Dec, the public pages, the Quick Tour, Sign-in and the prerendered first screens were also swept in WebKit at iPhone SE, iPhone 15 Pro, iPad Mini and Pixel 7 sizes in both themes. Firefox could not be started on the test machine and is not claimed. **No physical phone or tablet has been tested.**

## 5. Release checks

- Type check and ESLint with zero warnings.
- A production build, followed by a secret scan of the output.
- A deploy step that refuses any page whose inline scripts don’t match its Content Security Policy.
- A preview deployment checked in a browser before promotion, and a guest smoke test against production afterwards, with the previous deployment kept for instant rollback.

## Not covered

- Firefox and physical devices.
- An external security audit, penetration test or accessibility audit.
- Load testing of the production project.
