# Database design (sanitised)

This diagram shows the main entities and how they relate. It is deliberately simplified. Most columns are left out, and nothing in it identifies a person or a place. All exposed tables have row-level security. Tables in the `private` schema can't be read or written by clients; they are reached only through server functions that check the caller first.

```mermaid
erDiagram
  PROFILES ||--o{ TRIPS : hosts
  PROFILES ||--o{ TRIP_REQUESTS : sends
  TRIPS ||--o{ TRIP_REQUESTS : receives
  TRIPS ||--o{ TRIP_MEMBERS : has
  PROFILES ||--o{ TRIP_MEMBERS : joins
  TRIPS ||--o{ MESSAGES : "Trip Room"
  TRIP_MEMBERS ||--o{ MESSAGES : writes
  PROFILES ||--o{ USER_BLOCKS : blocks
  PROFILES ||--o{ REPORTS : files
  TRIP_REQUESTS ||--o| REQUEST_SEGMENTS : "pickup/drop-off fit (private)"
  TRIPS }o--|| GEO_ROUTES : "stored road route (private)"
  PROFILES ||--o{ SAFETY_CONTACTS : "trusted contacts (private)"
  PROFILES ||--o{ ACCOUNT_RESTRICTIONS : "moderation (private)"
  ACCOUNT_RESTRICTIONS ||--o| RESTRICTION_APPEALS : "one appeal"
  PROFILES ||--o{ POLICY_ACCEPTANCES : "terms and privacy (private)"

  PROFILES {
    uuid id PK
    text avatar_id "animal avatar"
  }
  TRIPS {
    uuid id PK
    uuid creator_id FK
    timestamptz departure_at
    int capacity "2 to 12, host included"
    bool women_only
    text status "active, completed, cancelled, expired"
  }
  TRIP_REQUESTS {
    uuid id PK
    uuid trip_id FK
    uuid requester_id FK
    text status "pending, accepted, declined, withdrawn"
  }
  TRIP_MEMBERS {
    uuid trip_id FK
    uuid user_id FK
    text role "creator / member"
  }
  MESSAGES {
    bigint sequence
    uuid trip_id FK
    uuid sender_id FK
  }
```

## Notes

- **Public projections are views over these tables, not the tables themselves.** Discovery reads a coarse origin area, the destination, the departure time, capacity and anonymous identities. It never reads home areas or precise points.
- **Money** is stored as whole paise. It is an estimate only; Hopmigo never processes a payment.
- **Retention:** route segments for requests are deleted 30 days after departure, and 7 days after a journey is cancelled or expired, or after a request is declined or withdrawn.
- The schema has grown through 99 forward-only migrations. Rollback scripts exist for the larger changes and were tested inside rolled-back transactions.

## Schemas and access

| Schema | Who can reach it | Holds |
|---|---|---|
| `public` | Signed-in clients, through row-level security | Profiles (own row only), trips, members, requests, messages for members |
| `private` | Server functions only; grants revoked from clients | Route geometry, places and private pins, safety contacts, moderation, policy acceptances, rate-limit budgets |

- Every privileged function is `security definer` with an empty `search_path`, and re-checks the caller’s identity, eligibility and membership before reading or writing.
- Public projections (guest journey cards, route opportunities) are purpose-built functions that return only what a card needs: no people, origin places, exact minutes, fares or trip IDs.
- Money is stored in whole paise; remainder paise are distributed deterministically by join order.
- Concurrency: requests and acceptance take ordered row locks and carry idempotency keys, so double-taps and races cannot over-fill a journey.

## Migrations

- The schema is built from about 100 ordered SQL migrations. Production changes are additive, applied with `supabase db push` after a dry run, and each release has a written rollback script.
- SQL assertion suites run against a local stack inside transactions that are rolled back; denied-access cases use real JWTs.
