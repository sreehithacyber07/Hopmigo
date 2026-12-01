<p align="center">
  <img src="assets/brand/banner.png" alt="Hopmigo logo" width="100%">
</p>

<h3 align="center">Find people nearby already going your way.</h3>

<p align="center">
  <a href="https://hopmigo.vercel.app"><img alt="Live at hopmigo.vercel.app" src="https://img.shields.io/badge/live-hopmigo.vercel.app-1f6b3a?style=flat-square"></a>
  <img alt="Status: public, free, early" src="https://img.shields.io/badge/status-early%20public%20release-c9e86a?style=flat-square&labelColor=1d3b2a">
  <img alt="Source: private" src="https://img.shields.io/badge/source-private-555?style=flat-square">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white">
  <img alt="Supabase and PostGIS" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20PostGIS-3ecf8e?style=flat-square&logo=supabase&logoColor=white">
</p>

> **About this repository.** It documents Hopmigo's product, architecture and engineering decisions with real screenshots and diagrams. The application's source code is private and is **not** included here, so there are no install or run instructions.

## Contents

- [What Hopmigo is](#what-hopmigo-is)
- [See it in action](#see-it-in-action)
- [Day and night](#day-and-night)
- [Features](#features)
- [How route matching works](#how-route-matching-works)
- [Tech stack](#tech-stack)
- [Architecture](#architecture)
- [Security and privacy](#security-and-privacy)
- [Engineering challenges](#engineering-challenges)
- [Testing and performance](#testing-and-performance)
- [Design system](#design-system)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [Contact](#contact)
- [Creator](#creator)
- [Licence](#licence)

## What Hopmigo is

Hopmigo is a mobile-first web app for adults (18+) in India who want to share a journey with someone already heading the same way: a cab to the airport, an auto to the station, a carpool to campus or across the city. Students, working professionals and everyone else use the same app; institution details are optional.

The core loop is **Discover → Post → Match → Request → Accept → Chat → Go → Complete**.

- **Anonymous until accepted.** Before acceptance, travellers see a generated animal identity, confirmed-email status, category, a broad age range and approved trust indicators. Names appear only inside an accepted group. Email, phone numbers and home areas are never shown to other travellers.
- **No direct messages before acceptance.** Conversation happens only in a Trip Room, which opens to accepted members.
- **People, not vehicles.** Hopmigo doesn’t supply vehicles or drivers, take payments or guarantee anyone’s conduct. Each group arranges its own transport; fare estimates are optional.

More: [docs/PRODUCT_OVERVIEW.md](docs/PRODUCT_OVERVIEW.md).

## See it in action

> Product screenshots were captured from an isolated local demonstration environment using fictional traveller profiles, illustrative conversations and real Bengaluru locations. No private production user data is shown.

| Organizer flow | Quick Tour (guests) | On a phone |
|---|---|---|
| ![Discover, journey details, requests and the Trip Room](assets/gifs/host-journey-flow.gif) | ![Quick Tour practice steps](assets/gifs/quick-tour.gif) | ![Discover, journey details and Trip Room on a phone](assets/gifs/phone-flow.gif) |

All 47 screens are in the [screenshot gallery](docs/SCREENSHOT_GALLERY.md).

## Day and night

Hopmigo has two living landscapes, drawn in SVG and canvas rather than video: **Morning Meadow** in light mode (sun, drifting mist, hills, routes and grass) and **Autumn Moonlight** in dark mode (a still moon behind drifting cloud, a town with lit windows, an autumn tree and falling leaves). One scene per theme is mounted once and keeps running across every page without restarting; it stops when the tab is hidden or the scene is off screen, under reduced motion or data saving, or when *Moving scenery* is switched off. Surfaces above it are translucent glass with solid fallbacks under reduced transparency.

<p align="center"><img src="assets/gifs/day-and-night.gif" alt="The landing page and sign-up, crossfading between the dark and light landscapes" width="85%"></p>

| Autumn Moonlight (dark) | Morning Meadow (light) |
|---|---|
| ![The landing page in dark mode](assets/screenshots/27-public-home-desktop.png) | ![The landing page in light mode](assets/screenshots/40-public-home-light-desktop.png) |
| ![Sign up in dark mode](assets/screenshots/42-sign-in-dark-desktop.png) | ![Sign up in light mode](assets/screenshots/41-sign-in-light-desktop.png) |
| ![Discover in dark mode](assets/screenshots/03-discover-list-desktop.png) | ![Discover in light mode](assets/screenshots/43-discover-light-desktop.png) |

Moving between pages never shows unstyled scenery, a flash of the other theme or a full-screen loader, and public pages crossfade. A full load into an app page can still show one frame of the theme's background colour before the page appears. This is checked frame by frame in both themes before each release.

## Features

**Discover journeys near you** — by destination or *on my way* along your route, as a stack, list or destination-cluster map. Other organizers’ pickups stay coarse (“Around Bengaluru”).

![Discover list](assets/screenshots/03-discover-list-desktop.png)

**Journey details** — status, route, facts, a capacity bar with pending places, and an optional fare estimate split across accepted members.

![Journey details](assets/screenshots/04-journey-details-desktop.png)

**Requests stay anonymous** — the organizer sees an animal identity and trust indicators, then accepts or declines. Capacity and eligibility are re-checked on the server.

![Travel group and an incoming request](assets/screenshots/06-journey-requests-desktop.png)

**Trip Room** — a private real-time chat for accepted members, with quick replies for the day of travel.

![Trip Room](assets/screenshots/07-trip-room-desktop.png)

**The same journey, three viewers** — the server decides what each person receives.

| Organizer | Accepted member | Signed-in non-member |
|---|---|---|
| ![Organizer view](assets/screenshots/04-journey-details-desktop.png) | ![Member view](assets/screenshots/17-member-view-desktop.png) | ![Non-member view](assets/screenshots/19-non-member-view-desktop.png) |

| Home | Discover | Journey | Trip Room |
|---|---|---|---|
| ![Home on a phone](assets/screenshots/20-home-phone.png) | ![Discover on a phone](assets/screenshots/21-discover-list-phone.png) | ![Journey details on a phone](assets/screenshots/22-journey-details-phone.png) | ![Trip Room on a phone](assets/screenshots/23-trip-room-phone.png) |

**Also built:** day and night landscapes with glass surfaces; passwordless email sign-in with a visible human check; a four-step Journey Planner with map pins named by reverse geocoding; audience options (students only, same institution, women only); Inbox and trip history; trusted contacts, check-ins, blocking, reporting, a reviewer queue and appeals; data download and account deletion; Hoppie, an animated rabbit guide; a guest mode and an interactive Quick Tour with fictional practice data.

Full list: [docs/FEATURES.md](docs/FEATURES.md).

## How route matching works

Matching uses the journey's **stored road route**, not straight-line distance. A traveller's pickup and drop-off are projected onto the route line with PostGIS (`ST_LineLocatePoint`). The drop-off must come after the pickup, and each point must lie within 1.5 km of the road. Each accepted fit gets one label: **full-route**, **on-your-way** or **small detour**. No percentages are shown.

| Accepted | |
|---|---|
| ![Full-route match](assets/diagrams/match-full-route.svg) | ![On-your-way match](assets/diagrams/match-on-your-way.svg) |
| ![Join along the way](assets/diagrams/match-join-along.svg) | ![Leave early](assets/diagrams/match-leave-early.svg) |

| Rejected | |
|---|---|
| ![Opposite direction is rejected](assets/diagrams/match-opposite-direction.svg) | ![A large detour is rejected](assets/diagrams/match-detour-rejected.svg) |

The full rules (labels, detour estimate, timing slack and public-transport limits) are in [docs/ROUTE_MATCHING.md](docs/ROUTE_MATCHING.md).

## Tech stack

| Layer | Technology | Used for |
|---|---|---|
| UI | React 19, TypeScript (strict), React Router | Single-page app |
| Build | Vite 8, Tailwind CSS 4 | Bundling and utility CSS alongside semantic design tokens |
| Components | Base UI, Lucide and Hugeicons icons, Motion, GSAP | Accessible primitives, icons and restrained animation |
| Type | Geist | The only typeface |
| Maps | MapLibre GL JS, OpenFreeMap tiles | Destination-cluster map (no personal locations) |
| Places and routing | Geoapify, called only from a Supabase Edge Function | Place search and road routes; the key never reaches the browser |
| Backend | Supabase: Postgres, PostGIS, Auth, Realtime, Edge Functions (Deno) | Data, authorisation, matching and live updates |
| Abuse protection | Cloudflare Turnstile | Human check before sign-in codes are sent |
| Validation | Zod | Typed boundaries |
| Hosting | Vercel (static app and pre-rendered public pages); Supabase in Mumbai (`ap-south-1`) | Production |
| Testing | Vitest, Testing Library, jsdom, axe-core, Playwright, SQL assertion suites | Unit, component, accessibility, browser and database tests |

## Architecture

```mermaid
flowchart LR
  subgraph Browser
    SPA["React SPA<br/>(Vite build)"]
    Public["Pre-rendered public pages"]
  end
  subgraph Vercel
    CDN["Static hosting + CSP headers"]
  end
  subgraph Supabase["Supabase (Mumbai)"]
    Auth["Auth<br/>(email codes + Turnstile)"]
    PG[("Postgres + PostGIS<br/>RLS on every exposed table")]
    RPC["Security-definer RPCs<br/>(fixed search path)"]
    RT["Realtime<br/>(private channels)"]
    EF["Edge Function: locations"]
  end
  Geo["Geoapify<br/>places + routing"]
  Tiles["OpenFreeMap tiles"]
  CF["Cloudflare Turnstile"]

  CDN --> SPA & Public
  SPA -->|sign-in| Auth
  Auth -->|siteverify| CF
  SPA -->|"RPC calls (JWT)"| RPC --> PG
  SPA -->|subscribe| RT
  PG -->|opaque invalidations| RT
  SPA -->|"search / route (JWT)"| EF -->|server-side key| Geo
  EF --> PG
  SPA --> Tiles
```

The browser never holds a secret. It calls authenticated RPCs, which re-check identity, eligibility and membership in the database. Realtime carries only opaque "something changed" events. Clients then refetch through the same row-level-security checks, so a Realtime message can never grant access.

Nine more diagrams are in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md):

1. Journey lifecycle
2. Request and acceptance
3. Sign-in with the human check
4. Identity reveal stages
5. Route Discover pipeline
6. Authorisation layers
7. Realtime invalidation
8. Deployment and environments
9. Moderation and appeals

## Security and privacy

- **Row-level security on every exposed table.** Denied-access tests run with real JWTs.
- **Authorisation happens on the server.** Age, confirmed email, complete profile, women-only, same-institution, students-only, blocking, capacity and membership are all checked in SQL. UI filtering and client-editable JWT claims never grant access.
- **No secrets in the browser.** Service-role keys, the Geoapify key and the Turnstile secret live only in Supabase. A secret scan runs before every release, and the deploy script refuses pages whose inline scripts don't match the Content Security Policy.
- **Location privacy.** There is no live GPS and no precise pickup point in public projections. Public maps show rounded destination clusters only.
- **Localhost can never send real sign-in email.** Local development uses a local Supabase stack and a captured mailbox.

More detail: [docs/SECURITY_ARCHITECTURE.md](docs/SECURITY_ARCHITECTURE.md), [docs/SAFETY_AND_PRIVACY.md](docs/SAFETY_AND_PRIVACY.md) and [docs/AUTHENTICATION.md](docs/AUTHENTICATION.md). To report a problem, see [SECURITY.md](SECURITY.md).

## Engineering challenges

Some of the hard problems, each described in [docs/ENGINEERING_CHALLENGES.md](docs/ENGINEERING_CHALLENGES.md):

- Route-aware matching that stays fast and private (PostGIS prefilter, then exact fit).
- Race-safe acceptance under concurrent requests (ordered locks and idempotent retries).
- Realtime that is never trusted as state.
- A floating mascot that stays put while the page scrolls, and can be dragged anywhere on the screen.
- Honest copy: every claim in the interface matches what the server actually enforces.
- One journey card for every viewer, filled only with what the server sends that viewer.
- A responsive layout from 320 px to 4K without overflow hacks.

## Testing and performance

Figures from runs on 30 Nov – 1 Dec 2026. Nothing is estimated, and no coverage percentage is published because none is measured.

| Suite | Result |
|---|---|
| Unit and component tests (Vitest, Testing Library, axe-core) | 1,976 tests in 211 files, all passing |
| Lint and type check | ESLint with zero warnings; `tsc -b` clean |
| Production build and secret scan | 210 files scanned, nothing forbidden found |
| Responsive geometry (13 viewports, 320 × 568 to 3840 × 2160) | 396 of 396 route × viewport checks clean |
| API identity-privacy check (guest, non-member, member) | 19 of 19 passing |
| Production guest suite on hopmigo.vercel.app | 180 of 180 passing |

| Page (production) | Phone LCP ¹ | Desktop LCP | CLS |
|---|---|---|---|
| Home | 2.9 s | 0.33 s | ≤ 0.017 |
| How it works | 2.5 s | 0.29 s | ≤ 0.024 |
| Discover (guest) | 4.4 s | 0.88 s | 0.000 |

¹ 4× CPU slowdown, 9 Mbps, 150 ms round trip. Details: [docs/TESTING.md](docs/TESTING.md) and [docs/PERFORMANCE.md](docs/PERFORMANCE.md).

## Design system

Hopmigo uses semantic colour tokens (warm cream and deep forest, with a lime accent), one Geist type scale, 44px minimum touch targets, visible keyboard focus and motion that respects reduced-motion settings. Information pages follow written rules: no default cards, one-line rows with icons, details behind disclosures, and truthful counts. See [docs/DESIGN_SYSTEM.md](docs/DESIGN_SYSTEM.md).

## Documentation

| Document | What it covers |
|---|---|
| [PRODUCT_OVERVIEW](docs/PRODUCT_OVERVIEW.md) | Who Hopmigo is for, the loop, what makes it different |
| [FEATURES](docs/FEATURES.md) | Everything that is built |
| [SCREENSHOT_GALLERY](docs/SCREENSHOT_GALLERY.md) | 47 screenshots in both themes and 4 animated walkthroughs |
| [ARCHITECTURE](docs/ARCHITECTURE.md) | System and flow diagrams |
| [TECH_STACK](docs/TECH_STACK.md) | Libraries, services and versions |
| [ROUTE_MATCHING](docs/ROUTE_MATCHING.md) | The matching rules in full |
| [DATABASE_DESIGN](docs/DATABASE_DESIGN.md) | Sanitised data model, schemas and migrations |
| [AUTHENTICATION](docs/AUTHENTICATION.md) | Passwordless sign-in and the human check |
| [SECURITY_ARCHITECTURE](docs/SECURITY_ARCHITECTURE.md) | Authorisation, secrets and abuse protection |
| [SAFETY_AND_PRIVACY](docs/SAFETY_AND_PRIVACY.md) | Staged identity, location privacy, API-level privacy checks |
| [ENGINEERING_CHALLENGES](docs/ENGINEERING_CHALLENGES.md) | Hard problems and how they were solved |
| [DESIGN_SYSTEM](docs/DESIGN_SYSTEM.md) | Tokens, type, information design, responsive rules |
| [PUBLIC_EXPERIENCE](docs/PUBLIC_EXPERIENCE.md) | Public site structure, navigation, history rules, UX laws and the friction audit |
| [TESTING](docs/TESTING.md) | What is tested and the latest results |
| [PERFORMANCE](docs/PERFORMANCE.md) | Measured page performance |
| [DEPLOYMENT](docs/DEPLOYMENT.md) | Environments and the release process |
| [ROADMAP](docs/ROADMAP.md) | What is not built yet |
| [CHANGELOG](CHANGELOG.md) | Release history |
| [SECURITY](SECURITY.md) | How to report a problem |

## Roadmap

See [docs/ROADMAP.md](docs/ROADMAP.md). In short: professional legal review of the Terms and Privacy Policy, and more coverage for places and routes. Nothing on the roadmap is presented as built.

## Contact

Questions, feedback or a problem with the app: **[hopmigo.official@gmail.com](mailto:hopmigo.official@gmail.com)**. Please never send passwords, sign-in codes or identity documents by email. Security reports: see [SECURITY.md](SECURITY.md).

## Creator

Hopmigo was conceived, designed and directed by **Sreehitha Madineedi**, who made the product decisions, set the privacy and safety rules, reviewed the work and tested it.

It was built with AI-assisted development: much of the code, tests and documentation were written with **Claude Code** (Anthropic) under the creator’s direction and review.

Hopmigo is an independent project. It is not affiliated with or endorsed by any university, institution or company named in examples, screenshots or place searches.

## Licence

No licence has been granted. All rights are reserved by the creator. You may view this repository on GitHub, but copying or reusing its content or artwork requires permission.
