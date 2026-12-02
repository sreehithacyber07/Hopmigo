<p align="center">
  <img src="assets/brand/banner.png" alt="Hopmigo" width="100%">
</p>

<h3 align="center">Find people nearby already going your way.</h3>

<p align="center">
  A mobile-first web app for sharing everyday journeys in India (airport cabs, station autos, campus commutes) with people already heading the same way. Travellers stay anonymous until an organizer accepts them.
</p>

<p align="center">
  <a href="https://hopmigo.vercel.app"><b>Open the live app → hopmigo.vercel.app</b></a>
</p>

<p align="center">
  <img alt="React 19 and TypeScript strict" src="https://img.shields.io/badge/React_19-TypeScript_strict-3178c6?style=flat-square&logo=react&logoColor=white">
  <img alt="Supabase, Postgres and PostGIS" src="https://img.shields.io/badge/Supabase-Postgres_%2B_PostGIS-3ecf8e?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Hosted on Vercel" src="https://img.shields.io/badge/hosted_on-Vercel-111111?style=flat-square&logo=vercel&logoColor=white">
  <img alt="Status: early public release" src="https://img.shields.io/badge/status-early_public_release-c9e86a?style=flat-square&labelColor=1d3b2a">
  <img alt="2,009 unit and component tests passing on 2 Dec 2026" src="https://img.shields.io/badge/tests-2%2C009_passing-2f6f4e?style=flat-square">
</p>

<p align="center">
  <a href="#product-overview">Overview</a> ·
  <a href="#product-showcase">Showcase</a> ·
  <a href="#route-matching">Matching</a> ·
  <a href="#privacy">Privacy</a> ·
  <a href="#hoppie">Hoppie</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#engineering-case-studies">Case studies</a> ·
  <a href="docs/README.md">Docs</a>
</p>

<p align="center">
  <img src="assets/screens/desktop/home.webp" alt="Hopmigo Home in the Autumn Moonlight theme: greeting, destination search, the next journey, requests and messages" width="100%">
</p>

## Product overview

Many people make the same trip at the same time: to the airport before a 6 AM flight, from a hostel to the railway station, across the city to the same campus. Most travel alone, because finding a companion usually means a noisy group chat or giving a stranger your phone number.

Hopmigo shows journeys already planned nearby, lets you ask to join one, and opens a group chat only after the organizer accepts you. Until then, other travellers see an animal identity instead of your name. Your email address, phone number and home location are never shown to other travellers.

Hopmigo connects people, not vehicles. It does not supply drivers, take payments or guarantee anyone’s conduct; each group arranges its own transport and agrees costs together. Fare figures are optional estimates. The app is free.

| Step | What happens |
|---|---|
| **Discover** | Browse journeys near you by destination, or *On my way* along your own route, as a stack, a list or a map of destinations |
| **Post** | Publish a journey in four steps, or save a private plan in the Journey Planner |
| **Match** | Journeys whose stored road route passes your pickup and then your drop-off are labelled *full route* or *on your way* |
| **Request** | Ask to join. The organizer sees an animal identity and trust indicators |
| **Accept** | The organizer accepts or declines; eligibility and capacity are checked again on the server |
| **Chat** | A private Trip Room opens for accepted members. There are no direct messages |
| **Go and complete** | Travel together with optional check-ins, then close the journey and leave optional feedback |

Students, working professionals and other adults (18+) use the same app. Institution details are optional and matter only when an organizer limits a journey to students or one institution. More in the [product overview](docs/product/overview.md) and [feature list](docs/product/features.md).

## Product showcase

Every screen below is a viewport capture of the current build running against an isolated demonstration database: fictional travellers on reserved `example.*` addresses, real Bengaluru places and road routes, and no production data. Primary screens use the dark theme, *Autumn Moonlight*.

### Discover

| Stack | List |
|---|---|
| ![Discover stack: one journey at a time with animal identities, seats and a Going this way action](assets/screens/desktop/discover-stack.webp) | ![Discover list: nearby journeys with departure, coarse area, transport, seats and distance](assets/screens/desktop/discover-list.webp) |
| One journey at a time: pass, or *Going this way*. | Journeys within a chosen radius. Other organizers’ pickups stay coarse (“Around Bengaluru”). |

