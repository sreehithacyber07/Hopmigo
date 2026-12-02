# Safety and privacy

Hopmigo’s privacy model in one line: **people decide who learns their name, and Hopmigo never shows other travellers their contact details or where they live.** The rules below are enforced by the database, not by hiding things in the interface.

## Identity is shared in stages

| Stage | What other travellers see |
|---|---|
| Guest browsing | A member count shown as journey-scoped animals (a different animal on every journey), departure window, seats, transport and coarse areas |
| Signed in, not a member | Server-issued anonymous aliases (animal identity), confirmed-email status, category, broad age range and approved trust indicators |
| Request sent | The organizer sees the requester’s animal identity and trust indicators only |
| Accepted member | Names of the group’s members, the Trip Room and the fare estimate |
| Never shown to other travellers | Email address, phone number, home PIN or home location, legal name, verification documents |

The same journey therefore looks different to the organizer, an accepted member and a signed-in non-member: each receives a separate projection from the server, and nothing is hidden only in the interface.

## Location privacy

- No live GPS tracking and no precise positions in any shared view.
- Public maps show destination clusters only, with coordinates rounded and never for private places.
- Map pins keep the exact selected point for their owner. Other travellers see “Arrange in Trip Room” for a private pickup and a coarse area for places.
- Home areas are coarse (PIN-level) and used only for the owner’s own distance filter.

## Verified at the API, not in the UI

A read-only privacy check (`qa-identity-privacy`) runs against the demonstration stack with real sessions and checks the raw API responses:

| Caller | Check | Result |
|---|---|---|
| Guest | Public journeys, route opportunities: no names, usernames, emails, phones, home PINs or fares | Pass |
| Guest | Cannot read profiles, members, messages, requests or trips tables directly | Pass |
| Signed-in non-member | Trip snapshot exposes no member names; cannot list members or read the Trip Room; profiles return only their own row | Pass |
| Accepted member | Sees the other members’ names; never another member’s email; home PIN and phone appear only on their own profile; can read their own Trip Room | Pass |

19 of 19 checks passed on 30 Nov 2026.

## Safety tools

- **Blocking** removes the other person from discovery and requests in both directions.
- **Reporting** from a profile or Trip Room, a reviewer queue, proportionate outcomes and one appeal per decision. The reported person sees only the general reason.
- **Trusted contacts** and optional private **check-ins** for a journey.
- **Audience restrictions** — students only, same institution, women only (from the stored, self-declared profile gender) — enforced on the server at request and acceptance.
- **Honest limits.** The app states that Hopmigo is not an emergency service, provides no live tracking or emergency monitoring, does not supply vehicles or drivers, takes no payments and cannot guarantee anyone’s conduct. In an emergency in India, call 112.

## What people share themselves

These rules cover what the platform shows. Anything a person writes in a Trip Room or Smart Pool chat, such as a phone number or a meeting point, is shared by that person with the group. Hopmigo cannot un-share it.

## Not claimed

- Age and gender are self-declared, not checked against government ID. A confirmed email is not identity verification.
- No third-party security audit or penetration test has been performed.
- No staffed support team or guaranteed response time exists yet.
