# Performance

Every figure on this page says where and when it was measured. They are **lab measurements** from one machine; Hopmigo collects no real-user performance data, by design. Only guest pages are measured: nothing is signed in or written on production.

## Production, Lighthouse mobile (2 Dec 2026)

Lighthouse 12.8, mobile profile (simulated slow 4G, 4× CPU slowdown), median of 3 runs per page, run against `https://hopmigo.vercel.app` as a signed-out visitor from one machine. Only metrics were recorded.

| Page | First contentful paint | Largest contentful paint | Total blocking time | Layout shift | Score |
|---|---|---|---|---|---|
| Home `/` ¹ | 2.45 s | 3.10 s | 473 ms | 0.000 | 0.75 |
| How it works | 2.58 s | 2.58 s | 351 ms | 0.000 | 0.82 |
| Safety & privacy | 2.58 s | 2.67 s | 367 ms | 0.000 | 0.79 |
| Quick Tour | 3.58 s | 4.21 s | 321 ms | 0.000 | 0.71 |
| Sign-in | 1.53 s | 5.77 s ² | 615 ms | 0.000 | 0.61 |
| Discover (guest) | 1.94 s | 5.54 s ² | 621 ms | 0.000 | 0.60 |

¹ A first visit plays the opening animation, so its largest element is an animation frame.
² The largest element is Hoppie, which arrives with the app after the prerendered first screen has painted.

No page shifts its layout. Pages that paint their main text early (How it works, Safety) are close to the 2.5 s “good” LCP threshold; Sign-in and Discover paint their content within 2 s but report LCP late because of Hoppie.

## Lab, Lighthouse mobile: prerendered first screens (1 Dec 2026)

Lighthouse 12.8, mobile profile (simulated slow 4G, 4× CPU slowdown), median of 3 runs, served locally: the previous production build (left) against the build with prerendered guest first screens (right). That build is now in production.

| Screen | First contentful paint | Largest contentful paint |
|---|---|---|
| Sign-in (create account) | 3.38 → 1.80 s | 4.6–4.8 → 5.0–5.7 s |
| Sign-in (sign in) | 3.30 → 1.73 s | ″ |
| Discover (stack) | 3.53 → 1.95 s | ″ |
| Discover (list) | 3.45 → 1.80 s | ″ |

First paint roughly halved. Largest contentful paint did **not** improve: on these screens the largest element is Hoppie, which arrives with the app, and the app now starts after the first paint. Speed Index improved from 3.5–4.5 s to 3.0–3.6 s, and Lighthouse’s overall score stayed about the same or fell slightly (0.48–0.66 before, 0.47–0.55 after), because the app’s start-up work now falls after first paint, where total blocking time is counted. Getting phone LCP under 2.5 s would need Hoppie painted in the prerendered markup itself; that is on the [roadmap](../product/roadmap.md).

## Production, Playwright probe (30 Nov 2026, earlier release)

Measured on `https://hopmigo.vercel.app` before the 1 Dec releases, with `qa-performance`: each page loaded cold three times, median reported.

- **Phone profile:** 390 × 844, 4× CPU slowdown, 9 Mbps down, 150 ms round trip.
- **Desktop profile:** 1440 × 900, no throttling.

| Page | Phone LCP | Phone CLS | Desktop LCP | Desktop CLS |
|---|---|---|---|---|
| Home `/` | 2.9 s | 0.017 | 0.33 s | 0.008 |
| How it works | 2.5 s | 0.017 | 0.29 s | 0.024 |
| Safety & privacy | 2.1 s | 0.017 | 0.28 s | 0.008 |
| Quick Tour | not reported ¹ | 0.000 | 0.44 s | 0.000 |
| Discover (guest) | 4.4 s | 0.000 | 0.88 s | 0.000 |
| Sign in | 5.2 s | 0.000 | 0.78 s | 0.000 |

¹ The browser reported no LCP entry for the Quick Tour on the throttled phone profile; first contentful paint was 3.8 s.

This probe and Lighthouse use different throttling models, so their numbers are not directly comparable.

## What keeps it fast

- **Prerendered pages.** Public pages, plus the guest Sign-in and Discover first screens, arrive as HTML with per-page script hashes.
- **Route-level code splitting.** The map, the map picker, the guest Journey Planner and the opening animation are separate chunks, loaded on demand.
- **Map only when visible.** Phone Discover downloads no map code or tiles until the map view opens.
- **Decorative work last.** Landscapes start after load and when the browser is idle, and pause when unseen.
- **Immutable hashed assets** from Vercel’s edge network.
- **Bounded server work.** A PostGIS corridor prefilter limits exact route checks to at most 200 candidates, and results are capped at 30.

## Not done

- Phone LCP on Sign-in and Discover is about 5 s in lab runs, above the 2.5 s “good” threshold.
- No field (real-user) data, and no measurements on physical phones.
