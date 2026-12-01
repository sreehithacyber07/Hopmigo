# Deployment

## Environments

```mermaid
flowchart LR
  Dev["Local development<br/>local Supabase + Mailpit<br/>Turnstile test keys"] --> Iso["Isolated demonstration stack<br/>fictional travellers only"]
  Dev --> Prev["Vercel preview<br/>(behind Vercel Authentication)"]
  Prev -->|promote| Prod["Production<br/>hopmigo.vercel.app"]
  Prod --- DB[("Supabase hopmigo-public<br/>Mumbai, ap-south-1")]
  Beta["Invitation-only beta<br/>separate Supabase project"]:::sep
  classDef sep stroke-dasharray: 4 4
```

| Environment | Data | Email |
|---|---|---|
| Local development | Local Supabase stack | Captured locally (Mailpit); hosted email is impossible from localhost |
| Isolated demonstration stack | Fictional travellers on example domains | Captured locally |
| Production | Real accounts | Supabase Auth with a real Turnstile widget and secret |
| Beta | Separate project, invitation only | Separate configuration |

Development data, demonstration data and fictional identities never touch the production or beta databases.

## Release steps

1. `npm run check` — ESLint, the full unit and component suite and the production build must pass.
2. Browser QA on the local stack: responsive geometry, privacy, flows.
3. `public:build` builds with production configuration, scans the output for secrets and recomputes Content Security Policy hashes for every inline script.
4. Database changes, if any, are additive migrations applied with `supabase db push` after a dry run, each with a written rollback.
5. Deploy a **preview** on Vercel and check it.
6. **Promote** the preview to production; the previous production deployment stays ready for Instant Rollback.
7. Guest smoke test on production: pages, headers, deep links, 404, `robots.txt`, sitemap, canonical and Open Graph tags.

## Hosting details

- Static app shell plus pre-rendered public pages; app routes are rewritten to the shell, public pages are served at clean URLs, unknown paths return a real 404.
- Security headers and a per-page Content Security Policy with script hashes; app routes are `noindex`; hashed assets are immutable.
- No server functions on Vercel; all server logic lives in Postgres and Supabase Edge Functions.
- The previous host now permanently redirects (301) every path to the same path on `hopmigo.vercel.app`.

## Secrets

Service-role keys, the Geoapify key, SMTP settings and the Turnstile secret exist only in Supabase. No `VITE_*` variable carries a secret, `.env` files are git-ignored, and the secret scan blocks a release if anything secret-shaped appears in the build.