| Destination map | On my way |
|---|---|
| ![Destination map with rounded destination clusters](assets/screens/desktop/discover-map.webp) | ![On my way: three journeys pass Hebbal on the way to Kempegowda International Airport](assets/screens/desktop/on-my-way.webp) |
| Where people are heading, as rounded clusters. Never people or live positions. | Hebbal to Kempegowda International Airport: three journeys from further south pass the pickup, each with an estimated pass time. |

### Journeys and groups

| Journey details | Incoming requests and travel group |
|---|---|
| ![Journey details: Koramangala Depot to Kempegowda International Airport, capacity bar and fare estimate](assets/screens/desktop/journey-details.webp) | ![Travel group with three accepted travellers and one anonymous pending request](assets/screens/desktop/join-requests.webp) |
| Route, departure window, transport, a capacity bar that shows pending requests, and an optional fare estimate. | Accepted members appear by display name; the pending requester is *Giraffe 439* until accepted. |

| Trip Room | Post a trip |
|---|---|
| ![Trip Room conversation about meeting at the bus stop before a 9:10 flight](assets/screens/desktop/trip-room.webp) | ![Post a trip: Koramangala to Christ University in the four-step planner](assets/screens/desktop/post-trip.webp) |
| Real-time chat for accepted members, quick replies for the day of travel, and the group’s status alongside. | Where, when, who can join, review. Places come from search or a map pin. |

### Planning ahead

| Journey Planner | Find companions |
|---|---|
| ![Journey Planner with two private plans](assets/screens/desktop/planner.webp) | ![Matches for a saved plan from Koramangala to Yesvantpur Junction](assets/screens/desktop/find-companions.webp) |
| Private plans that are not published as journeys. | Published journeys that fit a saved plan, ranked by a compatibility score. |

| Journey Watch | Smart Pools |
|---|---|
| ![Journey Watch alert: a suitable journey appeared](assets/screens/desktop/journey-watch.webp) | ![Confirmed Smart Pool of three travellers going to Bangalore Junction](assets/screens/desktop/smart-pools.webp) |
| A watched plan is re-checked in the background until its travel window ends. Alerts appear in the app; there is no push or email. | Compatible private plans can form a small group. Members stay anonymous to each other until everyone accepts. |

### Safety and account

| Safety centre | Profile | Preferences |
|---|---|---|
| ![Safety and privacy centre with check-ins and trusted contacts](assets/screens/desktop/safety-centre.webp) | ![Profile with completed trips and private details](assets/screens/desktop/profile.webp) | ![Preferences: theme, moving scenery, density and notifications](assets/screens/desktop/preferences.webp) |

### On a phone

| Home | Discover | Journey | Trip Room | Smart Pools |
|:-:|:-:|:-:|:-:|:-:|
| <img src="assets/screens/mobile/home.webp" alt="Home on a phone" width="170"> | <img src="assets/screens/mobile/discover.webp" alt="Discover stack on a phone" width="170"> | <img src="assets/screens/mobile/journey.webp" alt="Journey details on a phone" width="170"> | <img src="assets/screens/mobile/trip-room.webp" alt="Trip Room on a phone" width="170"> | <img src="assets/screens/mobile/smart-pools.webp" alt="Smart Pools on a phone" width="170"> |

<details>
<summary><b>Morning Meadow, the light theme</b></summary>
<br>

| Landing | Discover |
|---|---|
| ![Landing page in the Morning Meadow theme](assets/screens/light/landing.webp) | ![Discover list in the Morning Meadow theme](assets/screens/light/discover.webp) |

</details>

<details>
<summary><b>Quick Tour for guests</b></summary>
<br>

![Quick Tour: practising a join request with a fictional journey](assets/screens/desktop/quick-tour.webp)

Guests practise the loop with fictional data before signing up. Nothing in the tour is saved or sent.

</details>

## Route matching

Discover’s *On my way* search checks each journey’s **stored road route**, not straight-line distance. Your pickup and drop-off are projected onto the route in PostGIS (`ST_LineLocatePoint`): the drop-off must come after the pickup, both must lie within 1.5 km of the road, and the shared stretch must be at least 500 m. Each fit gets one label (*full route* or *on your way*) and an estimated time the journey passes your pickup.

