# Tech stack

Organised by layer, with the reason each piece is there. Versions are those in the production build of 1 Dec 2026.

## Interface

| Technology | Version | Why |
|---|---|---|
| React | 19.2 | Component model; one card renders whatever projection the server sends |
| TypeScript | 6.0, strict | Explicit types at every boundary; `any` only with a written reason |
| React Router | 8.4 | Routing with lazy route chunks, so the map and planner load only when used |
| Vite | 8.3 | Dev server and production build, including prerendered public pages and guest first screens |
| Zod | 4.6 | Validates data arriving from the server and from forms |

## Styling, motion and icons

| Technology | Version | Why |
|---|---|---|
| Tailwind CSS | 4.3 | Utilities on top of semantic tokens defined once per theme |
| Base UI | 1.8 | Accessible dialogs, menus, tooltips and switches without imposing a look |
| Motion | 13.5 | Shared motion presets under `MotionConfig reducedMotion="user"` |
| GSAP | 3.15 | Timelines for the two animated landscapes (the opening animation uses its own small clock instead) |
| Geist (variable) | 5.3 | The only typeface |
| Lucide, Hugeicons | 1.50, 1.1 | Icons |

## Maps and places

| Technology | Why |
|---|---|
| MapLibre GL JS 6.12 | Destination-cluster map and map picker; loaded only when a map opens |
| OpenFreeMap | Open vector tiles at no cost |
| Geoapify | Place search, reverse geocoding and road routing, called only by an Edge Function with a server-side key |

## Data, rules and server logic

| Technology | Why |
|---|---|
| Supabase Postgres 17 | One database is the authority for every access decision |
| PostGIS | Stored road routes and route fit (`ST_LineLocatePoint`, `ST_DWithin` corridor prefilter) |
| Row-level security | Enabled on every public table; client roles cannot read tables they are not allowed to |
| Security-definer functions with a fixed `search_path` | Every write and every privacy-sensitive read, with eligibility, membership and capacity checks in SQL |
| `pg_cron` | Background jobs: Journey Watch checks every 10 seconds, Smart Pool formation, safety check-ins and retention |
| Supabase Realtime | Private channels carrying opaque “something changed” events |
| Supabase Edge Functions (Deno) | `locations` (place search, reverse geocoding, routing, with budgets and caching) and `institution-proof` |

## Sign-in

| Technology | Why |
|---|---|
| Supabase Auth | Passwordless email codes; no passwords to leak |
| Cloudflare Turnstile | A human check before a code is sent, verified by Auth on the server |

## Hosting

| Piece | Where | Why |
|---|---|---|
| Web app, public pages | Vercel (Hobby plan), `hopmigo.vercel.app` | Static delivery with per-page security headers |
| Database, Auth, Realtime, Edge Functions | Supabase, Mumbai (`ap-south-1`), free plan | Close to Indian users |
| Map tiles | OpenFreeMap | Free, no key |

The running cost is ₹0: every service is on a free plan within its quota.

## Tooling

| Tool | Used for |
|---|---|
| Vitest 5, Testing Library, jsdom | Unit and component tests |
| axe-core | Accessibility assertions inside component tests |
| Playwright 1.64 | Browser checks: geometry, privacy, flows, performance probes |
| Lighthouse | Lab performance runs of guest pages |
| ESLint 10 | Lint with zero warnings allowed |
| Supabase CLI | Local and isolated stacks, migrations and SQL assertion suites |
| npm | Package manager; `package-lock.json` is authoritative |
