<p align="center">
  <img src="assets/brand/banner.png" alt="Hopmigo" width="100%">
</p>

<h3 align="center">Find people nearby already going your way.</h3>

<p align="center">
  A mobile-first web app that helps adults in India share everyday journeys (airport cabs, station autos, campus carpools) with people already heading the same way, while staying anonymous until both sides agree.
</p>

<p align="center">
  <a href="https://hopmigo.vercel.app"><img alt="Live at hopmigo.vercel.app" src="https://img.shields.io/badge/live-hopmigo.vercel.app-1f6b3a?style=flat-square"></a>
  <img alt="Status: early public release" src="https://img.shields.io/badge/status-early%20public%20release-c9e86a?style=flat-square&labelColor=1d3b2a">
  <img alt="TypeScript strict" src="https://img.shields.io/badge/TypeScript-strict-3178c6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149eca?style=flat-square&logo=react&logoColor=white">
  <img alt="Supabase, Postgres and PostGIS" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20PostGIS-3ecf8e?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Tests: 1,978 passing" src="https://img.shields.io/badge/tests-1%2C978%20passing-1f6b3a?style=flat-square">
</p>

<p align="center">
  <a href="https://hopmigo.vercel.app"><b>Live app</b></a> ·
  <a href="#product-tour"><b>Product tour</b></a> ·
  <a href="docs/README.md"><b>Documentation</b></a> ·
  <a href="#contact"><b>Contact</b></a>
</p>

<p align="center">
  <img src="assets/screens/landing.png" alt="The Hopmigo landing page: Find people going your way" width="100%">
</p>

> [!NOTE]
> This repository is the public showcase for Hopmigo: product, architecture and engineering decisions, with real screenshots and diagrams. The application source code is private, so there are no install or run instructions.

## Contents

