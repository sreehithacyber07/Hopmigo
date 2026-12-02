# Security architecture

## Principles

1. **The database decides.** Every write goes through a server function that re-checks the caller's stored profile: age 18+, confirmed email, complete profile, audience rules (students only, same institution, women only), blocks, capacity and membership. Hiding a button in the UI is never a security control.
2. **Client-editable claims grant nothing.** Eligibility comes from database rows, not JWT metadata a user could edit.
3. **Row-level security on all 12 public tables**, with explicit denials and revoked grants on private tables. Denied access is tested with real JWTs, not mocks.
4. **Fixed `search_path` on privileged functions**, so a caller can't shadow the objects they use.
5. **Ordered locks and idempotency keys** on requests, acceptance and other contested actions. Concurrent and interrupted cases are tested.

## Anonymous and signed-in surface

| Caller | What it can reach |
|---|---|
| No session | Five functions: public journey cards, public route opportunities, institution search, PIN-area lookup, and the app snapshot (which returns an empty state). No table can be read directly. |
| Signed in | 64 application functions, each re-checking eligibility and membership inside; tables only through row-level security |

Private tables and helper functions live in a schema the API does not expose; they are reached only through the public functions.

## Privacy boundaries

| Data | Who can see it |
|---|---|
| Animal identity, category, age range, trust indicators | Anyone browsing |
| Name and approved profile details | Accepted members of the same Trip Room |
| Trip Room messages | Accepted members only |
| Email, phone, home area | Not shown to other travellers at any stage |
| Another traveller's route geometry or precise pickup | Not shown to other travellers; members see area labels only |
| Report text and reviewer notes | Reviewers only; the reported person sees only the general reason |

## Secrets

- Service-role keys, the Geoapify key and the Turnstile secret live only in Supabase. No `VITE_*` variable carries a secret.
- A secret scan checks the build output before release.
- The deploy script recomputes Content Security Policy hashes for inline scripts and refuses to deploy a page whose scripts the policy doesn't allow.

## Sign-in and abuse protection

- Passwordless email codes through Supabase Auth.
- A visible Cloudflare Turnstile check before a code is sent. Supabase verifies the token on the server; missing, malformed, forged and reused tokens are all refused.
- Rate limits on route search, place search (a separate budget for guests) and other costly actions. All budgets fail closed.
- Localhost cannot send real sign-in email. Local development uses a local Supabase stack and a captured mailbox.

## Safety features

- Trusted Contacts and private journey check-ins.
- Blocking, which removes the other person from discovery and requests in both directions.
- Reporting from a traveller's profile or the Trip Room, a reviewer queue, proportionate outcomes, and one appeal per decision.
- Hopmigo does not provide live tracking, emergency monitoring, SMS or push alerts, and says so in the app. In an emergency in India, call 112.

## What the platform controls, and what it does not

These rules govern what **Hopmigo** shows. They cannot control what people choose to share: a phone number typed into a Trip Room is shared by that person with the group. A confirmed email shows only that someone controls that inbox; it is not identity verification.

## Not claimed

- No third-party security audit or penetration test has been performed, and passing tests do not prove the absence of vulnerabilities.
- Age and gender are self-declared, not checked against government ID.
- No staffed support team or guaranteed response time exists yet.
