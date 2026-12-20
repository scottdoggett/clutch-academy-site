# CLAUDE.md

Guidance for Claude Code (claude.ai/code) working in this repository.

# Clutch Academy Website

Manual transmission driving school in Toronto. The site has been **rebuilt**
from a single-page React/Vite/GSAP brochure into a conventional, SEO-focused,
multi-page site on **Next.js 16 (App Router, React 19)**.

## ⚠️ Two branches, two live deployments

This repo builds **two different sites with two different frameworks**, each on
its own Vercel project:

| Branch | Stack | Deployment |
|---|---|---|
| `main` | Vite + GSAP, single-page | **`clutchacademy.ca`** — the real, customer-facing site |
| `overhaul` | Next.js 16, multi-page | A separate Vercel project, for showing the rebuild to reviewers |

This is deliberate: `main` stays live and unbroken while the rebuild is
reviewed. **Work on `overhaul`. Never commit directly to `main`.**

`npm install` after switching branches — the dependency trees are different.

## Start here

1. **`docs/spec/07-status.md`** — where the build actually is, and every open
   question. Read it before doing anything.
2. `docs/spec/README.md` — the index and the routing table for the rest.
3. `docs/spec/06-deployment.md` — the two-project setup, config, cutover runbook.
4. **Working on the homepage hero?** `docs/spec/hero-drive.md` §Handoff says
   exactly where the rebuild is, what to build next, how Scott reviews it, and
   what bit last time. Read it before touching `src/components/hero/`.

`docs/spec/archive/` holds the retired single-page spec and the rebuild's
planning docs. **Don't work from anything in there.**

## Current state (October 9, 2026)

- **All 9 routes are built with real content**: `/`, `/about`,
  `/manual-driving-lessons` (hub), `/lessons/{individual,manual-foundations,manual-confidence,group}`,
  `/faq`, `/contact`, plus a custom 404.
- **Pricing since December 2026: $110 / hour, $300, $470, $220 / 2 hr,**
  all + HST. The fall sale is over and deleted: no banner above the nav, no
  struck-out prices or Save tags, and `sale.js`, `WasPrice` and
  `AnnouncementBanner` are gone. The packages changed shape at the same
  time, at Sam's word: Foundations is 3 hours in 2 sessions (1 hr, then
  2 hr), Confidence 5 hours in 3 sessions (1, 2, 2). The hub cards carry
  Sam's own session lines. `03-content-and-pricing.md` lists every surface
  a price lives on. On `overhaul` for Sam to review, not yet on `main`.
- **Three rounds of client review are applied.** August 16 was copy and
  structure; August 18 was layout, mobile and the package cards; August 20 was
  the hub's chooser — see `07-status.md`.
- **September: a homepage redesign pass.** Reviews and pricing sit on beige
  `.section--light` bands, the homepage copy was rewritten, and the homepage is
  animated with GSAP under `docs/spec/08-motion.md`. On September 28 the
  red/beige bands went to every other route too (map in `02-architecture.md`
  §Styling). Other routes haven't had their motion pass yet.
- **The July QA pass is stale.** It predates the August 18 layout rework and the
  September motion work, so re-running Lighthouse across all 9 routes is a
  cutover requirement now, not a formality.
- **The homepage hero is being rebuilt** as a top-down city with traffic and a
  drivable car. Spec: `docs/spec/hero-drive.md`, which works in seven phases
  and stops for review after each. **Phases 1 to 6 are built, committed and
  pushed to `origin/overhaul`**: the roads, ambient traffic, a black car
  you can drive over the whole page with a manual or automatic gearbox, a
  dash along the bottom of the window ("Test drive" to start it), tyre
  marks, the reviews strip as a treadmill, and traffic bumped out of its
  lane on a crash, with sparks and smoke. **Phase 7** (performance and
  fallbacks) is what's left. The code is in `src/components/hero/`, the
  traffic in its lazy `engine/` chunk and the driving in its lazy `drive/`
  chunk, tested with `npm test` (90 tests). On October 8 the maps became
  uniform grids at Sam's asking, with a medium map of fewer columns below
  1200px. The same day the roads got rounded block corners and grey
  markings, and every road edge was then put on a whole pixel so no
  hairline shows at the corners on a 3x phone. On October 14 the hero's
  two buttons took B1 of ten looks tried in a development-only picker:
  sentence-case pills with a round chip after the last word. It's in
  `Hero.css`, and the picker is deleted. Later that day the roads came
  off phones altogether, as too busy: below 768px the hero is the copy
  and its two buttons, and the traffic never loads there. The spec's §Handoff
  says where it is, how Scott reviews, the open questions and what bit
  last time.
