# Route matching

Hopmigo matches a traveller to a journey only if the traveller's trip fits along the journey's **stored road route**. A pickup and drop-off that are merely close to the journey's endpoints, as the crow flies, are not enough.

## The fit test

For a pickup **P** and a drop-off **D**, the database:

1. projects both points onto the journey's route line (`ST_LineLocatePoint` in PostGIS);
2. requires D to come **after** P along the route, or the fit is rejected as "other way";
3. requires each point to be **at most 1,500 m** from the route, or the fit is rejected as "too far";
4. requires the shared segment to be **at least 500 m** long, or the fit is rejected as "too short".

## Labels

Each accepted fit gets exactly one label:

| Label | Rule |
|---|---|
| **Full-route match** | P within 1 km of the journey's start and D within 1 km of its end |
| **On-your-way match** | Both points within 300 m of the route. This covers joining along the way and leaving early. |
| **Small detour** | Any other accepted fit. An approximate detour is shown only when it can be computed. |

The detour estimate is `ceil(2 × offsets × 1.3 / 100) × 100` metres, timed at the route's own average speed (at least 2 m/s).

![Full route](../../assets/diagrams/match-full-route.svg)
![On your way](../../assets/diagrams/match-on-your-way.svg)
![Join along](../../assets/diagrams/match-join-along.svg)
![Leave early](../../assets/diagrams/match-leave-early.svg)
![Opposite direction](../../assets/diagrams/match-opposite-direction.svg)
![Detour rejected](../../assets/diagrams/match-detour-rejected.svg)

## Timing

The time the journey passes the pickup is estimated as departure + (position along the route × route duration), rounded to 5 minutes. When the traveller gives a time, the slack is 30 minutes plus the journey's own flexibility:

- within the slack: compatible;
- within the slack plus 60 minutes: shown as "Timing needs confirmation";
- beyond that: rejected.

## Modes and host choices

- **Public transport** allows only full-route and on-your-way fits, with no detours. It is labelled "Meet at shared stops".
- **Drop-offs on the way** is a single switch for the host, off by default. With it off, only full-route fits are offered. The host still approves every request.

## What the search never returns

Route Discover returns general journey cards and one label. It never returns another person's place ids, map points, route ids or street addresses. Searches are limited to signed-in, eligible travellers, to dates from today to 60 days ahead, and to 30 searches per 10 minutes per account. Guests get a reduced version that returns only general labels.

## Why it is fast

A geometric prefilter (`ST_DWithin` on the route lines) cuts the candidates to at most 200 before the exact fit runs. Results are capped at 30 and ranked by fit, then timing, detour and departure. Routes come from the provider once, when a journey is planned, and are stored. No provider call is made per candidate.

## Journey Planner compatibility score

*Find companions* in the Journey Planner ranks published journeys for a **saved private plan**. It uses the same route geometry, but shows a single weighted score as a percentage:

| Part | Weight |
|---|---|
| Timing | 35 % |
| Destination | 30 % |
| Route overlap | 25 % |
| Preferences | 10 % |

The score is rounded to a whole number. It is a ranking aid within one person’s results, not a prediction that a trip will work out. Smart Pools use a similar pairwise score, shown as *group compatibility*.
