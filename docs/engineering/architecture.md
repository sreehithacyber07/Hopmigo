# Architecture

Hopmigo is a single-page React app served as static files from Vercel, backed by one Supabase project in Mumbai. The database is the source of truth and the place where every authorisation decision is made. The browser holds only a publishable key and the signed-in user's session.

The system overview is in the [README](../../README.md#architecture). The nine diagrams below cover the main flows.

## 1. Journey lifecycle

```mermaid
stateDiagram-v2
  [*] --> Active: host posts a journey
  Active --> Active: requests arrive, host accepts or declines
  Active --> Completed: the group travels and completes
  Active --> Cancelled: host cancels
  Active --> Expired: departure passes without the journey starting
  Completed --> [*]
  Cancelled --> [*]
  Expired --> [*]
```

A journey has four stored states: active, completed, cancelled and expired. Whether it is full is computed from accepted members and capacity, and is not a separate state. Starting the journey freezes its roster and fare estimate.

## 2. Request and acceptance

```mermaid
sequenceDiagram
  actor T as Traveller
  participant DB as Postgres (RPC)
  actor H as Host
  T->>DB: request(journey, pickup, drop-off)
  DB->>DB: eligibility (18+, confirmed email, profile, audience, blocks)
  DB->>DB: route fit on the stored road route
  DB-->>T: pending (idempotent on retry)
  DB-->>H: opaque "requests changed" event
  H->>DB: accept(request)
  DB->>DB: lock journey row, re-check capacity, eligibility and fit
  DB-->>H: member added
  DB-->>T: Trip Room opens; identity reveal for accepted members
```

## 3. Sign-in with the human check

```mermaid
sequenceDiagram
  actor U as Visitor
  participant App as Hopmigo app
  participant TS as Cloudflare Turnstile
  participant Auth as Supabase Auth
  U->>App: enter email
  App->>TS: render visible check
  TS-->>App: one-time token
  App->>Auth: request sign-in code (email + token)
  Auth->>TS: siteverify (server-side secret)
  TS-->>Auth: valid / invalid
  Auth-->>U: code sent by email (only if valid)
  U->>App: enter code
  App->>Auth: verify code
  Auth-->>App: session
```

## 4. Identity reveal stages

```mermaid
flowchart LR
  A["Browsing<br/>animal identity, category,<br/>age range, trust indicators"] --> B["Request pending<br/>still anonymous"]
  B --> C["Accepted member<br/>name and approved profile<br/>inside the Trip Room"]
  N["Never shown to other travellers<br/>email · phone · home area · precise location"]
```

## 5. Route Discover pipeline

```mermaid
flowchart TD
  Q["Pickup + drop-off + day"] --> E{"Signed in and eligible?<br/>rate limit 30 / 10 min"}
  E -- no --> X["Refused"]
  E -- yes --> P["Prefilter: ST_DWithin on route lines<br/>(at most 200 candidates)"]
  P --> F["Exact fit per candidate:<br/>project points, check order,<br/>offset ≤ 1.5 km, segment ≥ 500 m"]
  F --> T["Timing: pass time vs requested time"]
  T --> R["Rank: fit, timing, detour, departure<br/>(at most 30 results)"]
  R --> O["Return general cards + one label<br/>no points, place ids or addresses"]
```

## 6. Authorisation layers

```mermaid
flowchart TD
  C["Client request with JWT"] --> RLS["Row-level security<br/>on every exposed table"]
  C --> RPC["Public RPC (invoker)"]
  RPC --> PRIV["Private helper<br/>fixed search_path"]
  PRIV --> CHK["Stored-profile checks:<br/>age, email, profile, audience,<br/>blocks, membership, capacity"]
  CHK --> LOCK["Ordered row locks<br/>+ idempotency keys"]
  LOCK --> W["Write"]
  RLS --> RD["Read only what the caller may see"]
```

## 7. Realtime invalidation

```mermaid
sequenceDiagram
  participant DB as Postgres
  participant RT as Realtime (private topic)
  participant C as Member's browser
  DB->>DB: committed change (message, request, edit)
  DB->>RT: opaque event {topic, kind}
  RT->>C: event (channel authorised by RLS)
  C->>DB: refetch snapshot through RLS
  DB-->>C: only what the member may see
```

Realtime messages carry no message text, location or contact data. Losing membership clears the Room on the next refetch.

## 8. Deployment and environments

```mermaid
flowchart LR
  subgraph Local
    L1["Vite dev server"] --> L2["Local Supabase stack<br/>+ captured mailbox"]
  end
  subgraph Production
    V["Vercel project<br/>hopmigo.vercel.app"] --> S["Supabase project (Mumbai)"]
  end
  subgraph Beta["Invitation-only beta (separate)"]
    VB["Separate static host"] --> SB["Separate Supabase project"]
  end
  D["Deploy script:<br/>build → secret scan → CSP hash check →<br/>preview → promote"] --> V
```

Each environment has its own database. Demo data and fictional identities never reach the production or beta projects.

## 9. Moderation and appeals

```mermaid
flowchart TD
  R["Traveller reports someone<br/>(profile or Trip Room)"] --> Q["Reviewer queue"]
  Q --> D{"Reviewer decision"}
  D --> N["No violation /<br/>not enough information"]
  D --> W["Warning"]
  D --> RS["Restriction<br/>(1–3,650 days or no end date)"]
  D --> M["Report found malicious"]
  RS --> A["One appeal per decision<br/>(20–1,000 characters)"]
  A --> AD["A reviewer decides with a written reason.<br/>Reviewers cannot decide their own appeal."]
```

A restricted account keeps Settings, blocking and its appeal. The person sees the general reason only. They never see who reported them, the report text or the reviewer's notes.