| Accepted | | Rejected |
|---|---|---|
| ![Full-route match](assets/diagrams/match-full-route.svg) | ![On-your-way match](assets/diagrams/match-on-your-way.svg) | ![Opposite direction](assets/diagrams/match-opposite-direction.svg) |
| ![Joining along the way](assets/diagrams/match-join-along.svg) | ![Leaving early](assets/diagrams/match-leave-early.svg) | ![Detour too large](assets/diagrams/match-detour-rejected.svg) |

The Journey Planner ranks journeys for a saved plan differently: a weighted compatibility score (timing 35 %, destination 30 %, route overlap 25 %, preferences 10 %), shown as a percentage. It is a ranking aid, not a prediction. Rules, timing slack and public-transport limits are in [Route matching](docs/engineering/route-matching.md).

## Privacy

Identity is shared in stages, and each stage is a separate server response, not a hidden field.

| Before acceptance | After acceptance |
|---|---|
| ![A signed-in traveller outside the group sees animal identities](assets/screens/desktop/outsider-view.webp) | ![An accepted member sees the group by display name](assets/screens/desktop/member-view.webp) |
| The same journey, seen by a signed-in traveller outside the group. | Seen by an accepted member. |

| Who is looking | What Hopmigo shows them |
|---|---|
| A guest | Journey-scoped animal identities, departure window, seats, transport and coarse areas |
| A signed-in traveller | Animal identity, confirmed-email status, category, broad age range and approved trust indicators |
| The organizer, on a request | The requester’s animal identity and trust indicators |
| An accepted member | The group’s display names, the Trip Room and the fare estimate |
| Other travellers, at any stage | Never your email address, phone number, home PIN or home location |

These rules cover what **the platform** shows. Anything a person writes in a Trip Room, such as a phone number, is shared by that person with the group. A confirmed email shows that someone controls that inbox; it is **not** identity verification. Age and gender are self-declared. Organizers can limit a journey to students, one institution, or women (from the stored, self-declared profile); the server checks these limits at request and again at acceptance. More in [Safety and privacy](docs/security/safety-and-privacy.md).

## Hoppie

<p align="center">
  <img src="assets/motion/opening-animation.gif" alt="Opening animation: Hoppie hops in, becomes the Hopmigo mark, a route traces around it and the wordmark appears" width="460">
</p>

Hoppie is Hopmigo’s original rabbit guide: 70 raster poses, plus a rigged resting pose whose body and ears are separate layers. Everything below is in the current build.

<p align="center">
  <img src="assets/hoppie/poses.webp" alt="Twelve of Hoppie's poses: resting, happy, thinking, idea, wink, surprised, searching, new message, success, celebrating, stretching and asleep" width="100%">
</p>

| Contextual help | Drag anywhere |
|---|---|
| ![Hoppie answering how to accept a join request on the journey page](assets/hoppie/help.webp) | ![Hoppie dragged across Discover and back](assets/hoppie/drag.gif) |
| Answers come from a written help guide matched on the device. There is no AI model and no server call. An answer can link to the screen it describes. | Drag with a mouse or finger, or move with Alt + arrow keys. The position is saved on the device. |

| Small, Medium, Large | Awake, resting, asleep |
|---|---|
| ![Hoppie at three sizes](assets/hoppie/sizes.webp) | ![Hoppie awake, resting and asleep](assets/hoppie/states.webp) |

- **Poses and motion.** Expressions, blinks, ear twitches and hops with squash and stretch. Each pose is decoded before it is shown, so Hoppie never flashes blank.
- **Idle states.** After 75 seconds without interaction Hoppie rests; after 150 seconds it falls asleep, breathing. Any interaction wakes it through a stretch.
- **Preferences.** Show or hide, three sizes, animation *full*, *subtle* or *off*, and tips *normal*, *quiet* or *off*. The system reduced-motion setting holds Hoppie in still poses.
- **Courtesy.** Hoppie steps aside while a dialog is open and keeps clear of bottom navigation and the on-screen keyboard.
- **Opening animation.** Plays on the landing page once per session for signed-out visitors, and never under reduced motion.

More in [Hoppie](docs/product/hoppie.md).

## Design and interaction

