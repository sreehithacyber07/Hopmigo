# Performance

Measured on production (`https://hopmigo.vercel.app`) on 30 Nov 2026 with `qa-performance`, a Playwright probe that loads each page cold (new browser context, empty cache) three times and reports the median. Only guest pages are measured; nothing is signed in or written.

- **Phone profile:** 390 × 844, 4× CPU slowdown, 9 Mbps down, 150 ms round trip — roughly a mid-range Android phone on a decent 4G connection.
- **Desktop profile:** 1440 × 900, no throttling.

## Results

| Page | Phone LCP | Phone CLS | Desktop LCP | Desktop CLS | JS transferred | CSS transferred |
|---|---|---|---|---|---|---|
| Home `/` | 2.9 s | 0.017 | 0.33 s | 0.008 | 304 KB | 55 KB |
| How it works | 2.5 s | 0.017 | 0.29 s | 0.024 | 195 KB | 48 KB |
| Safety & privacy | 2.1 s | 0.017 | 0.28 s | 0.008 | 195 KB | 48 KB |
| Quick Tour | — ¹ | 0.000 | 0.44 s | 0.000 | 366 KB | 47 KB |
| Discover (guest) | 4.4 s | 0.000 | 0.88 s | 0.000 | 425 KB phone / 523 KB desktop ² | 68 KB |
| Sign in | 5.2 s | 0.000 | 0.78 s | 0.000 | 455 KB | 59 KB |

¹ The browser reported no LCP entry for the Quick Tour on the throttled phone profile; first contentful paint was 3.8 s.
² Desktop Discover also loads the map library and tiles; phones load them only when the map view is opened.

**Reading the numbers.** Layout shift is low everywhere (≤ 0.024; Google’s “good” threshold is 0.1). Desktop pages paint their largest element in under a second. On the throttled phone profile the pre-rendered public pages are within or near the 2.5 s “good” LCP threshold, while the app pages (Discover, Sign in) are slower because they need the app bundle and live data, and Sign in also loads the Turnstile human check.

## What keeps it fast

- **Pre-rendered public pages** with per-page script hashes; the app shell loads only for app routes.
- **Route-level code splitting**: the map, the map picker, the guest Journey Planner and the opening animation are separate chunks loaded on demand.
- **Map only when visible**: the phone Discover feed never downloads the map chunk or tiles until the map view opens; the map picker opens near the route instead of all of India.
- **Immutable hashed assets** served from Vercel’s edge (Mumbai region for Indian visitors).
- **Server-side work stays bounded**: a PostGIS corridor prefilter limits exact route checks to at most 200 candidates, and authorised projections are reused within a read.
- **Motion** uses transform and opacity only and respects reduced-motion settings.

## Not yet done

- Phone LCP on Discover and Sign in could improve by preloading the first data request and deferring non-critical chunks further.
- Measurements are lab measurements from one machine; no field (real-user) data is collected, by design.
