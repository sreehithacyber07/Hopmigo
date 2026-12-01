# Engineering challenges

## 1. Route-aware matching that stays private

**Problem.** "Near the start and near the end" is a poor test for sharing a ride. Someone can be close to both ends and still be travelling the opposite way, or be 3 km off the road.

**Approach.** Each journey stores its road route once, when it is planned. A traveller's pickup and drop-off are projected onto that line in PostGIS, and the fit is checked for order, offset and segment length. A cheap `ST_DWithin` prefilter keeps the exact check to at most 200 candidates. Results carry one label, never coordinates. See [ROUTE_MATCHING.md](route-matching.md).

## 2. Race-safe acceptance

**Problem.** Two hosts' actions, or a host and a withdrawing traveller, can collide. Capacity must never be exceeded, and a retried request must not create a duplicate.

**Approach.** Acceptance takes a global action lock and the journey's row lock, then re-checks capacity, eligibility and route fit inside the transaction. Requests carry idempotency keys: a retry with the same payload returns the original result, and a retry with a different payload is refused. Competing sessions are exercised in real-JWT race tests.

## 3. Realtime that is never trusted

**Problem.** Live chat and request updates need Realtime, but a broadcast message must never become a way to read or grant data.

**Approach.** Database triggers emit opaque events ("this topic changed") on private, RLS-authorised channels. Clients respond by refetching through the same row-level security. No event payload is applied as state, and losing membership clears the Room on the next refetch.

## 4. A mascot that stays put

**Problem.** Hoppie, the floating guide, drifted while the page scrolled and could not be dragged past the middle of the screen.

**Root causes.**
- A scroll listener lifted the mascot whenever page content approached it, so it moved with the scroll.
- The drag bounds were computed from half the viewport width.

**Fix.** The positioning wrapper now depends only on the saved offset, fixed bottom navigation, the on-screen keyboard and open dialogs. Animation runs on an inner layer. The drag bounds cover the whole viewport, and the toolbar opens towards the open side of the screen. A browser test measures the bounding box before and after ordinary, rapid and sideways scrolling on desktop, tablet and phone.

## 5. Honest interface copy

**Problem.** Interface copy drifts from what the server enforces. One example: an appeal screen said "a different reviewer decides", but the server only prevents reviewers deciding their own appeal.

**Approach.** Safety and moderation copy is checked against the database functions before release, and written design rules require truthful counts and capabilities. Where something isn't built, such as staffed support or SMS alerts, the app says so.

## 6. Free-tier operation

**Problem.** The public release runs at no cost. Place search and routing come from a provider with daily credit limits.

**Approach.** Provider calls are made only by a server function, with database-enforced daily and per-user budgets, a separate guest budget, short-lived caches and route reuse. Budgets fail closed with a clear retry message, and the app never invents a route.

## 7. One journey card for every viewer

**Problem.** Guests, signed-in strangers, requesters and members all look at the same journey, but each may see different things. Two separate cards drifted apart, and hiding fields with CSS would still have sent private data to the browser.

**Approach.** One card component renders whatever the server returns for *this* viewer. Guests receive only a member count, which the client turns into journey-scoped animal identities seeded by a public reference and seat number, so the same person shows a different animal on every journey. Signed-in viewers receive the server’s anonymous aliases; their own row shows their chosen name. Nothing private is fetched and then hidden.

## 8. Responsive layout without hacks

**Problem.** The app runs from 320 px phones to 4K monitors, in portrait and landscape, with notches, on-screen keyboards and user zoom.

**Approach.** Container queries for components, safe-area insets and `dvh` units, 44 px targets and 16 px phone inputs, with no `overflow: hidden` used to mask a bug. A Playwright geometry suite measures every route on 13 viewports and fails on overflow, small targets, small inputs or off-screen fixed controls.
