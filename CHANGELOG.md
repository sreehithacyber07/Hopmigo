# Changelog

Notable product releases. Dates are in 2026. The production source code is private, so entries describe what changed for people using Hopmigo.

## 1 December — Smoother Quick Tour, theme-aware route picture

- **Quick Tour as one view.** Moving between Choose, Match, Request and Coordinate no longer reloads the tour, scrolls the page or moves the header, progress and buttons. Stages fade through in 250 ms, quick taps all count, and the practice choice is kept when going back.
- **Route picture follows the theme.** The route-matching picture on How it works is drawn on a cream map in the light theme instead of a dark panel.

## 1 December — Day and night landscapes, steadier page loads

- **Two living landscapes.** *Morning Meadow* (light) and *Autumn Moonlight* (dark) sit behind the landing page, sign-in, the Quick Tour, every app page and the information pages: drifting mist and cloud, a moon and town lights by night, grass and leaves on canvas. One instance per theme is mounted once and never restarts between pages; it pauses when hidden, off screen, under reduced motion or data saving, and can be switched off in Settings.
- **Translucent glass surfaces** over the scenery in both themes, with solid fallbacks under reduced transparency. Bars never paint opaque strips; the footer blends into the scene and is sized to its content.
- **Steadier page loads.** No unstyled scenery, no flash of the other theme and no full-screen "Opening…" step on a normal load; public pages crossfade. A full load into an app page can still show one frame of the theme's background colour before the page appears. Checked frame by frame in both themes.
- **Theme parity.** The Quick Tour practice panel, sign-in and every app page follow the chosen theme; sign-in keeps comfortable margins down to 320 px.
- **Navigation.** A Home icon in the public header, Quick Tour and sign-in; Back leaves a page in one press and restores your place; the intro plays once per session and slides away into the landing page.
- **Contact.** Hopmigo can now be reached at hopmigo.official@gmail.com (also on the Contact page).

## 30 November — Public experience rearchitecture

- **Landing page** reduced to one promise and three choices: Explore journeys, Sign up and Sign in, all inside the first screen from 320 px phones to large displays.
- **How it works** now holds the product explanation in one place: where Hopmigo is useful, ways to start, Discover modes, route matching with time flexibility, request and acceptance, coordinating together, Smart Pools and Journey Watch. An unsupported match percentage was removed.
- **One site menu**: nine destinations in three groups, meaningful icons, the current page marked, keyboard and Escape support, and a phone drawer.
- **Home in one action** from every page through a breadcrumb; redirects no longer leave Back traps; new pages open at the top and Back restores your place.
- **Distinct page designs** for Safety & privacy, Account & data, Help (with search and troubleshooting), Contact (only real channels) and the policies (version, date, contents). See [docs/PUBLIC_EXPERIENCE.md](docs/product/public-experience.md).

## 30 November — Journey details, responsive system, public site

- **Journey details** redesigned: status pill, labelled pickup and destination, a facts grid, a capacity bar with pending places, a clearer fare estimate (total, your share now, per-person share at full capacity), *Who can join* and *Trip alerts* rows, the travel group and an empty state for requests.
- **One Discover card** for guests and signed-in travellers, filled only with what each viewer may see.
- **Compact dialogs** with one hierarchy: icon, heading, one sentence, key facts, actions, details behind a disclosure.
- **Public site** reorganised so every page has one job; an interactive **Quick Tour** with fictional practice data replaces the old slides; inaccurate claims corrected.
- **Responsive system** from 320 px to 4K: container queries, safe areas, 44 px targets, 16 px inputs on phones, reduced transparency, a collapsible sidebar with tooltips; checked on 13 viewports.
- Discover search simplified, a faster theme-aware map picker, and named map pins from reverse geocoding.

## 29 November — Vercel, safety centre, Hoppie

- Hosting moved to **Vercel** at `hopmigo.vercel.app`; the previous address redirects permanently.
- **Safety & privacy centre** redesigned; one type scale across the app.
- Hoppie gained Small / Medium / Large sizes and stays put while the page scrolls.
- Server-side Turnstile validation verified end to end.
- Unified route matching and redesigned public pages.

## 26 November — Guests and reviewers

- Guests use the real app: browse journeys and plan a route before signing up.
- A visible human check on sign-in; compact route search.
- Reviewer queue for reports, and Terms and Privacy version 2.

## 25 November — Public release

- First public release on a dedicated Mumbai Supabase project.
- Journey Planner redesign, road-route matching and server-side safety enforcement.

## October — Foundations

- Route-aware matching on PostGIS, journey lifecycle, requests and acceptance with race-safe capacity checks.
- Trip Rooms with Realtime that is never trusted as state.
- Anonymous identities, staged identity reveal, audience restrictions (students only, same institution, women only).
- Safety: trusted contacts, check-ins, blocking, reporting, appeals.
- Account data download and deletion, Hoppie the rabbit guide, performance work on Discover, and a security hardening pass.
