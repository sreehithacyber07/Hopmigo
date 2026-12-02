# Engineering case studies

Seven problems that shaped Hopmigo. Each covers the problem, why the obvious approach fails, what was built, the trade-offs, the security and performance implications, and the evidence. “Evidence” names a test or measurement that exists. It shows the behaviour described; it does not prove the area is free of defects.

1. [Route-direction matching](#1-route-direction-matching)
2. [Partial-route compatibility](#2-partial-route-compatibility)
3. [Privacy-preserving identity disclosure](#3-privacy-preserving-identity-disclosure)
4. [Race-safe seat acceptance](#4-race-safe-seat-acceptance)
5. [Protected Realtime](#5-protected-realtime)
6. [Animated environmental rendering](#6-animated-environmental-rendering)
7. [Responsive interaction engineering](#7-responsive-interaction-engineering)

---

## 1. Route-direction matching

**Problem.** A traveller in Hebbal wants to reach the airport. A journey from Koramangala to the airport passes Hebbal on the way. A journey from the airport to Koramangala passes Hebbal too, going the other way. Only the first is useful.

**Why the obvious approach fails.** Comparing distances to a journey’s start and end (“both within 3 km”) says nothing about direction or road geometry. It accepts the opposite direction, misses travellers in the middle of a long route, and accepts points that are close as the crow flies but across an expressway with no exit.

**Approach.** Each journey stores its road route once, when it is planned. A search projects the pickup and drop-off onto that line with PostGIS `ST_LineLocatePoint`. The drop-off must come after the pickup, each point must be within 1.5 km of the road, and the shared stretch must be at least 500 m. Each fit gets one label (*full route*, *on your way* or *small detour*) and an estimated pass time rounded to 5 minutes. A corridor prefilter (`ST_DWithin` on the route lines) limits the exact check to at most 200 candidates, and at most 30 results are returned.

```mermaid
flowchart LR
  Q(["Pickup, drop-off, day"]) --> PF["Corridor prefilter<br/>at most 200 candidates"]
  PF --> PR["Project both points<br/>onto each stored route"]
  PR --> O{"Drop-off after pickup?<br/>Both within 1.5 km?<br/>Shared stretch ≥ 500 m?"}
  O -- no --> X["Not returned"]
  O -- yes --> L["One label + pass time<br/>at most 30 results"]
```

**Trade-offs.** A stored route is fixed when the journey is planned; a driver who takes a different road is not re-matched. Thresholds are constants, not tuned per city. Public-transport journeys allow only full-route and on-your-way fits, with no detours.

**Security and performance.** Results contain a label and general card fields, never another person’s points, place ids, route ids or addresses. Search is limited to signed-in eligible travellers, to dates up to 60 days ahead, and to 30 searches per 10 minutes per account. Routes come from the provider once per journey, so a search makes no third-party calls.

**Evidence.** SQL assertion suites (`matching`, `planner-routes`, `public-route-opportunities`) cover order, offset, segment length, labels and timing on a local stack. The [On my way screenshot](../../assets/screens/desktop/on-my-way.webp) shows three journeys from south Bengaluru that pass Hebbal on the way to the airport. A production route-match check passed 24 of 24 cases on 29 Nov 2026. Full rules: [Route matching](route-matching.md).

## 2. Partial-route compatibility

**Problem.** Some travellers want only part of a journey: join at Hebbal, or get off before the end. That fills seats, but an organizer may not want stops, and a fare split must not charge a short-hop traveller a full share.

**Why the obvious approach fails.** Accepting every partial fit by default surprises organizers with stops they did not agree to. Splitting a total fare equally overcharges partial travellers, and pro-rating by distance implies a precision the app does not have.

**Approach.** *Drop-offs on the way* is one switch per journey, off by default. With it off, only full-route fits are offered. With it on, joining along the way and leaving early are offered as *on your way* fits, and the organizer still approves every request. A request’s pickup and drop-off are stored privately with the fit. In an equal fare split, members who joined for part of the route get no automatic amount; the group agrees theirs in the Trip Room, and the total is divided in whole paise among the other members.

**Trade-offs.** The switch is coarse: an organizer cannot allow joining along the way but forbid leaving early. Leaving partial fares to the group is less automatic, but it avoids presenting a guess as a price.

**Security and performance.** Segment points live in a private table. The organizer, the requester and accepted members see them only as coarse area labels plus the fit; nobody receives the points.

**Evidence.** The `planner-routes` SQL suite posts journeys with the switch on and off and checks which fits are offered and what the snapshot exposes. The [match diagrams](route-matching.md#labels) show joining along the way and leaving early.

## 3. Privacy-preserving identity disclosure

**Problem.** A guest, a signed-in stranger, a requester and an accepted member all look at the same journey, and each may see different things. Names must stay hidden until acceptance.

**Why the obvious approach fails.** Fetching the full roster and hiding names in the component still sends them to the browser, where anyone can read the network response. Separate cards per viewer type drift apart over time.

**Approach.** The server builds a projection per viewer, and one card component renders whatever arrives. Guests receive a member count; the client turns it into journey-scoped animal identities seeded by a public reference and the seat number, so the same person appears as a different animal on every journey. Signed-in viewers receive the server’s anonymous aliases plus confirmed-email status, category, broad age range and approved trust indicators. Display names arrive only for accepted members. Email, phone number and home PIN are in no projection to other travellers.

```mermaid
flowchart LR
  DB[("Journey and roster")] --> G["Guest projection<br/>member count"]
  DB --> S["Signed-in projection<br/>aliases and trust indicators"]
  DB --> M["Member projection<br/>display names"]
  G & S & M --> C["One journey card"]
  N["Never projected<br/>email · phone · home PIN · precise location"]:::never
  classDef never stroke-dasharray: 4 4
```

**Trade-offs.** Each projection is maintained per audience, and every new field needs a decision about who receives it. Animal identities change per journey, so nobody can follow one person across journeys; that is intended.

**Security and performance.** Authorisation is decided in SQL, not in the interface. Losing membership removes the member projection on the next read. A confirmed email shows that someone controls an inbox; it is not identity verification.

**Evidence.** `qa-identity-privacy` signs in real sessions on the demonstration stack and reads raw API responses as a guest, a non-member and an accepted member: 19 of 19 checks passed. The [before and after screenshots](../../README.md#privacy) show one journey to an outsider and to a member.

## 4. Race-safe seat acceptance

**Problem.** Two requests for the last seat can be accepted at almost the same moment, or a traveller can withdraw while the organizer accepts. A flaky connection can send the same request twice.

**Why the obvious approach fails.** Checking `members < capacity` in the browser, or in a read followed by a separate write, leaves a gap in which both acceptances pass. Retrying a timed-out request without a key creates duplicates.

**Approach.** Acceptance runs in one database function. It takes a transaction advisory lock and then the journey row lock (`FOR UPDATE`) in a fixed order, and re-checks capacity, eligibility, blocks and route fit inside the same transaction before adding the member. Requests carry idempotency keys: a retry with the same payload returns the original result, and a retry with a different payload is refused. Each transport type has its own seat limit.

```mermaid
sequenceDiagram
  participant A as Organizer, tab A
  participant B as Organizer, tab B
  participant DB as Postgres
  A->>DB: accept(request 1)
  B->>DB: accept(request 2)
  Note over DB: A holds the lock
  DB->>DB: re-check: 1 place left, add member
  DB-->>A: accepted
  Note over DB: B gets the lock after A commits
  DB->>DB: re-check: journey full
  DB-->>B: refused
```

**Trade-offs.** Acceptances on one journey are serialised and wait briefly for each other. With groups of 2 to 12 including the organizer, the wait is not noticeable.

**Security and performance.** Eligibility is re-checked at acceptance, not only at request time, so a traveller who became blocked or ineligible in between is refused.

**Evidence.** The signed-in end-to-end suite includes a *concurrent last seat* scenario with competing real sessions on the isolated stack (55 of 55 steps passed on 1 Dec 2026). The `access` SQL suite asserts capacity limits and idempotent retries under real `anon` and `authenticated` roles.

## 5. Protected Realtime

**Problem.** Trip Room messages and request updates should appear live. A Realtime broadcast must never become a way to read data or bypass membership.

**Why the obvious approach fails.** Broadcasting row contents means anyone who can subscribe to that channel receives the data. Applying event payloads directly as state lets a forged event change what the interface shows.

**Approach.** Database triggers send opaque events (a topic and a kind) on private channels whose subscription is authorised by row-level security. The client treats an event only as a hint and refetches through the same RLS-protected functions; no payload is applied as state. When someone loses membership, the next refetch clears the Room.

**Trade-offs.** Each event costs a refetch, which is more traffic than applying a payload, in exchange for one authorisation path for live and loaded data.

**Security and performance.** Realtime messages carry no message text, location or contact data. A subscriber without membership is refused at the channel.

**Evidence.** The `realtime` SQL suite covers channel authorisation for members, non-members and removed members, and refused sends.

## 6. Animated environmental rendering

**Problem.** Both themes are living landscapes: a moonlit autumn night with drifting leaves, and a morning meadow with moving grass. They must not drain batteries, restart on every navigation, or distract people who prefer less motion.

**Why the obvious approach fails.** Mounting a full-screen animation inside each page restarts it on every route change and stacks work during transitions. Animating many DOM nodes on timers keeps the main thread busy, even in a background tab.

**Approach.** Each scene is an SVG landscape with canvas layers for grass, foliage and leaves, animated with GSAP. One scene instance is mounted beside the routes and never remounted, so moving between pages doesn’t restart it. It pauses when the tab is hidden (`visibilitychange`) or the scene is off screen (`IntersectionObserver`), and stays still under reduced motion, under Data Saver, or when *Moving scenery* is off in Preferences. Decorative scenes start only after the page has loaded and the browser is idle, so they never compete with the first screen.

**Trade-offs.** A permanently mounted scene uses memory even where it is mostly covered. Canvas layers are invisible to assistive technology, so they are marked decorative and carry no information.

**Security and performance.** No network data is involved. Motion uses transforms and opacity.

**Evidence.** Lighthouse lab runs of the guest pages ([Performance](performance.md)) and the dark screenshots in this repository. There is no automated frame-rate test.

## 7. Responsive interaction engineering

**Problem.** The app runs from 320 px phones to 4K monitors, in portrait and landscape, with notches, on-screen keyboards, user zoom, touch and keyboard.

**Why the obvious approach fails.** A few breakpoints checked by eye miss combinations: a sticky button under a phone’s home indicator, a 14 px input that makes iOS zoom, a target that is 40 px tall on one phone. `overflow: hidden` hides horizontal scrolling and also the content that caused it.

**Approach.** Container queries for components, `safe-area-inset` padding, dynamic viewport units, 44 px touch targets and 16 px inputs on phones, and no `overflow: hidden` to mask a bug. Hover styles apply only to hover-capable pointers. The app shell stays mounted while routes fade in, scroll positions are restored on Back, and redirects replace the history entry so Back never bounces. Hoppie avoids bottom navigation, the keyboard and dialogs, and its position depends only on its saved offset, not on scrolling.

**Trade-offs.** Measuring geometry in a real browser is slower than snapshot tests and needs a running stack. Firefox and physical devices are not part of the automated runs.

**Security and performance.** Nothing moves fixed elements from a scroll listener, which keeps layout work off the scroll path.

**Evidence.** `qa-responsive-geometry` measures every route on 13 viewports from 320 × 568 to 3840 × 2160 and fails on overflow, small targets, small phone inputs or off-screen fixed controls: 396 of 396 checks passed on 30 Nov 2026 in Chromium-based Edge. A Hoppie position suite checks that scrolling does not move it (54 checks, 29 Nov). No physical device was tested.
