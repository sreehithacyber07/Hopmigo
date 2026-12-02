# Features

Everything below is built and running in production unless it says otherwise. The [roadmap](roadmap.md) lists what is not built.

## Discover

- Published journeys near your coarse home area, within 2, 5, 10 or 25 km.
- **Destination** search and **On my way** search (pickup and drop-off along a route), sharing one journey date.
- **Stack**, **List** and **Map** views. The map shows destination clusters only, never people or live positions.
- Filters for date, transport, audience and departure order.
- One journey card for everyone: guests and signed-in travellers see the same layout, filled only with what they are allowed to see.
- Guests can browse journeys and practise the loop before signing up.

![Discover list](../../assets/screens/desktop/discover-list.webp)

## Post a journey

- A four-step form: where, when, preferences, review and post.
- Pickup and destination from place search or a pin on the map. A pin keeps the exact selected point and is named from reverse geocoding without moving it.
- Group sizes from 2 to 12, transport type, departure flexibility and optional part-route joining.
- Audience options: anyone, students only, same institution, and a separate women-only option based on the traveller’s stored profile.

## Match and request

- Route matching on stored road geometry: full route, on your way, or a small detour; opposite directions and large detours are rejected. See [Route matching](../engineering/route-matching.md).
- A request shows an animal identity and trust indicators only.
- The organizer accepts or declines; capacity, eligibility and blocks are re-checked on the server at acceptance.

## Journey details

- Status pill, labelled pickup and destination, departure, flexibility, transport and group size.
- A capacity bar that shows accepted and pending places.
- Optional fare estimate: total, your current share and the per-person share at full capacity, in whole paise.
- *Who can join* and *Trip alerts* rows; *Your travel group*; incoming requests with an empty state.
- Organizer actions: Start journey, Edit trip, Manage trip.

![Journey details](../../assets/screens/desktop/journey-details.webp)

## Trip Room

- A private, real-time group chat for accepted members only.
- Quick replies for the day of travel (“I’m here”, “5 mins”, “Booked cab”, “On my way”).
- Group status, readiness, safety check-ins and the fare estimate beside the conversation.

![Trip Room](../../assets/screens/desktop/trip-room.webp)

## Planning ahead

- **Journey Planner:** private plans that are not published as journeys.
- **Find companions:** published journeys that fit a saved plan, ranked by a compatibility score shown as a percentage (timing 35 %, destination 30 %, route overlap 25 %, preferences 10 %). The score is a ranking aid, not a prediction.
- **Journey Watch:** a watched plan is re-checked in the background every 10 seconds until its travel window ends. Matches appear as in-app alerts; there is no push notification or email.
- **Smart Pools:** with *Suggest groups* on, compatible plans (2 to 4 people, departures within 2 hours, overlapping windows) can be proposed as a small group. Members stay anonymous until everyone accepts, and a proposal expires after 30 minutes. A confirmed pool has its own chat.

![Smart Pools](../../assets/screens/desktop/smart-pools.webp)

## Inbox and trips

- Inbox with Trip Rooms, requests and updates; there are no direct messages.
- Upcoming, requests, needs attention and past journeys, with history.

## Safety and privacy

- Staged identity reveal, blocking, reporting, a reviewer queue and one appeal per decision.
- Trusted contacts and optional private check-ins.
- An in-app safety centre that states the limits plainly: no live tracking, no emergency monitoring. In an emergency in India, call 112.

See [Safety and privacy](../security/safety-and-privacy.md).

## Accounts

- Passwordless email sign-in with a visible human check. See [Authentication](../security/authentication.md).
- Profile, preferences (theme, density, notifications), data download and account deletion.

## Public site

- Home, How Hopmigo works, an interactive Quick Tour with fictional practice data, Safety & privacy, Help, Contact, Account & data and Policies.
- Pre-rendered pages with metadata, sitemap and structured data.

## Hoppie

Hoppie is Hopmigo’s original rabbit guide. It answers questions from a written help guide on the device, can be dragged anywhere, comes in three sizes, can be slowed or hidden, and steps aside while a dialog is open. See [Hoppie](hoppie.md).

## Responsive and accessible

- Layouts from 320 px phones to 4K screens, using container queries, safe areas and dynamic viewport units.
- 44 px minimum touch targets, 16 px inputs on phones, visible keyboard focus, reduced motion and reduced transparency support.
- A collapsible sidebar with tooltips on desktop, a bottom bar on phones.
