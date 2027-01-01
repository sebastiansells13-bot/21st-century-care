# AGENTS.md

Instructions for AI coding assistants (Claude Code, Copilot, etc.) working in this repo.
This file describes **this specific client site**, cloned from `client-site-starter`.
Keep it up to date as the site diverges from the template.

## Commands

- **Dev**: `npm start` (runs Sass + Eleventy with hot reload at http://localhost:8080/;
  writes generated pages to `dev/`, serves images/CSS/fonts straight from `src/`, and
  cleans `dev/` and `docs/` on startup and shutdown)
- **Build**: `npm run build` (cleans output, compiles Sass, builds the Eleventy site with
  original, unoptimized media into `docs/`)
- **CI build**: `npm run build:ci` (GitHub Actions only — runs `npm run build`, then
  optimizes referenced images with `scripts/optimize-media.mjs`)

## Architecture

- **SSG**: Eleventy (11ty) v3, static output, no server runtime
- **Input**: `src/` — Markdown and Nunjucks (`.njk`) templates
- **Dev output**: `dev/` (generated pages only; removed when `npm start` stops)
- **Production output**: `docs/` (generated, not committed; built in CI, deployed via
  GitHub Actions to GitHub Pages)
- **Templates**: Nunjucks for layouts and pages; Markdown for blog posts
- **Styling**: Sass, compiled from `src/_includes/css/index.scss` to a content-hashed,
  cache-busted `index.<hash>.css` (see `assetPaths` in `eleventy.config.cjs`)
- **Content editing**: Pages CMS (`.pages.yml`) — the client edits structured content
  (posts, services, team members) through a GitHub-authenticated web UI with no code
  exposure. See `CMS-GUIDE.md` for the client-facing walkthrough.
- **Data**: `src/_data/business.json` holds the client's name, tagline, contact info,
  and social links, taken from the client's print flyer. `phone`/`fax` are separate
  fields (not a single combined field) — reference `business.*` in templates rather
  than hardcoding these details.
- **No custom domain yet**: `CNAME` is empty and the site deploys to the GitHub Pages
  *project* URL (`https://sebastiansells13-bot.github.io/21st-century-care/`), so
  `pathPrefix` in `eleventy.config.cjs` is set to `/21st-century-care/` and the
  sitemap/robots/feed addresses come from `SITE_ORIGIN`/`SITE_URL` there rather than
  using the sitemap plugin's `hostname` option (see the comment above that plugin call
  in `eleventy.config.cjs`). If the client buys a domain: set `CNAME`, switch
  `pathPrefix` back to `/`, and update `SITE_ORIGIN` and `SITE_URL`.
- **Deployment**: pushes to `main` build the site and deploy to GitHub Pages;
  pull requests run the build to catch errors but do not deploy.
- **Design direction** ("a path forward, rooted in place"): the visual language is
  meant to reflect what the site is about — recovery/community support in Southern
  New Mexico. Recurring motifs: a terracotta **rising sun** (behind the photo-hero
  arch, in the corner of plain heroes, off the corner of the homepage CTA band), an
  **Organ Mountains ridgeline** at the bottom of photo heroes, **adobe-arch** photo
  frames, and the "How to Get Started" steps drawn as a **dashed journey path** ending
  at a filled juniper "destination" stop. Reuse these rather than adding unrelated
  decoration.
- **Color palette**: three brand accents in `variables.scss` (`$color-accent` juniper
  green, `$color-accent-blue` desert sky, `$color-accent-warm` adobe terracotta) plus
  their pale `*-tint` backgrounds for section washes (`.section--tint-green/blue/warm`)
  — deliberately kept to these three plus a reserved `$color-safety` red used only by
  the crisis callout. Reuse these rather than introducing a fourth decorative hue.
  The page background is warm sand (`$color-bg`), with white (`$color-surface`) cards
  on top. Every text/background pair was checked at WCAG AA (≥ 4.5:1) — re-check if
  you change a color (note `#8f4222` is the AA-safe darker terracotta used for text on
  the adobe tint and in the step numbers; plain `$color-accent-warm` is decoration-only).