- [Why Hopmigo](#why-hopmigo)
- [How it works](#how-it-works)
- [Product tour](#product-tour)
- [Privacy by design](#privacy-by-design)
- [Route matching](#route-matching)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Security](#security)
- [Engineering highlights](#engineering-highlights)
- [Quality](#quality)
- [Documentation](#documentation)
- [Roadmap](#roadmap) · [Contact](#contact) · [Creator](#creator) · [Licence](#licence)

## Why Hopmigo

**The problem.** Every day, many people make the same trip at the same time: to the airport before a 6 AM flight, from a hostel to the railway station, across the city to the same campus. Most of them travel alone and pay the full fare, because the usual ways to find a companion are noisy group chats or asking strangers, where sharing a phone number is the price of entry.

**The idea.** Hopmigo shows you journeys already planned near you, lets you ask to join one, and opens a group chat only once the organizer has accepted you. Nobody learns your name before that, and nobody ever learns your phone number, email or where you live.

**What Hopmigo is not.** It connects people, not vehicles. Hopmigo doesn’t supply drivers, take payments or guarantee anyone’s conduct. Each group arranges its own transport and agrees costs together; fare estimates are optional and only informational. It is free to use.

| Who it is for | Typical journeys |
|---|---|
| Students | Campus commutes, hostel-to-station runs, trips home at the end of term |
| Working professionals | Office commutes, early airport cabs, late-night returns |
| Everyone 18+ | Concerts, matches, weekend getaways, hospital visits |

Institution details are optional. They matter only when an organizer limits a journey to students or to their own institution.

## How it works

| | Step | What happens |
|:-:|---|---|
| 1 | **Discover** | Browse journeys near you by destination, or *on my way* along your own route, as a list, a stack or a map of destinations. |
| 2 | **Post** | Nothing fits? Publish your own journey in four steps: where, when, who can join, review. |
| 3 | **Match** | Journeys whose road route passes your pickup and drop-off are labelled *full route*, *on your way* or *small detour*. |
| 4 | **Request** | Ask to join. The organizer sees an animal identity and trust indicators, never your name. |
| 5 | **Accept** | The organizer accepts or declines. Capacity and eligibility are checked again on the server. |
| 6 | **Chat** | A private Trip Room opens for accepted members only. There are no direct messages. |
| 7 | **Go** | Travel together, with optional check-ins and trusted contacts. |
| 8 | **Complete** | Close the journey and leave optional feedback for the group. |

## Product tour

<p align="center">
  <img src="assets/demo/journey-flow.gif" alt="Discover, journey details, a join request and the Trip Room" width="100%">
</p>

| Home | Discover |
|---|---|
| ![Home: greeting, destination search and quick actions](assets/screens/home.png) | ![Discover: journeys near you with animal identities, departure, seats and distance](assets/screens/discover-list.png) |
| A greeting, a destination search and the three things you can do next. | Journeys near you. Other organizers’ pickups stay coarse, such as “Around Bengaluru”. |

| Destination map | Journey details |
|---|---|
| ![Discover map showing destination clusters](assets/screens/discover-map.png) | ![Journey details with route, facts and capacity](assets/screens/journey-details.png) |
| Where people are heading, as rounded clusters. Never people, never live positions. | Route, departure, flexibility, transport, a capacity bar with pending places and an optional fare estimate. |

| Join requests | Trip Room |
|---|---|
| ![Travel group and an anonymous join request](assets/screens/join-requests.png) | ![Trip Room: a private group chat](assets/screens/trip-room.png) |
| The organizer sees an animal identity and trust indicators, then accepts or declines. | Real-time chat for accepted members, with quick replies for the day of travel. |

| Safety & privacy | Quick Tour |
|---|---|
| ![Safety centre with check-ins and trusted contacts](assets/screens/safety-centre.png) | ![Quick Tour comparing fictional matches](assets/screens/quick-tour.png) |
| Check-ins, trusted contacts, blocking and reporting, with their limits stated plainly. | Guests practise the whole loop with fictional data before signing up. Nothing is saved or sent. |

**On a phone**

| Home | Discover | Journey | Trip Room |
|:-:|:-:|:-:|:-:|
| <img src="assets/screens/mobile/home.png" alt="Home on a phone" width="200"> | <img src="assets/screens/mobile/discover.png" alt="Discover on a phone" width="200"> | <img src="assets/screens/mobile/journey-details.png" alt="Journey details on a phone" width="200"> | <img src="assets/screens/mobile/trip-room.png" alt="Trip Room on a phone" width="200"> |

**Morning Meadow**

<p align="center">
  <img src="assets/screens/morning-meadow.png" alt="The Morning Meadow theme on the landing page" width="100%">
</p>

Hopmigo has two living landscapes drawn in SVG and canvas, not video. *Morning Meadow* (above) has sun, drifting mist, hills and grass; *Autumn Moonlight*, used in the screens before it, has a moon behind drifting cloud, a town with lit windows and falling leaves. The scene is mounted once and keeps running across pages. It pauses when the tab is hidden, under reduced motion or data saving, or when switched off in Settings.

> Screenshots come from an isolated demonstration environment with fictional travellers and real Bengaluru places. No production user data is shown.

## Privacy by design

People decide who learns their name, and nobody learns their contact details or where they live. Every rule is enforced by the database, not by hiding things in the interface.

| Who is looking | What they can see |
|---|---|
| A guest browsing | Journey-scoped animal identities, departure window, seats, transport and coarse areas |
| A signed-in traveller | Animal identity, confirmed-email status, category, broad age range and approved trust indicators |
| The organizer, on a request | The requester’s animal identity and trust indicators only |
| An accepted member | The group’s names, the Trip Room and the fare estimate |
| **Nobody, ever** | Email address, phone number, home PIN or location, legal name, verification documents |

Organizers can also limit a journey to students, their own institution, or women only (based on the traveller’s stored profile). These limits are checked on the server when someone requests and again when they are accepted. More in [Safety and privacy](docs/security/safety-and-privacy.md).

## Route matching

Matching uses each journey’s **stored road route**, not straight-line distance. A traveller’s pickup and drop-off are projected onto the route with PostGIS (`ST_LineLocatePoint`): the drop-off must come after the pickup, and both must lie within 1.5 km of the road. Each accepted fit gets one plain label (*full route*, *on your way* or *small detour*) instead of an invented percentage.

| Matches | |
|---|---|
| ![Full-route match](assets/diagrams/match-full-route.svg) | ![On-your-way match](assets/diagrams/match-on-your-way.svg) |
| ![Join along the way](assets/diagrams/match-join-along.svg) | ![Leave early](assets/diagrams/match-leave-early.svg) |

| Not a match | |
|---|---|
| ![Opposite direction](assets/diagrams/match-opposite-direction.svg) | ![Large detour](assets/diagrams/match-detour-rejected.svg) |

The full rules, including detour estimates, timing slack and public-transport limits, are in [Route matching](docs/engineering/route-matching.md).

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

- **The database is the authority.** The browser holds only a publishable key and the user’s session. Reads and writes go through authenticated RPCs that re-check identity, eligibility and membership in SQL.
- **Realtime is a hint, never state.** It carries opaque “something changed” events. Clients refetch through the same row-level-security checks, so a Realtime message can never grant access.
- **Third-party keys stay server-side.** Place search and routing go through an Edge Function, so the Geoapify key never reaches the browser.

Nine flow diagrams (journey lifecycle, request and acceptance, sign-in, identity reveal, the route Discover pipeline, authorisation layers, Realtime, environments, moderation) are in [Architecture](docs/engineering/architecture.md).

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, TypeScript (strict), React Router, Vite 8, Tailwind CSS 4 with semantic design tokens |
| UI | Base UI primitives, Lucide and Hugeicons, Motion and GSAP for restrained animation, Geist type |
| Maps | MapLibre GL JS with OpenFreeMap tiles (destination clusters only) |
| Places and routing | Geoapify, called only from a Supabase Edge Function |
| Backend | Supabase: Postgres, PostGIS, Auth, Realtime, Edge Functions (Deno) |
| Abuse protection | Cloudflare Turnstile before any sign-in code is sent |
| Validation | Zod at typed boundaries |
| Hosting | Vercel for the app and pre-rendered public pages; Supabase in Mumbai (`ap-south-1`) |
| Testing | Vitest, Testing Library, jsdom, axe-core, Playwright, SQL assertion suites |

More detail in [Tech stack](docs/engineering/tech-stack.md).

## Security

- **Row-level security on every exposed table**, verified with denied-access tests that use real JWTs.
- **Server-side authorisation.** Age, confirmed email, complete profile, audience limits, blocks, capacity and membership are all checked in SQL. UI filtering and client-editable JWT claims never grant access.
- **Race-safe acceptance.** Concurrent acceptances for the last seat are resolved with ordered locks and idempotent retries.
- **No secrets in the browser.** Service-role keys, the Geoapify key and the Turnstile secret live only on the server. Every release is scanned for secrets, and deploys are refused when an inline script doesn’t match the Content Security Policy.
- **No live location.** There is no GPS tracking and no precise pickup in public data; public maps show rounded destination clusters.
- **Passwordless sign-in** with one-time email codes behind a visible human check. Local development can never send real sign-in email.

Details: [Security architecture](docs/security/architecture.md) · [Authentication](docs/security/authentication.md) · [Reporting a problem](SECURITY.md).

## Engineering highlights

- **Route-aware matching that stays fast and private:** a PostGIS prefilter, then an exact fit on road geometry, without exposing anyone’s pickup.
- **One journey card for every viewer,** filled only with what the server sends that viewer, so a guest, a member and the organizer never see more than they should.
- **Honest interface copy:** every claim in the product matches what the server enforces, and unsupported numbers were removed.
- **One layout from 320 px phones to 4K screens** with container queries, safe areas and 44 px touch targets, and no overflow hacks.
- **A persistent animated landscape** that is mounted once, never restarts between pages and pauses when hidden.
- **A Quick Tour that feels like one view:** stages fade through without remounting, scrolling or moving the controls, verified with frame-by-frame recordings.
- **Hoppie,** an original rabbit guide that can be dragged anywhere, resized or hidden, and steps aside while a dialog is open.

The hard parts are written up in [Engineering challenges](docs/engineering/challenges.md).

## Quality

| Check | Latest result |
|---|---|
| Unit, component and accessibility tests (Vitest, Testing Library, axe-core) | 1,978 tests in 212 files, all passing |
| Lint and types | ESLint with zero warnings; `tsc -b` clean |
| Release scan | Every production build scanned for secrets; nothing found |
| Responsive geometry (13 viewports, 320 × 568 to 3840 × 2160) | 396 of 396 route × viewport checks clean |
| API identity privacy (guest, non-member, member) | 19 of 19 passing |
| Production guest suite on hopmigo.vercel.app | 180 of 180 passing |

| Page (production) | Phone LCP ¹ | Desktop LCP | CLS |
|---|---|---|---|
| Home | 2.9 s | 0.33 s | ≤ 0.017 |
| How it works | 2.5 s | 0.29 s | ≤ 0.024 |
| Discover (guest) | 4.4 s | 0.88 s | 0.000 |

¹ 4× CPU slowdown, 9 Mbps, 150 ms round trip. Every figure is measured; nothing is estimated. See [Testing](docs/engineering/testing.md) and [Performance](docs/engineering/performance.md).

## Documentation

| Product | Engineering | Security |
|---|---|---|
| [Overview](docs/product/overview.md) | [Architecture](docs/engineering/architecture.md) | [Safety and privacy](docs/security/safety-and-privacy.md) |
| [Features](docs/product/features.md) | [Tech stack](docs/engineering/tech-stack.md) | [Security architecture](docs/security/architecture.md) |
| [Public experience](docs/product/public-experience.md) | [Route matching](docs/engineering/route-matching.md) | [Authentication](docs/security/authentication.md) |
| [Design system](docs/product/design-system.md) | [Database design](docs/engineering/database-design.md) | [Security policy](SECURITY.md) |
| [Roadmap](docs/product/roadmap.md) | [Engineering challenges](docs/engineering/challenges.md) | |
| [Changelog](CHANGELOG.md) | [Testing](docs/engineering/testing.md) · [Performance](docs/engineering/performance.md) · [Deployment](docs/engineering/deployment.md) | |

## Roadmap

Next: a professional legal review of the Terms and Privacy Policy, wider place and route coverage, more languages and a custom domain. Nothing on the roadmap is presented as built. See the [roadmap](docs/product/roadmap.md).

## Contact

Questions, feedback or a problem with the app: **[hopmigo.official@gmail.com](mailto:hopmigo.official@gmail.com)**. Please never send passwords, sign-in codes or identity documents by email. For security reports, see [SECURITY.md](SECURITY.md).

## Creator

Hopmigo was conceived, designed and directed by **Sreehitha Madineedi**, who made the product decisions, set the privacy and safety rules, and reviewed and tested the work. It was built with AI-assisted development: much of the code, tests and documentation were written with **Claude Code** (Anthropic) under the creator’s direction and review.

Hopmigo is an independent project. It is not affiliated with or endorsed by any university, institution or company named in examples, screenshots or place searches.

## Licence

No licence is granted. All rights are reserved by the creator. You may view this repository on GitHub, but copying or reusing its content or artwork requires permission.
