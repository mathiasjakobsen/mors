# SEO: rank for coffee / kaffebar / cafe / Aarhus terms (PLAN v2 — awaiting sign-off)

Goal: rank for aarhus, århus, coffee, kaffe, kaffebar, speciality/specialty
coffee, third wave, hyggelig, baked goods, cafe (+ breakfast/morgenmad)
without the copy reading as keyword-stuffed.

## Decisions (confirmed with the user, 2026-10-27)

- **Primary category stays "kaffebar" / "coffee bar"/"coffee shop".**
  **"Café" is now allowed as a secondary word**: people search for it, so we
  embrace it ("kaffebaren — eller caféen, om man vil"), but it never replaces
  "kaffebar" as the headline category. → CLAUDE.md's brand rule gets updated.
- **No "bakery".** Target bagværk / baked goods / pastries.
- **No brunch.** Position as **everyday breakfast / morgenmad**: bagværk,
  boller med ost, croissanter, kardemommesnurrer, cookies, brownie med is,
  yoghurt med granola.
- **"Useriøst"** is the correct spelling everywhere.

## Part A — changes to existing pages

1. **CLAUDE.md**: rewrite "Brand vocabulary": kaffebar first, café allowed as
   a secondary/synonym, still not "disken", and the "i kaffebaren" rule stays.
2. **Titles + meta descriptions** (`src/i18n/da.ts`, `en.ts`): place and
   category on every page, under 60 / 155 characters, written as sentences.
   - da home: "morˢ — kaffebar & café i Aarhus C · specialty kaffe og bagværk"
   - en home: "morˢ — Specialty coffee bar & cafe in Aarhus · coffee & pastries"
   - menu: "Menu — kaffe, morgenmad og bagværk | morˢ, Aarhus C"
   - kaffe: "Specialty kaffebønner | morˢ kaffebar, Aarhus"
   - the rest get "| morˢ, Aarhus" as the suffix.
3. **Home page**
   - Keep the tagline as the `<h1>`. Under it, add a quiet line: "Specialty
     kaffebar på Klostergade 58, Aarhus C".
   - Location/Founders section: add 2–3 sentences of real copy about the
     hyggelig half-timbered house from 1702, specialty coffee from IDEAL and
     morgenmad/bagværk, and say "café" once in passing.
4. **Structured data** (`src/utils/jsonld.ts`)
   - `@type: ["CafeOrCoffeeShop", "Bakery"]`? → **No**, keep only
     `CafeOrCoffeeShop` (bakery decision).
   - `servesCuisine: ["Coffee", "Specialty coffee", "Breakfast", "Pastries"]`
     (Brunch removed).
   - Add `@id` (`https://mors.coffee/#kaffebar`), `image`, `logo`, `sameAs`
     (Instagram, Facebook, ECT), `hasMap`, `menu`,
     `alternateName: ["mors", "mors coffee", "morˢ kaffebar", "mors café"]`,
     and `address.addressRegion`/`areaServed` "Aarhus / Århus".
   - Every page gets a small `WebPage` node with `about: {@id}`, so all pages
     point to the one business.
5. **Copy fixes**: "Usæriøst" → "Useriøst" (footer, home beans heading);
   "specality" typo.
6. **Image filenames**: hero/og/founders photos → descriptive names, e.g.
   `mors-kaffebar-klostergade-aarhus.jpg`.

## Part B — new pages

### B1. `/morgenmad` + `/en/breakfast` — a real landing page (high value)

