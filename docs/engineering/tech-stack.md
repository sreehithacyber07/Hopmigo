# Tech stack

Versions are the ones in the production build on 30 Nov 2026.

## Frontend

| Technology | Version | Used for |
|---|---|---|
| React | 19.2 | UI |
| TypeScript | 6.0, strict | Types at every boundary; `any` is not used without a written reason |
| React Router | 8.4 | Routing, lazy route chunks |
| Vite | 8.3 | Dev server and production build |
| Tailwind CSS | 4.3 | Utility classes alongside semantic CSS tokens |
| Base UI | 1.8 | Accessible primitives (dialogs, tooltips, menus, switches) |
| Motion | 13.5 | Shared motion presets, `MotionConfig reducedMotion="user"` |
| GSAP | 3.15 | The opening animation only |
| Lucide, Hugeicons | 1.50, 1.1 | Icons |
| Geist (variable) | 5.3 | The only typeface |
| MapLibre GL JS | 6.12 | Destination-cluster map and map picker; OpenFreeMap vector tiles |
| Zod | 4.6 | Validating data at boundaries |

## Backend

| Technology | Used for |
|---|---|
| Supabase Postgres 17 + PostGIS | Data, row-level security, matching (`ST_LineLocatePoint`, corridor prefilters) |
| Security-definer RPCs with a fixed `search_path` | Every write and every privacy-sensitive read |
| Supabase Auth | Passwordless email codes |
| Supabase Realtime | Private channels carrying opaque “something changed” events |
| Supabase Edge Functions (Deno) | `locations` (place search, reverse geocoding, routing) and `institution-proof` |
| Geoapify | Place search, reverse geocoding and road routing, called only from the Edge Function |
| Cloudflare Turnstile | Human check before a sign-in code is sent, verified on the server |

## Hosting

| Piece | Where |
|---|---|
| Web app and pre-rendered public pages | Vercel (Hobby plan), `hopmigo.vercel.app` |
| Database, Auth, Realtime, Edge Functions | Supabase, Mumbai (`ap-south-1`), free plan |
| Map tiles | OpenFreeMap |

The running cost is ₹0: every service is on a free plan within its quota.

## Tooling

| Tool | Used for |
|---|---|
| Vitest 5 + Testing Library + jsdom | Unit and component tests |
| axe-core | Accessibility assertions in component tests |
| Playwright 1.64 | Browser QA: geometry, privacy, flows and performance |
| ESLint 10 | Lint with zero warnings allowed |
| Supabase CLI | Local stacks, migrations and SQL assertion suites |
| npm | Package manager; `package-lock.json` is authoritative |
