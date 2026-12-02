# Authentication

Hopmigo has no passwords. People sign in with a one-time code sent to their email. Signing in proves control of an inbox; it is not identity verification.

## Sign-in flow

```mermaid
sequenceDiagram
  autonumber
  participant B as Browser
  participant T as Cloudflare Turnstile
  participant A as Supabase Auth
  participant M as Email
  B->>T: Visible human check
  T-->>B: Single-use token
  B->>A: Request code (email + token)
  A->>T: siteverify(token, secret)
  T-->>A: valid / invalid
  A->>M: One-time code (only if valid)
  B->>A: Verify code
  A-->>B: Session (JWT)
  B->>B: Eligibility gate: 18+, confirmed email, complete profile
```

## Rules

- **Human check first.** A code is sent only after Supabase verifies the Turnstile token on the server with the secret key. Missing, malformed, forged and reused tokens are refused. The check is visible; it is never bypassed in production.
- **No account enumeration.** The sign-in step does not reveal whether an email is registered (“If an account exists for …”).
- **Codes are never logged.** QA scripts read codes from a local captured mailbox and never print them.
- **Eligibility is enforced by the database.** Age 18+, confirmed email and a complete profile are checked in SQL on every privileged action. JWT claims a user could edit grant nothing.
- **Email changes** take effect only after the new address is confirmed.
- **Localhost cannot send hosted email.** Local development uses a local Supabase stack and a captured mailbox (Mailpit) with Cloudflare’s official Turnstile test keys. Production configuration cannot enable local auth.

## Sessions

- Sessions are Supabase JWTs refreshed by the client library.
- Sign-out is local to the device; QA runners sign out locally so parallel sessions are not invalidated.
- Account deletion needs a recent sign-in and the typed word DELETE, and is refused while you still organize a shared journey or belong to one, so other travellers are never stranded.

## Redirects

The Auth redirect allow-list contains only Hopmigo’s own addresses, so a sign-in link cannot send a session to another site.
