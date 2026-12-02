# Architecture

Hopmigo is a React single-page app served as static files from Vercel, backed by one Supabase project in Mumbai. The database is the authority: every authorisation decision is made in SQL. The browser holds only a publishable key and the signed-in user’s session.

All diagrams use the same conventions: rounded nodes are people or entry points, rectangles are steps, cylinders are stored data, diamonds are decisions, and dashed outlines mark things that are never shared or that live in a separate environment. They use GitHub’s default Mermaid theme, so they follow your light or dark setting.

**Contents**

1. [System overview](#1-system-overview)
2. [Layers](#2-layers)
3. [Sign-in: email codes and Turnstile](#3-sign-in-email-codes-and-turnstile)
4. [Location search and routing](#4-location-search-and-routing)
5. [Matching pipeline](#5-matching-pipeline)
6. [Journey lifecycle](#6-journey-lifecycle)
7. [Request and acceptance](#7-request-and-acceptance)
8. [Identity disclosure](#8-identity-disclosure)
9. [Planning ahead: Journey Watch and Smart Pools](#9-planning-ahead-journey-watch-and-smart-pools)
10. [Realtime](#10-realtime)
11. [Database authorisation](#11-database-authorisation)
12. [Concurrent capacity](#12-concurrent-capacity)
13. [Environment separation](#13-environment-separation)
14. [Moderation and appeals](#14-moderation-and-appeals)
15. [Deployment](#15-deployment)

## 1. System overview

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

Map tiles come straight from OpenFreeMap to the browser.

## 2. Layers

| Layer | What runs there | What it may decide |
|---|---|---|
| **Browser** | React 19 app, prerendered public pages and guest first screens | Presentation only. It never decides who may see or do something. |
| **Vercel** | Static files, rewrites, security headers, per-page Content Security Policy | Nothing about users; no server code runs here |
| **Supabase Auth** | Passwordless email codes, sessions, Turnstile verification | Who the caller is |
| **SQL functions** | Every write and every privacy-sensitive read | Eligibility, membership, capacity, identity disclosure |
| **Postgres + PostGIS** | Tables with row-level security, stored road routes, route fit | What each role can read at all |
| **Realtime** | Private channels authorised by RLS | Only *that* something changed |
| **Edge Functions** | `locations` (search, reverse geocoding, routing) and `institution-proof` | Provider budgets; holds third-party keys |
| **Scheduled jobs** | `pg_cron`: Journey Watch and Smart Pools every 10 seconds, safety check-ins every minute, retention | Background work, within short statement timeouts |

## 3. Sign-in: email codes and Turnstile

```mermaid
sequenceDiagram
  actor V as Visitor
  participant App as Hopmigo app
  participant TS as Cloudflare Turnstile
  participant Auth as Supabase Auth
  V->>App: enter email
  App->>TS: show the human check
  TS-->>App: one-time token
  App->>Auth: request a sign-in code (email + token)
  Auth->>TS: siteverify with the server-side secret
  TS-->>Auth: valid or invalid
  Auth-->>V: code by email, only if valid
  V->>App: enter the code
  App->>Auth: verify
  Auth-->>App: session
```

There are no passwords. A session proves control of an email inbox; it does not verify identity. Being signed in is not enough to use the app: the database also requires a confirmed email, an adult birth date and a complete profile. Local development uses Turnstile’s official test keys and a captured local mailbox, so it cannot send real mail through the hosted project.

## 4. Location search and routing

```mermaid
flowchart LR
  Q(["Search text or map pin"]) --> EF["locations Edge Function<br/>checks the session"]
  EF --> B{"Within daily and<br/>per-user budget?"}
  B -- no --> L["Clear 'try again later'<br/>no invented results"]
  B -- yes --> C{"Cached?"}
  C -- yes --> P["Places"]
  C -- no --> G["Geoapify"] --> K[("Short-lived cache")] --> P
  P --> RT["Route between two places<br/>stored once per journey"]
```

Only the Edge Function holds the Geoapify key. Guests share a separate budget. A journey’s road route is fetched once, when it is planned, and stored; searches and matching never call the provider per candidate.

## 5. Matching pipeline

```mermaid
flowchart TD
  Q(["Pickup + drop-off + day"]) --> E{"Signed in and eligible?<br/>30 searches per 10 min"}
  E -- no --> X["Refused"]
  E -- yes --> P["Corridor prefilter on route lines<br/>at most 200 candidates"]
  P --> F["Exact fit per candidate<br/>order · offset ≤ 1.5 km · stretch ≥ 500 m"]
  F --> T["Timing: estimated pass time<br/>against the requested time"]
  T --> R["Rank by fit, timing, detour, departure<br/>at most 30 results"]
  R --> O["General cards + one label<br/>no points, place ids or addresses"]
```

Rules and thresholds: [Route matching](route-matching.md).

## 6. Journey lifecycle

```mermaid
stateDiagram-v2
  [*] --> Active: organizer posts
  Active --> Active: requests, accept or decline
  Active --> Completed: the group travels and closes it
  Active --> Cancelled: organizer cancels
  Active --> Expired: departure passes without a start
  Completed --> [*]
  Cancelled --> [*]
  Expired --> [*]
```

There are four stored states. “Full” is computed from accepted members and capacity, not stored. Departure closes new joining; starting the journey freezes the roster and the fare estimate.

## 7. Request and acceptance

```mermaid
sequenceDiagram
  actor T as Traveller
  participant DB as Postgres functions
  actor O as Organizer
  T->>DB: request (journey, pickup, drop-off, idempotency key)
  DB->>DB: eligibility: 18+, confirmed email, profile, audience, blocks
  DB->>DB: route fit on the stored road route
  DB-->>T: pending (a retry returns the same result)
  DB-->>O: opaque "requests changed" event
  O->>DB: accept
  DB->>DB: lock, then re-check capacity, eligibility and fit
  DB-->>O: member added
  DB-->>T: Trip Room opens, names shown to the group
```

## 8. Identity disclosure

```mermaid
flowchart LR
  A["Browsing<br/>animal identity · category ·<br/>age range · trust indicators"] --> B["Request pending<br/>still anonymous"]
  B --> C["Accepted member<br/>display names in the group"]
  N["Never shown to other travellers<br/>email · phone · home PIN · precise location"]:::never
  classDef never stroke-dasharray: 4 4
```

Each stage is a separate server projection, so hidden data is never sent and then hidden. Case study: [Privacy-preserving identity disclosure](challenges.md#3-privacy-preserving-identity-disclosure).

## 9. Planning ahead: Journey Watch and Smart Pools

```mermaid
flowchart TD
  P(["Private plan<br/>not published"]) --> W{"Journey Watch on?"}
  W -- yes --> J["Checked every 10 s by pg_cron<br/>until the travel window ends"]
  J --> AL["In-app alert:<br/>a suitable journey appeared"]
  P --> SP{"Suggest groups on?"}
  SP -- yes --> F["Find 2–4 compatible plans<br/>departures within 2 hours,<br/>overlapping windows, every pair compatible"]
  F --> PR["Proposal, anonymous<br/>30 minutes to respond"]
  PR --> ALL{"Everyone accepts?"}
  ALL -- yes --> G["Smart Pool with its own chat"]
  ALL -- no --> E["Expires; nobody is identified"]
```

Alerts appear in the app only; there is no push notification or email.

## 10. Realtime

```mermaid
sequenceDiagram
  participant DB as Postgres
  participant RT as Realtime, private topic
  participant C as Member's browser
  DB->>DB: committed change
  DB->>RT: opaque event {topic, kind}
  RT->>C: event, channel authorised by RLS
  C->>DB: refetch through the same checks
  DB-->>C: only what this member may see
```

Events carry no message text, location or contact data. Losing membership clears the Room on the next refetch. Case study: [Protected Realtime](challenges.md#5-protected-realtime).

## 11. Database authorisation

```mermaid
flowchart TD
  C(["Call with session JWT"]) --> RLS["Row-level security<br/>on all 12 public tables"]
  C --> F["Public function"]
  F --> H["Private helper<br/>fixed search_path"]
  H --> CH["Stored-profile checks<br/>age · email · profile · audience ·<br/>blocks · membership · capacity"]
  CH --> OK{"All pass?"}
  OK -- no --> X["Refused"]
  OK -- yes --> W["Read or write"]
  RLS --> RD["Only rows the caller may see"]
```

Checks use stored profile data, never client-editable JWT claims. Without a session, five functions can be called (public journey cards, public route opportunities, institution search, PIN-area lookup and the app snapshot, which then returns an empty state), and no table can be read directly. Denied-access tests run with real JWTs for anonymous, unconfirmed, under-18, incomplete-profile, blocked, wrong-audience and non-member callers.

## 12. Concurrent capacity

```mermaid
flowchart LR
  A(["Accept"]) --> L1["Transaction advisory lock"] --> L2["Journey row lock"]
  L2 --> RC{"Re-check capacity,<br/>eligibility, blocks, fit"}
  RC -- ok --> M["Add member, commit"]
  RC -- no --> X["Refused, nothing written"]
```

Locks are always taken in the same order, so concurrent actions on one journey queue rather than deadlock. Case study: [Race-safe seat acceptance](challenges.md#4-race-safe-seat-acceptance).

## 13. Environment separation

```mermaid
flowchart LR
  subgraph Local["Local development"]
    L1["Vite dev server"] --> L2[("Local Supabase<br/>captured mailbox")]
  end
  subgraph Demo["Isolated demonstration stack"]
    D1["Same app"] --> D2[("Fictional travellers only")]
  end
  subgraph Prod["Production"]
    V["hopmigo.vercel.app"] --> S[("Supabase project<br/>Mumbai")]
  end
  subgraph Beta["Invitation-only beta"]
    VB["Separate host"] --> SB[("Separate Supabase project")]
  end
  class Beta sep
  classDef sep stroke-dasharray: 4 4
```

Each environment has its own database. Development data, demonstration data and fictional identities never reach production or the beta. Every screenshot in this repository comes from the isolated demonstration stack.

## 14. Moderation and appeals

```mermaid
flowchart TD
  R(["Report from a profile<br/>or a Trip Room"]) --> Q["Reviewer queue"]
  Q --> D{"Reviewer decision"}
  D --> N["No violation or<br/>not enough information"]
  D --> W["Warning"]
  D --> RS["Restriction<br/>1–3,650 days or no end date"]
  D --> M["Report found malicious"]
  RS --> A["One appeal per decision"]
  A --> AD["Decided by a reviewer with a written reason;<br/>reviewers cannot decide their own appeal"]
```

A restricted account keeps Settings, blocking and its appeal. The person sees the general reason only, never who reported them, the report text or the reviewer’s notes. There is no staffed round-the-clock support, and the app says so.

## 15. Deployment

```mermaid
flowchart LR
  C(["npm run check<br/>lint · tests · build"]) --> B["Production build<br/>secret scan · CSP hash check"]
  B --> P["Vercel preview<br/>checked in a browser"]
  P --> A{"Owner approves?"}
  A -- yes --> PR["Promote to production"]
  A -- no --> X["Stays a preview"]
  PR --> S["Guest smoke test on production"]
  PR -.-> RB["Previous deployment kept<br/>for instant rollback"]
```

Database changes are additive migrations, applied only with explicit approval, after a dry run and with a written rollback. Details: [Deployment](deployment.md).