- **October 9: a plain-language pass over all the copy.** No em dashes and
  no filler in body copy, bullets, FAQ answers, meta descriptions or alt
  text, on every route and in `privacy.html`, `booked.html` and
  `llms.txt`. Customer quotes, Sam's About story and the headings were
  left alone. `07-status.md` lists what it changed and what it found.
- **November 10: Sam's November 5 feedback is applied, committed and
  pushed to `origin/overhaul`.**
  Sam isn't named as the instructor outside `/about`. Recommended moved to
  Confidence, which is now pitched on technique rather than highway driving.
  The package pages lost their reviews and Quick answers. `/about` was
  reordered, and the cancellation policy is final. `07-status.md` lists the
  changes and the questions they opened.
- **Cut over on November 13, 2026.** `overhaul` was merged into `main`
  (PR #1) and the Next.js site is live on clutchacademy.ca. The two-branch
  table above predates that: `main` now deploys this site, and the
  `clutch-academy-overhaul-u438` Vercel project still deploys `overhaul`,
  which makes it the place to show Sam a change before it goes live.

## Stack & architecture

- **Next.js App Router** (`src/app/`), fully static (`next build` prerenders
  every route). No prerender scripts, no `window.__PRERENDER__` — that world is
  gone.
- **GSAP** (re-added September 2026 for homepage animation) is set up in
  `src/lib/gsap.js`: import `gsap` / `ScrollTrigger` / `useGSAP` from there, not
  the packages, and wrap every animation in `gsap.matchMedia(MOTION_OK)`.
  **Read `docs/spec/08-motion.md` before animating anything** — it sets the
  rules, the six allowed animation types, and the timing values.
- **The homepage hero's city** (`src/components/hero/`) draws its traffic with
  three.js (WebGL2) and drives the black car with planck.js. Both load lazily
  in their own chunks, the traffic once the page is idle and the driving on
  the Test drive pill's hover or focus, so neither is in the first load. The
  simulation modules are pure (no three.js, no DOM) and tested with
  `npm test`. `hero-drive.md` is the spec.
- **Shared shell** in `src/app/layout.jsx`: fonts via `next/font` (Plus Jakarta
  Sans + Inter), metadata defaults, inline Consent Mode v2 bootstrap
  (deny-first) + gtag.js, skip link, Nav,
  Footer, ConsentBanner, AnalyticsLoader.
- **Analytics** (all consent-gated): GA4 `G-5E5GEN5N59`, Google Ads
  `AW-18196514948`, Meta Pixel `2845684255788584`, TikTok Pixel. Pixels load
  only after consent (`src/lib/consent.js` holds the storage key).
  `public/booked.html` is the Calendly-redirect conversion page — **its Google
  Ads conversion label is still empty (no-op)**.
- **Calendly** popup via `src/hooks/useCalendly.js` — keep the iOS Safari
  mobile-host fix; every CTA goes through `src/components/BookButton.jsx` with a
  per-placement `source` tag (full map in `docs/spec/05-analytics.md`).
- **FAQ single source**: `src/lib/faqs.js` renders `/faq`, generates its FAQPage
  JSON-LD, and supplies `/contact` cancellation copy. Never fork FAQ copy.
  (The package pages' FAQ subsets were removed on November 5, 2026.)
- **Redirects/rewrites/headers** live in `next.config.mjs` (`vercel.json` is
  deleted on this branch): `.com`/`www` → apex, `/booked` + `/privacy`
  rewrites, cache headers, and the security headers. Its Content-Security-Policy
  lists every outside host, so **a new tag, pixel or embed needs its hosts
  added there**, or the browser blocks it silently (`06-deployment.md`
  §Security headers).

## Conventions

- **Design tokens** in `src/styles/tokens.css` — note `--chrome` was lifted to
  `#E4E4E4` for WCAG AA. **Muted text on the brand red must be solid
  `var(--cream)`**, not white-alpha or opacity-faded (alpha over the saturated
  red fails 4.5:1 even when it looks fine).
- **Light sections** are `.section--light` (globals.css): a `--beige`
  (`#FBE9DF`) band that flips header type to red. A button sitting on the beige
  itself adds `btn--on-light` (solid red, inner white ring); buttons inside red
  cards on the band don't. Red on `--beige` clears AA at 4.99:1, so don't darken
  the beige without re-checking.
- **One left edge per page.** `.section__inner` centres a 1200px column and
  publishes `--column-inset`. Any block that caps itself narrower must use
  `margin-inline: var(--column-inset) auto`, or it re-centres inside the column
  and lands ~150px right of the nav and footer.
- **Interactive targets are ≥44px**, and the mobile nav bar must stay one row —
  it overlays the page against a `--nav-height` every page reserves, so a
  wrapped bar covers the first heading. Details in `02-architecture.md`.
- **The header moves with no script.** The sale strip scrolls with the page,
  and the nav is `position: sticky` with a negative margin. Keep `<body>` at
  `overflow-x: clip`, not `hidden`, and keep the nav a direct child of
  `<body>`, or the nav stops sticking (`02-architecture.md` §Styling).
- **Package cards** are one per row below 768px, with the hub card's bullets
  behind a phones-only `<details>` whose toggle is the whole card. Don't
  reintroduce a 2-up grid there — it was tried and rejected as too busy.
- **The hub's "Pick by where you are today" chooser is plain text** — four
  sentences on gear-lever bullets, package as the inline link. It was cards with
  their own Book buttons for two days in August 2026 and was rejected as too much
  furniture next to the package cards. Don't rebuild it as cards, and don't
  revive the retired `lessons_overview_pick_*` source tags.
- **Respect `prefers-reduced-motion`** — the reviews marquee is matchMedia-gated,
  and every GSAP animation goes under `gsap.matchMedia(MOTION_OK)` so reduced
  motion gets the final static state. Never hide content in CSS for a JS
  entrance to reveal.
- **No em dashes in site copy, and plain words.** Use a period or a comma.
  Short, warm, second person, saying what happens; cut quips rather than
  polish them. Customer quotes and Sam's own words are exempt.
  `03-content-and-pricing.md` §Copy rules 6.
- **Pending inputs** are `{/* PENDING: ... */}` / `❓ BLOCKED` comments —
  `grep -rn "PENDING\|BLOCKED" src/ public/` lists all outstanding client
  inputs. Never invent content that conflicts with the brand: no invented
  reviews, bios, policies, or inclusions.
- **No `Review`/`aggregateRating` markup on any new page.** The homepage
  business schema still carries the real 5.0/44 rating (October 2026) — an
  unresolved flag (`07-status.md` #2), not a precedent.
- **One name per package, one featured package.** Individual Manual Lesson,
  Manual Foundations Package, Group Manual Lessons, Complete Manual
  Confidence Package, everywhere. Complete Manual Confidence alone is
  featured ("Recommended"), since Sam's November 5, 2026 feedback; it was
  Foundations before that. No "Best Value", "Most Popular" or "flagship".
  Don't name the car or claim instructor licensing, insurance or an
  instructor brake. `03-content-and-pricing.md` §Names, labels and claims.
- **Sam isn't named as the instructor** outside `/about`. He asked on
  November 5, 2026: the site should read as more than a one-man show. Copy,
  meta descriptions, alt text and schema say "we" or "your instructor".
  `/about` names him as founder and lead instructor, and the homepage
  founder message is his own signed note. Customer quotes stay as written.
- After completing each numbered step in a multi-step task, **pause and report
  progress** before continuing.
- If a doc conflicts with the code, with itself, or with what the developer
  asks, **flag it — don't silently pick a side.**

## Non-negotiable constraints

- **Work on the `overhaul` branch; never commit directly to `main`** — `main` is
  live. Merge only via the cutover runbook in `docs/spec/06-deployment.md`.
- **SEO-first and multi-page** — don't collapse pages back together; each
  package page is an Ads destination.
- **iOS Safari is a first-class target** — the Calendly mobile-host fix exists
  for an iOS-specific bug; it has **not** been re-tested on a real device since
  the migration (pre-launch requirement).
- **Reduced motion must remain fully functional.**

## Developer-environment quirks

Scott runs hooks that will intercept you: a **config-protection hook** blocks
edits to `eslint.config.js` (legitimate changes go through its documented escape
hatch), and a **GateGuard hook** requires stating "facts" before the first Bash
call of a session and before destructive commands. Present the facts it asks for
and retry.

- **Commit only when asked; Scott pushes himself** unless he asks for a push
  in that session. Pushing over SSH fails from this Mac (its key isn't on
  GitHub); the GitHub CLI is logged in, and the one-off HTTPS push command is
  in `hero-drive.md` §Handoff.
- **The dev server is usually already running** on :3000 from Scott's own
  session. Reuse it rather than starting another. `npm run build` is safe
  alongside it, because dev builds into `.next/dev`.
- **Browser checks through the Chrome extension run in a hidden tab**, so
  `requestAnimationFrame` and ResizeObserver never fire there. The homepage
  hero's entrance stalls halfway, with the subhead and buttons invisible. It's
  a tab quirk, not a site bug. `hero-drive.md` §Handoff has the iframe harness that
  works around it, and the development-only `window.__heroEngine.step()` that
  moves the traffic by hand there. Keys sent by the extension also stop
  arriving after the tab has sat a while; the same section says how to drive
  by script instead.
