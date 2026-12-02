# Public experience: information architecture and navigation

How the public Hopmigo website is organised, how its navigation behaves, and the UX rules behind it (30 November 2026). The production source code is private; this page describes behaviour, not code.

![The landing page in the dark theme: three choices (explore journeys, sign up, sign in) over the Autumn Moonlight landscape](../../assets/screens/desktop/landing.webp)

## One job per page

| Page | Job | What it holds |
|---|---|---|
| Landing `/` | Entry | The brand, one promise and three choices: **Explore journeys** (primary), **Sign up**, and *Already have an account? Sign in*. One line on the 18+ rule and transport. Nothing else |
| How it works | Explain the product | Where Hopmigo is useful, three ways to start, Discover modes, route matching, request and acceptance, identity in brief, coordinating together, Smart Pools and Journey Watch |
| Quick tour | Demonstrate | Practice steps with fictional data; nothing is saved or sent |
| Safety & privacy | Trust | Identity in stages and what is never shown, what each indicator means, the tools, and what Hopmigo does not do |
| Account & data | Control | Where each control lives, the one signed-in action, export and deletion consequences |
| Policy information | Legal navigation | The published documents with versions and dates |
| Help | Resolve | Topic shortcuts, a working search, grouped questions and troubleshooting |
| Contact | Communicate | Only the channels that exist; unavailable ones are marked as such |
| Credits & licences | Attribution | Technologies, licence notices, map data and the maker |

A fact lives on one page. Other pages link to it in a sentence instead of repeating it.

## Navigation

- **One bar on every page.** The logo returns home (on the landing page the brand is the hero instead). Sign in and Sign up appear only where the page does not already offer them. Then the theme switch and **Menu**.
- **One menu.** Nine destinations in three groups of three, using the same names as the footer: *Product* (Home, How it works, Quick tour), *Trust & account* (Safety & privacy, Account & data, Policy information), *Resources* (Help, Contact, Credits & licences). Each row is one line: an icon for the destination and its name. The current page is marked.
- **The surface.** One anchored glass panel: a dark forest tint on near-black, a thin edge, an inner hairline, a soft shadow and a blur. On phones it spans the screen, the groups stack, and Sign in and Sign up move inside it.
- **Behaviour.** Opening moves focus to the first row. Escape closes it and returns focus to the button. A click outside, choosing a row, or returning to the page with Back all close it. Reduced motion removes the movement; reduced transparency makes the panel opaque.
- **Home in one action.** Every page except the landing page starts with a breadcrumb, *Home / Page*. There is no history-guessing Back button.

## History, scroll and focus

- Every page is a real page reached by a normal link, so Back, Forward, refresh and shared links behave as the browser expects.
- Redirects replace the current history entry. A signed-in visitor who opens `/` is sent to the app without leaving `/` behind, so Back never bounces them forward again.
- A new page opens at the top; Back restores where you were. Links to a section land below the sticky bar.
- After a page loads, keyboard focus moves to its title. The opening animation plays once, on a first visit to the landing page, and never again when returning home.

## UX laws, applied

| Principle | Where it shows |
|---|---|
| Hick's law | Three choices on the landing page; nine menu items in three groups |
| Miller's law, serial position | Groups of three; Home first, Credits last |
| Jakob's law | Logo top left goes home; Menu top right; the footer mirrors the menu |
| Fitts's law | 44 px targets everywhere; the primary action is the largest and lime |
| Proximity, similarity, common region | Small group headings, hairline dividers, the menu as one bounded surface |
| Von Restorff | Only the primary action and Sign up use the lime fill |
| Tesler, Occam | The product absorbs the complexity (matching, eligibility); each page says a thing once |
| Postel | Help search accepts any words and either apostrophe |
| Goal-gradient | Request and acceptance is a numbered sequence |
| Peak-end | How it works ends with one invitation |
| Recognition over recall | The same icon and name for a destination in the menu, footer and page |
| Progressive disclosure | The complete wording sits behind *details* disclosures |
| Feedback | Help search announces how many answers match |

Aesthetics never outrank truth: an earlier landing card showed a "92% match" as if it were a result for the visitor, so it was removed. Compatibility percentages appear in two places only: the Journey Planner, for a saved plan, and the Quick Tour, whose journeys are labelled as fictional practice.

## Friction fixed

| Friction | Cause | Fix |
|---|---|---|
| Pressing Back repeatedly to get home | No Home item and no Home action | Breadcrumb on every page; Home first in the menu |
| Back from the app bounced forward again | A redirect added a history entry | The redirect now replaces the entry |
| Header jumped after load | The header was swapped for a different menu after the page became interactive | One header, identical before and after |
| Menu could reopen after Back | The browser restored its open state | Closed whenever the page is restored |
| Menu text hard to read over content | The blur could not reach the page through its parent | The blur moved, and the glass became more opaque |
| Landing page doing four jobs | Example card, use cases, feature list and invitations | Landing reduced to an entry; the rest consolidated in How it works |

## How it was checked

On a local, isolated demonstration environment with fictional data only:

- 32 scripted browser scenarios: the three choices visible without scrolling from 320 × 568 to 1920 × 1080, menu keyboard use, Escape, outside click, scroll on new pages and after Back, Forward, Home in one action, links to sections, the redirect, the phone menu, and no page errors.
- 234 responsive geometry checks across 13 screen sizes in dark and light themes: no horizontal scrolling and no target under 44 px.
- Unit tests for the menu, breadcrumb, landing choices and Help search.