- **Two living landscapes.** *Autumn Moonlight* (dark) and *Morning Meadow* (light) are SVG scenes with canvas layers for grass and leaves, animated with GSAP. One instance per theme is mounted once beside the routes, so moving between pages never restarts it. It pauses when the tab is hidden or the scene is off screen, under reduced motion or Data Saver, and can be switched off in Preferences.
- **Translucent surfaces** sit over the scenery and turn opaque when the system asks for reduced transparency.
- **Semantic tokens and one type scale.** Colour, spacing and radius come from tokens defined once per theme; Geist is the only typeface.
- **Responsive from 320 px to 4K** with container queries, safe-area insets and dynamic viewport units, 44 px touch targets and 16 px inputs on phones.
- **Stable navigation.** The shell stays mounted while routes fade in, scroll positions are restored on Back, and redirects replace history entries instead of adding them.

Implementation notes are in the [design system](docs/product/design-system.md) and the [interaction case study](docs/engineering/challenges.md#7-responsive-interaction-engineering).

## Architecture

```mermaid
flowchart TB
  V["Vercel<br/>static app and prerendered pages<br/>security headers · CSP"]
  U(["Browser<br/>React 19 app"])
  subgraph SB["Supabase · Mumbai"]
    direction LR
    A["Auth<br/>email codes"]
    F["SQL functions<br/>checks in every call"]
    D[("Postgres + PostGIS<br/>RLS on every public table")]
    R["Realtime<br/>private channels"]
    E["Edge Functions<br/>places · routes"]
    F --> D --> R
    E --> D
  end
  T["Cloudflare Turnstile"]
  G["Geoapify"]
  V --> U
  U -->|"email + token"| A
  U -->|"calls with session"| F
  R -->|"opaque change events"| U
  U -->|"search, route"| E
  A -->|siteverify| T
  E -->|"server-side key"| G
```

| Layer | Technology | Why |
|---|---|---|
| Interface | React 19, TypeScript (strict), React Router, Vite | Typed boundaries and route-level code splitting |
| Styling and motion | Tailwind CSS 4 with semantic tokens, Base UI, Motion, GSAP | Accessible primitives; shared motion presets that respect reduced motion |
| Maps | MapLibre GL JS, OpenFreeMap | Open vector tiles at no cost; only destination clusters are drawn |
| Data and rules | Supabase Postgres with PostGIS | Row-level security and route geometry in one place, so the database makes every access decision |
| Sign-in | Supabase Auth, Cloudflare Turnstile | Passwordless email codes behind a human check verified on the server |
| Server logic | Postgres functions, Supabase Edge Functions (Deno) | Third-party keys stay on the server; costly calls are budgeted |
| Hosting | Vercel, Supabase in Mumbai (`ap-south-1`) | Static delivery and data close to Indian users, on free plans |

The database is the authority. The browser holds only a publishable key and the user’s session, and every write goes through a function that re-checks identity, eligibility and membership. Realtime carries “something changed” events with no content, and clients refetch through the same checks. [Architecture](docs/engineering/architecture.md) has diagrams for the journey and request lifecycles, sign-in, identity disclosure, matching, location services, Realtime, authorisation, seat capacity, environments, moderation and deployment.

## Security

- **Row-level security on all 12 public tables**, with denied-access tests that use real JWTs for anonymous, unconfirmed, under-18, incomplete-profile, blocked, wrong-audience and non-member callers.
- **A small anonymous surface.** Without a session, five functions can be called: public journey cards, public route opportunities, institution search, PIN-area lookup and the app snapshot, which then returns an empty state. No table can be read directly without signing in.
- **Server-side eligibility.** Age 18+, confirmed email, a complete profile, audience limits, blocks, capacity and membership are checked in SQL. Interface filtering and client-editable JWT claims never grant access.
- **Race-safe acceptance** with ordered row locks and idempotency keys, so the last seat cannot be given twice.
- **Secrets stay on the server.** Service-role keys, the Geoapify key, SMTP settings and the Turnstile secret never appear in browser code. Each release build is scanned for secrets, and a deploy is refused if a page’s inline scripts don’t match its Content Security Policy.
- **No live location.** There is no GPS tracking; public views use coarse areas and rounded destination clusters.

**Not claimed:** no third-party audit or penetration test has been done, and passing tests do not prove the absence of vulnerabilities. Details in [Security architecture](docs/security/architecture.md) and [Authentication](docs/security/authentication.md).

## Engineering case studies

| Case study | In short |
|---|---|
| [Route-direction matching](docs/engineering/challenges.md#1-route-direction-matching) | Order along the stored road route, not distance to the endpoints |
| [Partial-route compatibility](docs/engineering/challenges.md#2-partial-route-compatibility) | Joining along the way and leaving early, only where the organizer allows it |
| [Privacy-preserving identity disclosure](docs/engineering/challenges.md#3-privacy-preserving-identity-disclosure) | One card, separate server projections; nothing fetched and then hidden |
| [Race-safe seat acceptance](docs/engineering/challenges.md#4-race-safe-seat-acceptance) | Locks, re-checks and idempotent retries for the last seat |
| [Protected Realtime](docs/engineering/challenges.md#5-protected-realtime) | Opaque invalidations on authorised topics, then a refetch through RLS |
| [Animated environmental rendering](docs/engineering/challenges.md#6-animated-environmental-rendering) | A landscape mounted once and paused when unseen |
| [Responsive interaction engineering](docs/engineering/challenges.md#7-responsive-interaction-engineering) | 320 px to 4K, measured rather than eyeballed |

Each one covers the problem, why the obvious approach fails, the approach, trade-offs, security and performance implications, and the evidence.

## Quality

Every figure says where it was measured. Lab numbers come from one machine; there is no real-user data.

| Check | Result | Where and when |
|---|---|---|
| Unit and component tests, lint, production build (`npm run check`) | 2,009 of 2,009 tests in 218 files; lint and build pass | Local, 2 Dec 2026 |
| Database assertion suites | 40 suites, over 1,400 assertions, real JWTs for denied access | Local stack |
| Signed-in end-to-end, including two simultaneous acceptances for the last seat | 55 of 55 | Isolated stack, 1 Dec 2026 |
| Identity privacy at the API (guest, non-member, member) | 19 of 19 | Demonstration stack, 30 Nov 2026 |
| Responsive geometry, 13 viewports from 320 px to 4K | 396 of 396 | Local stack, Chromium-based Edge, 30 Nov 2026 |
| Guest smoke suite | 180 of 180 | Production, 30 Nov 2026 |
| First contentful paint, Sign-in and Discover, Lighthouse mobile | 1.7–1.95 s (from 3.3–3.5 s) | Local production build, 1 Dec 2026 |
| Largest contentful paint, same screens | 5.0–5.7 s, above the 2.5 s target | Local production build, 1 Dec 2026 |
| Lighthouse mobile on the live guest pages: first paint / largest paint | 1.5–3.6 s / 2.6–5.8 s; no layout shift | Production, 2 Dec 2026 |

**Not verified:** physical phones, Firefox, an external security or accessibility audit, and load testing. Passing tests show the behaviour they check, not the absence of defects. Details in [Testing](docs/engineering/testing.md) and [Performance](docs/engineering/performance.md).

## Repository information

- **Showcase only.** This repository holds documentation, screenshots and diagrams. The application source code is private, so there are no install or run instructions.
- **Licence.** No licence is granted and all rights are reserved. You may view this repository on GitHub; reusing its text or artwork needs permission. Third-party names, marks and data attributions are in [NOTICE.md](NOTICE.md).
- **Security.** Please report problems privately as described in [SECURITY.md](SECURITY.md).
- **Contact.** [hopmigo.official@gmail.com](mailto:hopmigo.official@gmail.com). Never send passwords, sign-in codes or identity documents.
- **Independence.** Hopmigo is not affiliated with or endorsed by any university, institution or company named in examples, screenshots or place searches.
- **History.** [Changelog](CHANGELOG.md) · [Roadmap](docs/product/roadmap.md)

## Creator

Hopmigo is an independent product conceived, designed and built under the direction of **Sreehitha Madineedi**. Sreehitha made the product decisions, set the privacy, safety and security requirements, defined the architecture requirements and visual direction, tested each iteration and managed every release. The project combines product design, full-stack engineering, geospatial matching, privacy-first architecture and responsive interface design. It was built with AI-assisted development: much of the code, tests and documentation was written with **Claude Code** (Anthropic) under Sreehitha’s direction and review.