"Morgenmad aarhus" and "breakfast aarhus" are strong local searches that we
currently miss completely. A short page: when (opening time), what (the items
above, pulled from the POS menu categories where possible, so product names
stay the shop's own), plus a photo, opening hours and "find vej". It's linked
from the menu page and the footer. This is real content, not a doorway page.

### B2. Content sections — separate, sharing one article layout

Decided (2026-10-27): no umbrella "journal". Each section has its own URL
root, and all of them render through one shared `ArticleLayout`.

- `/viden/:slug` + `/en/knowledge/:slug`: an Astro content collection
  (`src/content/viden/{da,en}/*.md`, `translationKey` links da↔en,
  `draft: true` hides a post from production builds).
  Groundwork: `bryggemetoder`, `vand`, `sourcing` (drafts for the user to
  edit; facts about morˢ itself are marked TODO, never invented).
- `/guides/:slug`: brew guides sourced at build time from EDB
  `GET /api/v1/brew_guides`, the recipes the bar actually uses, with
  steps, ratio, grind and temperature. The staff-only espresso dial-in
  workflow is excluded. Danish only until EDB carries English recipe copy.
  A static fallback lives in `src/data/brew-guides.ts`.
- `/guides`, `/viden` index pages. `BaseLayout` gets an `alternatePath`
  prop for per-article hreflang.
- Shared pieces: `ArticleLayout` (hero, prose, BlogPosting/HowTo JSON-LD,
  breadcrumbs, related links back to /kaffe, /menu, /morgenmad), and
  `src/lib/content.ts` (drafts filter, da/en pairing).
- Linked from the footer, not the main nav.

### Not doing
- A separate "cafe aarhus" page, keyword lists, hidden text, or a meta
  keywords tag. All of these are either ignored or penalised.

## Part C — off-site (for the owners, not code)

- Google Business Profile: primary category **Coffee shop**, secondary
  **Café** and **Breakfast restaurant**, menu link, weekly photos, a reply to
  every review, posts for events. This is the biggest lever for the map pack.
- Same name/address/phone on Apple Maps, Tripadvisor, European Coffee Trip,
  VisitAarhus/AarhusGuide, Bing Places.
- Search Console: verify the domain, submit the sitemap, and track queries
  per keyword after 4–6 weeks.

## Tasks (after sign-off)

- [x] CLAUDE.md brand vocabulary update
- [x] Titles + descriptions da/en
- [x] Home: hero sub-line + intro copy; Useriøst + typo fixes
- [x] JSON-LD: enrich business, `@id` on all pages
- [ ] Image renames
- [x] `/morgenmad` + `/en/breakfast`
- [x] Shared ArticleLayout + `alternatePath` hreflang
- [x] `/viden` collection + drafts: bryggemetoder, vand, sourcing
- [x] `/guides/:slug` from EDB brew_guides (+ fallback)
- [x] Footer links (Morgenmad, Guides, Viden)
- [x] Build + verify: titles/meta in the built HTML, Rich Results Test, sitemap
- [ ] Off-site checklist handed over


## Review (2026-10-27)

Done; nothing committed. Production build has 31 pages, verified in `dist/`.
- URLs: `/morgenmad-i-aarhus`, `/en/breakfast-in-aarhus`,
  `/bryggeguides/v60-pour-over-bryggeguide`, `/viden/{bryggemetoder-til-kaffe,
  vand-til-kaffe,sourcing-af-specialty-kaffe}`, `/en/knowledge/{coffee-brewing-methods,
  water-for-coffee,how-speciality-coffee-is-sourced}`.
- The viden articles are `draft: true`: visible in dev, absent in prod. The
  section index + footer link appear only once something is published.
- Found and fixed: every canonical/hreflang URL lacked the trailing slash, and
  GitHub Pages 301s `/menu` → `/menu/`. Fixed via `pageUrl()`.
- Found and fixed: "1600-tallet" was wrong. The house is from 1702 (about page).
- The Rich Results Test is still to run after deploy (it needs a public URL).

Open:
- [ ] English brew guides: EDB's /brew_guides is Danish-only. Add English to
      the recipe files + endpoint, then drop the guard in `getBrewGuides`.
- [x] More public guides: espresso, filterkaffe (`kind: brewing` added in EDB),
      aeropress + stempelkande (NEW EDB recipes, proposed by Claude, which the user must
      confirm). All are allowlisted in `src/data/brew-guides.ts`. They go live only
      after EDB is deployed (the live feed has only pour_over today).
- [x] Filter guide: Fellow Aiden brewer, Fellow Ode grinder (7,1). The EDB summary
      for filterkaffe is staff-facing ("Stor kop med hank…"), so rephrase it in EDB.
- [x] Viden: processing article (`kaffens-forarbejdning-vasket-natural-honey` /
      `coffee-processing-washed-natural-honey`), linked from sourcing; brewing
      methods (da) links all five guides. Water: magnesium/calcium note.
- [ ] User review of the viden drafts + resolve the TODO(morˢ) comments.
- [ ] Photos (see the list in the chat / `heroBrief` + `imagesNeeded` frontmatter).
- [ ] POS: "Brownie m. vaniljeis" has English name "Cookie". Fix it in EDB.
- [ ] Image filename renames (not done).
- [ ] Off-site checklist (Google Business Profile etc.).

---

# Front page + stamp card teaser on mobile

Goal: the front page (and the stamp card teaser on top of it) should feel
designed for a phone, not a squeezed desktop. Audited at a 500px viewport
(Chrome's minimum window width); fixes target 360–430px phones.

## Findings

- **Teaser:** fixed over the content the whole time. The typed line and arrow
  sit on top of the hero tagline, headings and the hours table; the card
  covers the CTA buttons.
- **Hero:** wordmark is `w-1/3` (~160px) — small on a phone. Open/closed pill
  is absolutely placed with a big empty gap under the header. The tagline's
  0.2em tracking breaks it into a ragged two-liner. The three CTAs wrap 2 + 1.
- **Mors Display headings** ("Kaffebar i Aarhus…", "Vores kaffe", "Besøg os")
  inherit `letter-spacing: 0.2em` from the global `h1–h6` rule (6–7px), so
  the brush face reads as separate letters. Worst on the Founders photo.
- **Vores kaffe:** renders *no beans* (all widths, also in production) — the
  POS has no bean flagged `featured`, so the section is a heading, a button
  and ~400px of empty space.
- **Besøg os:** the hours `<dl>` spans the full width, left-aligned, while
  everything around it is centred.

## Decisions (confirmed with the user)

- Teaser on phones: compact card only. Brush-font headings: normal tracking
  everywhere. Beans: no code change; featured flags get set in the POS.

## Tasks

- [x] Teaser below lg (phones *and* tablets — the desktop layout had no free
      margin there): 120px card low bottom-right, typed line forced onto two
      lines (break after the dash) with a small arrow to its left, no rules
      text on the card; appears only after scrolling past the hero; card tucks
      while scrolling, and the line + arrow fade for good at the first scroll
      after they have been typed. Desktop unchanged.
- [x] Compact vs full layout decided at runtime, not by breakpoint alone:
      always compact below lg; above it, the script measures where the full
      layout's line + arrow would rest and goes compact if that hits any
      `[data-teaser-avoid]` element (the hero's wordmark, tagline, address and
      CTAs). Verified: iPad Pro 13 portrait (1032×1376) → compact; 1366×1024
      and 1512×862 → full, clear of the hero.
- [x] Compact shows on load too when it fits (same measurement, compact
      layout); it only waits for a scroll past the hero when even compact
      would hit the hero. Verified: 430×932, 820×1180, 1032×1376 show on
      load; 390×844 waits (the card would sit on "Ring til os").
- [x] Hero: wordmark 3/4 width on phones, open/closed pill in the flow above
      it, tighter tagline/address tracking, CTAs stacked full-width
      (max-w-xs); scroll chevron desktop-only.
- [x] `.font-mors { letter-spacing: normal }` in the base layer.
- [x] Hours: `<dl>` in a centred `max-w-xs` column.
- [x] Verify at phone width (500px, Chrome's minimum) + desktop; build green.

## Open

- "Vores kaffe" stays empty until beans are flagged `featured` in the POS.
- Not checked at a true 360–390px width (Chrome won't size the window that
  narrow); worth a look on a real phone.

---

# Jobs page (`/job`, `/en/jobs`) + footer section

Goal: cut down the 2–3 unsolicited applications a day landing in hej@mors.coffee.
The page shows the open positions list deliberately empty (but visibly a list),
and routes unsolicited applications to job@mors.coffee with an explicit note
that sending one means we keep the application/CV to reach out later.

## Tasks

- [x] `src/config.ts` — `jobEmail: 'job@mors.coffee'`.
- [x] `src/data/jobs.ts` — `JobPosition` type + `openPositions = []`. Adding a
      position later is one array entry; the page renders it instead of the
      empty state.
- [x] `src/i18n/da.ts` + `en.ts` — `nav.jobs`, `jobs.*`, `footer.jobs.*`,
      `seo.jobs.*`.
- [x] `src/i18n/ui.ts` — `getAlternatePath` mapping. Not added to
      `getNavItems` (header is already at six items).
- [x] `src/components/jobs/JobsPageBody.astro` + thin page wrappers.
- [x] `src/components/global/Footer.astro` — "Job" block under hours.
- [x] Verify: `npm run build`, load both pages.

## Verified

- Build green at 21 pages (was 19); both pages in the sitemap with hreflang
  pairs `/job` ↔ `/en/jobs`.
- Mailto links carry a subject (`Uopfordret ansøgning` / `Unsolicited
  application`) so job@ can be filtered.
- Consent note placed above the send button, so it is read before sending.
- Footer "Job" block renders on every page in both languages.

## Open

- No retention period is stated for kept applications. GDPR expects one;
  add it to `jobs.consent.body` once decided (e.g. 6 or 12 months).

---

# Gift card page (`/gavekort`, `/en/giftcard`)

Goal: an API-driven gift card page in both languages that is noticeably more
explanatory than the menu page — it has to teach people what a *klippekort*
is before it sells one.

## Decisions (confirmed with the user)

- English product copy: fall back to the Danish string when the POS has no
  `translations.name.en`. No hand-written English product names.
- Validity/expiry: say nothing. Only state what the API and `config.ts`
  already ground (bought and redeemed at the counter, one clip per item,
  in-store only).
- Discoverability: add to `getNavItems`, which feeds header, mobile menu and
  footer at once.

## Source data

`GET https://edb.mors.coffee/api/v1/products` → category `9-gavekort`:

| slug            | name                              | ex-VAT | incl-VAT |
|-----------------|-----------------------------------|--------|----------|
| `gavkort-2x-2x` | 2× bagværk + 2× varm/kold drik    | 120    | 150      |
| `gavkort-5x`    | 5× valgfri varm/kold drik         | 160    | 200      |
| `gavkort-10x`   | 10× valgfri varm/kold drik        | 300    | 375      |

The clip count is only in the product *name*, so it gets parsed out (summing
every `N×` token) with `properties.clips` as an explicit override.

## Tasks

- [x] `src/data/giftcards.ts` — `GiftCard` type + offline fallback array,
      matching the pattern of `data/menu.ts` / `data/beans.ts`.
- [x] `src/lib/api.ts` — `getGiftCards()`, clip parsing, incl-VAT price.
- [x] `src/i18n/da.ts` + `src/i18n/en.ts` — `nav.giftcards`, `giftcards.*`,
      `seo.giftcards.*`.
- [x] `src/i18n/ui.ts` — nav entry + `getAlternatePath` mapping.
- [x] `src/components/global/Header.astro` — desktop nav goes 5 → 6 items;
      tighten to `md:gap-6 lg:gap-10` so it doesn't overflow at 768–900px.
- [x] `src/components/giftcards/GiftCardPageBody.astro` — shared body, same
      pattern as `components/brand/BrandPageBody.astro`.
- [x] `src/pages/gavekort.astro` + `src/pages/en/giftcard.astro` — thin
      wrappers around the body, like `brand.astro` / `en/brand.astro`.
- [x] `src/styles/global.css` — `interpolate-size: allow-keywords` so the FAQ
      `<details>` can animate open with no JavaScript.
- [x] Verify: `npm run build`, then load both pages in the browser.

## Page structure

1. **Hero** — "Kun i butikken" badge, H1, lead explaining the clip card.
2. **Sådan virker det** — three numbered steps (buy, give away, we clip).
3. **The cards** — API-driven, clip dots, price, price-per-clip, and a
   derived "Bedst pr. klip" badge on the best-value card.
4. **Godt at vide** — native `<details>` FAQ, grounded answers only.
5. **Closing CTA** — address, opening hours, find-your-way + call buttons.

## Review

All tasks done. `npm run build` is green and both pages were checked in Chrome.

**What the page does**

`getGiftCards()` reads the `9-gavekort` category straight from the catalog API,
the same feed the menu page uses, and converts ex-VAT `price_kr` to the
incl-VAT prices customers see (150 / 200 / 375 kr.). Everything else on the
page is explanation rather than a price list: a lead that defines what a clip
card is, three numbered steps, per-card clip dots and a price-per-clip figure,
and a four-question FAQ.

**Derived, not hand-maintained**

- Clip counts are summed out of the POS product name (`2× … + 2× …` → 4), with
  `properties.clips` as an explicit override if the count should ever be stated
  rather than parsed.
- Price per clip is computed, so it tracks any price change in the POS.
- "Bedst pr. klip" goes to the genuinely cheapest per clip. The 4-clip and
  10-clip cards both land on 37,50 kr., so ties break toward the higher clip
  count — exactly one badge.
- The POS gives all three cards the same description. Rendering it three times
  side by side looked like a fault, so an identical description collapses into
  a single note under the grid; per-card wording still renders per card.

**Verified**

- Live API build: 18 pages, no `[mors-api]` fallback warning.
- Offline build (`MORS_API_URL` pointed at a dead port): falls back to
  `src/data/giftcards.ts` and renders the same prices, clips and badge.
- Both pages in Chrome: hero, steps, cards, FAQ accordion (opens with the
  native `<details>` animation, plus turns to minus) and CTA.
- hreflang pairs and the language switcher round-trip `/gavekort` ↔
  `/en/giftcard`; both are in the sitemap.
- Nav renders 6 items on desktop without overflow; the link appears in header,
  mobile menu and footer.
- Card content's min-content width is 180px against a 294px budget on a 390px
  phone, so nothing overflows.

**Left alone deliberately**

- No claim about expiry, refunds or whether clips cover beans/ceramics —
  nothing in the API or `config.ts` grounds those.
- English product names show the Danish strings, as agreed. Filling
  `translations.name.en` in edb makes them English with no code change.

## Follow-up: active-page nav highlight (done)

The current page was never marked in the nav. Two independent causes:

1. **The colour never applied.** `class:list` emitted both `text-ink/70` and
   `text-deep-red`; equal specificity means Tailwind's output order decides,
   and `text-ink/70` comes last. Fixed by emitting exactly one colour utility
   per link (`isActive ? 'text-deep-red' : 'text-ink/70'`). The mobile menu had
   the same bug between `text-ink` and `text-deep-red`.
2. **The match was too narrow.** `currentPath === item.href` breaks on a
   trailing slash and on section subpages — the crafts link points at one
   category, so `/haandvaerk/snedkeri/` matched nothing. Nav items now carry a
   `match` section root alongside `href`, compared by `isNavItemActive()` in
   `src/i18n/ui.ts`, which ignores trailing slashes and only accepts sub-paths
   on a segment boundary (so `/kaffe` never claims `/kaffebar`).

Also added `aria-current="page"` on the active link in both navs.

Verified: 11 edge cases for `isNavItemActive` pass (trailing slashes both
sides, craft subpages, segment boundaries, cross-language paths); every built
page carries exactly one `aria-current="page"` except home and the unlisted
brand page, which correctly carry none; the active link computes to
`rgb(113, 59, 42)` (deep-red) in Chrome on both `/gavekort` and
`/haandvaerk/keramik/`, header and mobile menu.

---

# 404 page (`/404`)

Fun coffee reference: the grind-size pun. Danish "Siden er malet for fint"
(this page was ground too fine), English "We ground this one too fine", with
the body copy searching the grinder, the French press and the espresso machine.

## Why it is one bilingual page rather than two

The site deploys to GitHub Pages, which answers every unknown path with the
single root `/404.html` — including paths under `/en/`. A nested
`src/pages/en/404.astro` builds to `dist/en/404/index.html`, which Pages will
never serve as an error page, so it was dropped.

Instead the one page ships Danish markup plus the English strings in
`data-alt-*` attributes, and a small inline script swaps text, hrefs,
`document.title` and `<html lang>` when the path is under `/en/`. Without
JavaScript the Danish default stands, which is the right fallback for a café in
Aarhus. The header and footer stay Danish either way; the EN/DA switcher is
right there in the header.

## Tasks

- [x] `src/i18n/da.ts` + `src/i18n/en.ts` — `notFound.*`, `seo.notFound.*`.
- [x] `src/components/notfound/NotFoundPageBody.astro` — shared body.
- [x] `src/pages/404.astro` — thin wrapper, `noindex`.
- [x] `src/components/shared/CTAButton.astro` — forward extra attributes so the
      buttons can carry `data-alt-*`. Benefits every caller.
- [x] `astro.config.mjs` — keep `/404` out of the sitemap.

## Review

Reuses what is already there rather than inventing: the cup is the same
geometry as the header's open/closed indicator, and the steam uses the
`animate-steam` keyframe already in `tailwind.config.mjs`. It draws with
`currentColor` under `text-deep-red` instead of repeating the stale `#8B1A1A`
literal the Hero still hardcodes.

**Verified**

- `/404` renders Danish; an unknown `/en/…` path swaps to English text, hrefs
  (`/en/`, `/en/menu`), title and `lang="en"`.
- `/endnu-en-side-der-ikke-findes` stays Danish — the path test is
  `/^\/en(\/|$)/`, so "en" as the start of another word does not match.
- `noindex, nofollow` is set; `/404` is out of the sitemap; no console errors.
- Build is green at 19 pages with the live API and no fallback warning.

**Note**

Under `prefers-reduced-motion`, `global.css` zeroes animation durations but not
delays, which would have held the content blank for up to 0.4s. The component
zeroes its own delays in that media query.

---

# Gift card rework: it is a digital Wallet pass, not a clip card

Two corrections from the user on 2026-09-21, both of which invalidated large
parts of the first version.

## 1. Brand vocabulary

**morˢ is a kaffebar, never a café.** Recorded in the repo's new `CLAUDE.md`
so it survives past this session. Applied to all 8 customer-facing strings,
not just the gift card ones: gift card copy and SEO in both languages, the
about-page SEO copy, and the English home SEO description.

Left alone as technical or external: schema.org's `CafeOrCoffeeShop`, the
`cafe-latte` menu id and the "Cafe latte" drink, the
europeancoffeetrip.com/cafe/… URL, and the `mors-cafe.jpg` asset filename.

## 2. The product is digital

The first version described buying a physical card that we punch a hole in.
Wrong on every point. What actually happens, per the user and the PDF and
Wallet screenshots they supplied:

buy in the kaffebar → receive a digital gift certificate (PDF with a QR code)
→ scan it, which opens `edb.mors.coffee/loyalty/<CODE>` → add to Apple or
Google Wallet in one tap, no app and no account → show the QR at the bar, and
the remaining count drops ("5× tilbage").

The certificate also prints **"Uden udløbsdato"**, which finally grounds the
expiry question that the first version had to stay silent on. There is now an
FAQ entry saying the cards do not expire.

Count wording followed the product: "klip" became "gange" / "uses", and
"pr. klip" became "pr. gang" / "per use". The badge is now "Bedste værdi".

## Imagery

The user's screenshots and PDF carry a live card (`MORS-QQQKKCGT`, 5×
remaining) with a working QR, so publishing them would have put a redeemable
card on the public site. Instead `WalletPassMockup.astro` recreates the pass
in HTML/CSS inside a phone frame: real pass background `#2D1D14` sampled from
the screenshot, the wordmark, the gold field labels, and a decorative QR built
from correct furniture (three finder eyes, timing rows) over a seeded fill, so
it renders identically every build and scans as nothing. The recipient name is
a neutral "Til dig" / "For you" rather than the real one from the screenshot.

The pass quotes a real card's scope, read from the API, so it stays true if
the POS wording changes.

## Also

- Dropped the POS boilerplate description from under the card grid. It said
  "Indløses ved disken — et klip pr. vare", which contradicted the whole page.
  Per CLAUDE.md, POS copy is not rewritten in the site, so the page simply
  stops showing a description that is identical across every card; a card with
  wording of its own still shows it. **The POS text should be updated in edb.**
- Removed a stale placeholder gift card from `src/data/products.ts` — an
  amount-based 500 kr "Gavekort til brug i caféen og webshoppen" in the crafts
  fallback, describing a product that does not exist.

## Verified

- Built output contains no "klip" at all, 12 "kaffebaren" and 17 "coffee bar",
  and every remaining "cafe" is an image filename, an external URL or the
  schema.org type.
- Both languages: steps, Wallet section, "4/5/10 gange" and "uses", five FAQ
  entries including the expiry one, and the pass mockup rendering.
- Build green at 19 pages against the live API with no fallback warning.