- **Photo hero** (`.hero--photo` in `components.scss`, used by Home/Services/Contact):
  a split layout — `.hero__content` (text, optional `.hero__actions` buttons) beside
  `.hero__media`, which frames the photo (`.hero__bg`) in an arch with the sun disc
  behind it (`.hero__media::before`); it stacks to one column below 52rem. The photo
  is shown as-is, with no color overlay, so text never sits on top of it. `.hero__eyebrow` is the small pill label
  above the `<h1>` (translated via `data-i18n`, plain text only — see each page for
  its own label, e.g. "What We Offer"). `components/hero-wave.njk`, included at the
  end of every `.hero--photo` block, draws the Organ Mountains ridgeline along the
  bottom edge (a faint juniper far ridge plus a solid near ridge) — the near ridge fills
  with `currentColor`, set by `.hero__wave` in `components.scss` (`$color-bg` by
  default). When the section right under the hero is tinted, set
  `{% set waveTint = "green" %}` (or `"blue"`/`"warm"`) before the include so the
  ridge matches it instead of leaving a sand stripe (Home and Services both do;
  Services' value must match `tintClass(0)`, its first category band). The plain (non-photo) `.hero`
  used by About/Services-category-intro/FAQ/Careers/Accessibility/Contact-details
  doesn't have a ridgeline — it gets a faint sun arc in its corner instead.
- **Service categories**: each entry in `src/_data/services.json` carries a
  `category` (Housing & Basic Needs / Health & Wellness / Skills & Independence /
  Community & Family — set in `.pages.yml` as a `creatable` select, so the client can
  add a new category from the CMS if needed). `services.njk` groups the flat list
  into one colored band per category via `services.list | groupby("category")` and
  the `tintClass` filter; the homepage keeps a flat `head(6)` slice instead of
  grouping, since it's only showing a preview.
- **Service icons**: `serviceIcon` filter (`eleventy.config.cjs`) maps a service title
  to an emoji by keyword, shown in a `.service-card__badge` circle that cycles through
  the three accent tints via `nth-child`. This is a stand-in for a real per-service
  icon/photo — if `service.icon` (the CMS's image field) is set, both `index.njk` and
  `services.njk` prefer that instead. Add a new keyword pair there before falling back
  to the generic "✨" for a service that doesn't match anything.
- **Crisis resources**: `components/crisis-callout.njk` (911 / 988 Suicide & Crisis
  Lifeline / Crisis Text Line / SAMHSA National Helpline) is included on Services,
  FAQ, Contact, and Resources. The Spanish copy gives the Spanish-language routes (988
  then press 2, text AYUDA to 988, text HOLA to 741741), so it is not a word-for-word
  translation: HOME reaches an English-speaking counselor. This is general public-safety information, not claimed as
  21st Century Care's own hotline — don't reword it to imply otherwise, and don't
  remove it without a reason beyond "the flyer didn't mention it" (it's standard
  duty-of-care content for a behavioral-health-adjacent site, independent of what's
  on the flyer). The Crisis Text Line entry (741741) was added from the real
  "Guide to Mental Wellness" pamphlet — see the Resources page note below.
- **Resources page** (`src/resources.njk`, `/resources/`): "A Guide to Mental
  Wellness," transcribed and lightly edited from a real scanned pamphlet the client
  presents to families (kept on file — ask before re-scanning/re-transcribing it).
  Unlike Team/Testimonials/Careers, this is **real client content, not a
  placeholder** — no `.sample-tag`. Two intentional edits from the source pamphlet:
  the legacy "1-800-273-TALK (8255)" Lifeline number was replaced with the current
  988 short code (via the shared crisis-callout, which already used 988), and the
  garbled survey-statistic sentence was rewritten for clarity while keeping the same
  41%/31% figures and citation. Fully bilingual (see "Spanish-language toggle"
  below), including the closing Sources paragraph — its framing sentences are
  translated, but the cited publications/agencies keep their original English
  titles (with a Spanish gloss in parentheses), since that's what a reader would
  search for. `legalName` in
  `business.json` ("21st Century Care, LLC") — this page's Sources line and the
  footer copyright are the two places it's used instead of the shorter `name`.
- **Header / mobile menu**: below 70rem the nav collapses behind a "Menu"
  button (`.nav-toggle` in `header.njk`, toggled by `src/_includes/js/nav.js`). That
  breakpoint is where the nav stops fitting on one row **in Spanish** (longer
  labels, e.g. "Preguntas Frecuentes"), not English — re-check it in both languages
  if a nav item is added. The collapse CSS is gated on a `.js` class that `nav.js`
  adds to `<html>`, so with scripts off the nav simply stays expanded. The EN/ES
  toggle sits outside `<nav>` (in `.site-header__actions`) so it's always one tap
  away, even with the menu closed.
- **`.wrapper` on the same element as another class**: several components
  (`services-grid` on the homepage, `contact-details`) share an element with
  `.wrapper`. Give those classes longhand `padding-top`/`padding-bottom` (and
  `margin-top`/`margin-bottom`), never the `padding`/`margin` shorthand — the
  shorthand silently wipes out `.wrapper`'s side gutter or centering (cards and
  contact details ran flush against the screen edge on phones because of this).
  `crisis-callout.njk` sidesteps it entirely by nesting the box inside its own
  `.wrapper` div.
- **Favicon/fonts**: `src/_includes/favicons/favicon.svg` (+ rasterized PNGs) is
  original artwork, not traced from the flyer's photographed logo — see CREDITS.md.
  The header shows the favicon SVG as a logo mark beside the wordmark. After editing
  `favicon.svg`, regenerate the PNGs with `sharp` (the apple-touch icon is rendered
  square and opaque, since iOS applies its own rounded mask). Fonts (Google Fonts,
  loaded in `base.njk`): **Fraunces**, a soft variable serif (`"SOFT" 100`), for
  h1/h2, the wordmark and the homepage intro; **Figtree** for everything else,
  including h3 card/step/FAQ titles.
- **Social share image**: `base.njk`'s Open Graph/Twitter tags default to the
  homepage hero photo; a page can override it with an `ogImage: /img/...` front-matter
  value (About/Services/Contact all do — see their own hero photo).
- **Meta descriptions**: every page sets its own `description:` front-matter value
  (falls back to `business.tagline`, then `metadata.description`, per `base.njk`) —
  don't let two pages share one again, search engines show a duplicate description
  as a real quality signal against the site.
- **Hero/photo source sizes**: the four hero/about photos are saved at 1600px wide
  (not their Commons originals) specifically to keep the webp CI output reasonable
  (each was ~300–450KB before this pass, now under it) — don't re-import a photo at
  its full multi-thousand-pixel original width without re-checking the built webp
  size in `docs/img/` after a build.
- **No blog posts yet**: `src/posts/` ships with no posts (the starter's default
  "sample blog post" — which told visitors to "edit or delete it from the Pages
  CMS" — was removed; that sentence was live and public). `blog.njk` shows a plain
  "No posts yet" state instead. Don't add a placeholder/sample post back in its
  place — either a real post or nothing.
- **`siteUrl` vs. `siteOrigin`**: both are global data defined once in
  `eleventy.config.cjs` so the absolute GitHub Pages project URL isn't hardcoded
  separately in four files. `siteUrl` already includes the `/21st-century-care` path
  (use it standalone, e.g. `feed.njk`, `robots.txt.njk`). `siteOrigin` is the bare
  origin — use it only where it's combined with something already piped through the
  `url` filter (which adds the path prefix itself), e.g. `sitemap.xml.njk`'s
  `item.url | url` and `base.njk`'s `page.url | url` / `pageImage`. Using `siteUrl` in
  those spots doubles the path prefix — see the comment by `siteOrigin`'s definition.
- **FAQ / Testimonials**: CMS-editable data files (`src/_data/faq.json`,
  `src/_data/testimonials.json`, wired up in `.pages.yml` the same way as
  `services`/`team`) rendered by `src/faq.njk` and `components/testimonials.njk`
  (skipped entirely when `testimonials.list` is empty, same pattern as `team.list`).
- **Careers**: `src/careers.njk` is a plain static page (not CMS-managed) — its two
  sample listings are hardcoded. If the client wants to self-edit job openings later,
  follow "Adding a new content type to the CMS" below rather than editing the
  hardcoded cards in place.
- **Referral PDF**: `src/_includes/files/referral-form.pdf` is a fillable AcroForm
  PDF (built with reportlab — see the form-field code if it ever needs a field added)
  passed through to `/files/referral-form.pdf` (`eleventy.config.cjs`'s
  `src/_includes/files` → `files` passthrough copy). Linked from Contact's "How to
  Get Started" section.
- **Spanish-language toggle**: same architecture as the one on `julia-ketsaa-remax` —
  `src/_includes/js/i18n-runtime.js` (loads first; exposes `window.t(key)` /
  `window.i18nLang()` from the `#i18n-data` JSON island in `base.njk`) and
  `src/_includes/js/i18n.js` (loads second; applies `[data-i18n]` text replacement
  and `[data-i18n-lang]` show/hide to the DOM, and powers the EN/ES buttons in the
  header) power the toggle, backed by the flat dictionary at `src/_data/i18n.json`.
  The choice persists per visitor via `localStorage`.
  - **What gets translated**: this site's own static chrome and hardcoded template
    copy — nav, footer, buttons, the Home/About/Services/FAQ/Careers/Accessibility/404
    pages' headings and prose, the "How to Get Started" steps, the crisis callout, the
    insurance info block, and the Resources page. Also: the browser tab title (each
    page's `titleKey` front matter names the dictionary key for its page name — add
    one to any new page), screen-reader labels and image alt text
    (`data-i18n-aria-label` / `data-i18n-alt`), service **category names** (see
    below), and office hours (`daysEs`/`timeEs` on each `business.hours` entry).
    Checked page by page in Spanish mode: the only visible English left outside
    CMS content is proper nouns (brand name, street address, email), the CCSS/PSS
    acronyms, `.sample-tag` notes, and the insurance block's bracketed
    "[Confirm which … plan(s) …]" prompt, which is an editorial placeholder for the
    client, like a `.sample-tag`.
  - **Services and FAQ (CMS, bilingual)**: each service has optional `titleEs` /
    `descriptionEs` fields and each FAQ entry has `questionEs` / `answerEs`, editable
    in Pages CMS next to the English fields ("… (Spanish)"). `index.njk`,
    `services.njk` and `faq.njk` render them through the `bilingual()` macro, so a
    blank Spanish field falls back to showing the English. All 20 services and 6 FAQ
    entries currently have Spanish. When adding a new bilingual CMS field, follow the
    same `<field>Es` naming and "Leave blank to show the English" description.
  - **What does NOT get translated, by design**: the rest of the CMS content (team
    bios, testimonials, blog posts) and the Careers page's two sample job listings.
    Those are still placeholders or empty, so there's nothing real to translate yet.
    Add `*Es` fields the same way as Services/FAQ when real content arrives. The one
    exception is service **category names**: they're CMS data, but
    a small fixed set, so `services.njk` looks each one up in `i18n.json` under
    `serviceCategory.<English name>` at build time. A category the client creates
    from the CMS with no matching entry shows its English name in both languages
    (never a raw key) — add a `serviceCategory.*` entry when that happens.
  - **Attributes and tab title**: `data-i18n-aria-label="key"` / `data-i18n-alt="key"`
    swap that attribute (add the attribute name to `TRANSLATED_ATTRS` in `i18n.js` to
    support another one). `<title data-i18n-title>` swaps only the page-name half of
    the tab title, before the " · 21st Century Care" suffix.
  - **Markup contract**: `data-i18n="key"` on an element with ONLY text as its
    child replaces its `textContent` — never put it on an element that also has a
    nested tag (a link, `<strong>`, etc.), since that would delete the nested tag.
    For a string that needs an embedded link/`<strong>`/interpolated
    `business.*` value, use the `bilingual(en, es, tag, isSafe)` macro
    (`macros/bilingual.njk`) instead — it renders full `en`/`es` HTML as sibling
    elements and toggles which one is visible via `data-i18n-lang` +
    `hidden`, rather than doing a text-only swap. See `crisis-callout.njk` or
    `insurance-info.njk` for the pattern, and `business.taglineEs` for how a
    `business.json` field gets an optional `*Es` sibling instead of a dictionary
    entry.
  - **`.sample-tag` disclaimers are never translated** (no `data-i18n`, always
    shown in English) — they're an editorial note for whoever manages the site,
    not real content for a visitor to read in their preferred language.
  - Reuse an existing key (`nav.services`, `cta.getDirections`, etc.) before adding
    a new one for the same word.

## Code style

- 2-space indentation, LF line endings, trim trailing whitespace, UTF-8 (per `.editorconfig`)
- Template formats: `.md`, `.njk`, `.html`
- Dates: UTC, Luxon filters `readableDate` (display) / `htmlDateString` (machine-readable)
- Passthrough assets live under `src/_includes/{img,favicons}`; don't reference images
  from anywhere else or the build won't copy them
- Don't hardcode content that a non-technical client might want to change — put it in
  `src/_data/` or a Pages CMS collection instead

## Adding a new page

1. Create `src/<page-name>.njk` with front matter `layout: layouts/page.njk`
2. Add it to `src/_data/navigation.json` if it belongs in the nav
3. If the client should be able to edit its content, add a matching entry to `.pages.yml`

## Adding a new content type to the CMS

1. Add a `collection` block to `.pages.yml` (see the `posts` entry as a template)
2. Create the corresponding Nunjucks layout under `src/_includes/layouts/`
3. Add a listing/index template if the content type needs its own index page
4. Document the new field set in `CMS-GUIDE.md` in plain language for the client

## Needs client review before this site is shared as "the real thing"

At the client's request, several sections were built out and populated with
**fictitious, clearly-placeholder content** so the finished shape of the site could
be seen before real information exists. Every one of these is flagged in the UI
with a `.sample-tag` (a dashed, muted-red note — see `components.scss`) and/or an
explicit comment in the relevant file. **Do not let any of the following be mistaken
for real information about this business without the client confirming it first:**

- **Team** (`src/_data/team.json`) — "Maria Gonzales," "James Whitfield," and
  "Destiny Ortiz" are invented names with invented bios. Their "photos" are
  generated initial-avatar SVGs (`src/_includes/img/team/avatar-*.svg`), not real
  photographs of anyone — deliberately, so nothing on the site could be mistaken
  for a real person's likeness. Replace with real staff (or leave `team.list`
  empty) once the client provides names/roles/bios/photos.
- **Testimonials** (`src/_data/testimonials.json`) — both quotes are invented,
  attributed only to "Program participant" (never a fake full name). Replace with
  real, consented client feedback, or leave `testimonials.list` empty — the
  homepage already skips the section when it's empty.
- **Hours** (`business.hours` in `business.json`) — Monday–Friday 8–5 is a
  generic placeholder, not confirmed with the client.
- **Insurance & Payment** (`components/insurance-info.njk`) — the Turquoise
  Care/Centennial Care rename is a verified public fact (New Mexico's Medicaid
  managed care program was renamed effective 7/1/24), but which specific managed
  care plan(s) this business is actually contracted with is NOT stated as fact —
  it's left as an explicit bracketed prompt for the client to fill in. Don't turn
  that bracket into an assertion without the client confirming it.
- **Careers listings** (`src/careers.njk`) — "Community Support Worker" and
  "Certified Peer Support Specialist" are sample job postings, not confirmed open
  positions.
- **Social handles** (`business.social` in `business.json`) — left empty on
  purpose (the footer already skips an icon when its handle is empty, same
  pattern as `team.list`/`testimonials.list`). A first guess
  ("21stcenturycarenm" / "21stCenturyCareNM") was tried and reverted after
  confirming those handles don't belong to this business — real ones don't
  exist to link to yet, and a dead 404 behind a footer icon reads worse in a
  client demo than no icon at all. Fill in real handles once the client has them.
- **Email address** (`business.email`) — left empty on purpose. An invented
  `info@21stcenturycarenm.com` was used earlier, but that domain isn't registered, so
  anyone could have bought it and received messages from people seeking care. The
  footer, Contact and Careers pages skip email when it's empty (Careers says "call
  us" instead), and so does copy that tells people how to reach us: the first "How to
  Get Started" step and Contact's referral line switch to `*NoEmail` dictionary keys
  ("Call or send a referral form", "and fax it to us"). The referral PDF has no email
  on it either, for the same reason (it collects Medicaid IDs and dates of birth). The FAQ's "How do I get
  started?" answer is CMS text, so it was simply edited to drop email. Add email back
  there by hand when a real address exists. Fill in a real address once the client
  has one on a domain they own.
- **Search indexing** (`metadata.preview` in `metadata.json`) — `true` while any
  item in this list is still a placeholder. It adds `<meta name="robots"
  content="noindex, nofollow">` to every page so sample staff, quotes and listings
  can't show up in search results. Set it to `false` at launch. (`robots.txt` stays
  `Allow: /` on purpose: blocking crawlers there would stop them from seeing the
  `noindex` tag and dropping pages they've already indexed.)
- **"How to Get Started" steps** (`components/get-started-steps.njk`) and the
  **FAQ answers** (`src/_data/faq.json`) — reasonable, generically-correct
  restatements of how CCSS/PSS work, but not confirmed against this specific
  business's actual intake process, hours, or policies (e.g. the FAQ's
  confidentiality answer is a standard boilerplate, not a reviewed legal
  statement). The Spanish versions (`questionEs`/`answerEs`, and the services'
  `titleEs`/`descriptionEs`) are translations of that same unconfirmed English, not
  reviewed by a native-speaking staff member. Have the client check both languages
  together.

## What NOT to do

- Don't commit `dev/` or `docs/` — both are build output
- Don't add a runtime backend/server — this is a static site by design
- Don't remove the `assetPaths` content-hashing — it's what makes the CDN cache safe
  to set far-future/immutable
- Don't add a contact-form backend or claim the contact form is "connected" until one
  is actually wired up — the form markup in `contact.njk` stays commented out
  (per METHODOLOGY.md in `client-site-starter`) until then
- Don't add a photo that reads as a specific real client or staff member of this
  business — the landscape photos (see CREDITS.md) and the team avatars (see
  "Needs client review" above) were both deliberately chosen to avoid that. A photo
  of an actual person representing "our client" or "our staff" requires the
  client's own, consented photography, not a stock stand-in
- Don't quietly turn any item in "Needs client review" above into unflagged,
  presented-as-fact content — if a fictitious value gets replaced with a real one,
  remove its `.sample-tag`/flag in the same change; if it's still a placeholder,
  keep the flag
