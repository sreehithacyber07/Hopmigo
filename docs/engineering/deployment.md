# Deployment

## Current production

| | |
|---|---|
| Address | https://hopmigo.vercel.app |
| Host | Vercel, Hobby plan; static files only, no server functions |
| Backend | Supabase project in Mumbai (`ap-south-1`), free plan |
| Current release | 1 Dec 2026: prerendered guest first screens for Sign-in and Discover |
| Database changes in that release | None |
| Rollback | The previous production deployment is kept for Vercel Instant Rollback |

Earlier releases are listed in the [changelog](../../CHANGELOG.md).

## Environments

```mermaid
flowchart LR
  Dev(["Local development<br/>local Supabase, captured mail,<br/>Turnstile test keys"]) --> Iso["Isolated demonstration stack<br/>fictional travellers only"]
  Dev --> Prev["Vercel preview<br/>behind Vercel Authentication"]
  Prev -->|"promote after approval"| Prod["Production<br/>hopmigo.vercel.app"]
  Prod --- DB[("Supabase public project<br/>Mumbai")]
  Beta["Invitation-only beta<br/>separate Supabase project"]:::sep
  classDef sep stroke-dasharray: 4 4
```

| Environment | Data | Email |
|---|---|---|
| Local development | Local Supabase stack | Captured locally; hosted email cannot be sent from localhost |
| Isolated demonstration stack | Fictional travellers on reserved `example.*` addresses | Captured locally |
| Production | Real accounts | Supabase Auth, with a real Turnstile widget and secret |
| Beta | Separate project, invitation only | Separate configuration |

Development data, demonstration data and fictional identities never touch the production or beta databases. The screenshots in this repository come from the isolated demonstration stack.

## Release steps

1. `npm run check`: ESLint with zero warnings, the full unit and component suite, and the production build.
2. Browser checks on a local stack: responsive geometry, privacy, flows.
3. `public:build` builds with production configuration, scans the output for secrets and recomputes Content Security Policy hashes for every inline script; a mismatch stops the release.
4. Database changes, if any, are additive migrations. Each needs explicit approval, a dry run and a written rollback.
5. Deploy a **preview** on Vercel and check it in a browser.
6. **Promote** the preview only after approval. The previous production deployment stays ready for Instant Rollback.
7. Guest smoke test on production: pages, headers, deep links, 404, `robots.txt`, sitemap, canonical and Open Graph tags.

## Hosting details

- App routes are rewritten to the app shell; public pages are prerendered and served at clean URLs; unknown paths return a real 404.
- `/auth` and `/discover` are rewritten to prerendered first screens for signed-out visitors. A small script in the page drops that markup before anything is painted if the visitor has a stored session or a sign-in link, so no signed-in person ever sees guest markup.
- Security headers and a per-page Content Security Policy with script hashes; app routes are `noindex`; hashed assets are immutable.
- All server logic lives in Postgres and Supabase Edge Functions.
- The previous host permanently redirects (301) every path to the same path on `hopmigo.vercel.app`.

## Secrets

Service-role keys, the Geoapify key, SMTP settings and the Turnstile secret exist only on the server side. No browser-exposed variable carries a secret, `.env` files are git-ignored, and the release scan blocks a build if anything secret-shaped appears in it.
