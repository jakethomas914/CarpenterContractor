# [Business Name] — Website

A static marketing website for a Southwest Florida carpentry and general
contracting business owned and personally operated by **Greg Felton**.

This is a marketing website, not an application: there is no backend, no
database, and no build step. It's plain HTML, CSS, and a small amount of
vanilla JavaScript, chosen specifically so the site is as simple as possible
to host and maintain long-term.

## Project structure

```
.
├── index.html            Homepage (hero, services, about, gallery, testimonials, service area, CTA)
├── contact.html          Contact page (contact info + quote request form)
├── css/
│   └── styles.css        All site styling (single stylesheet, CSS custom properties)
├── js/
│   └── main.js           Mobile nav toggle, scroll reveal, contact form handling
├── assets/
│   └── favicon.svg       Site icon
├── robots.txt
├── sitemap.xml
├── _headers              Netlify security headers (ignored by other hosts)
├── vercel.json           Vercel security headers (ignored by other hosts)
│
├── package.json          Dev-only tooling (linting + testing) — NOT a runtime dependency of the site
├── eslint.config.js       JS lint rules
├── .stylelintrc.json      CSS lint rules
├── .htmlvalidate.json     HTML lint rules
├── jest.config.js         Unit/integration test runner config
├── playwright.config.js   End-to-end/regression + accessibility test runner config
├── tests/
│   ├── unit/              Static + pure-function Jest suites
│   │   ├── main.test.js           Pure helpers (mailto, sanitize, year)
│   │   ├── html-js-contract.test.js  Selector / data-* / init() wiring
│   │   ├── security-headers.test.js  CSP + host-header four-way sync
│   │   └── site-invariants.test.js   Lead-capture, SEO, chrome parity
│   ├── integration/       DOM-wiring tests against jsdom fixtures (Jest)
│   └── e2e/               Real-browser regression + accessibility tests (Playwright)
├── .github/workflows/ci.yml   Runs lint + all tests on every push/PR
└── README.md
```

The `package.json` and everything under it is **developer tooling only** —
it has zero runtime dependencies and is never shipped to production. The
deployed site is still just `index.html`, `contact.html`, `css/`, `js/`,
`assets/`, `robots.txt`, and `sitemap.xml`.

## Running the site locally

No build tools, package manager, or server framework are required. Any of
the following work:

- Open `index.html` directly in a browser, or
- From the project root, run `npm run serve` (or `python3 -m http.server 8080`)
  then visit `http://localhost:8080`. The serve script only needs Python 3 —
  no `npm install` required for viewing the site.

Prefer a local HTTP server over `file://` when checking fonts, CSP, or the
contact form — some browsers restrict `mailto:` / font loading from file URLs.

## Deploying

Because this is a folder of static files, it can be deployed to almost any
static host with no configuration, for example:

- **Netlify** — drag-and-drop the folder, or connect the git repo (no build
  command needed; publish directory is the repo root).
- **Vercel** — import the repo as a static project (no build command).
- **GitHub Pages** — enable Pages on this repo, root directory.
- Any traditional web host — upload the files via FTP/SFTP.

`_headers` (Netlify) and `vercel.json` (Vercel) apply the security headers
described in the "Security" section automatically on those platforms.

### Contact form modes (operational runbook)

There is no backend. The form on `contact.html` supports two mutually
exclusive submission modes:

| Mode | When to use | How it works | Setup |
|---|---|---|---|
| **mailto (default)** | Any host; zero server config | JS intercepts submit, builds a `mailto:` URL from the fields, opens the visitor's email client | Keep `initContactForm()` in `init()` (`js/main.js`). Set `data-recipient` on the `<form>` to the real inbox. |
| **Netlify Forms** | Deployed on Netlify; want submissions in the Netlify dashboard | Browser POSTs the form to Netlify; no email client needed | Form already has `data-netlify="true"`, hidden `form-name=contact`, and `bot-field` honeypot. **Remove** the `initContactForm();` call inside `init()` so JS no longer `preventDefault()`s the submit. |

Constraints:

- Do not leave both modes active. With `initContactForm()` enabled, the
  submit handler always calls `event.preventDefault()`, so Netlify never
  receives a real POST.
- Changing the inbox means updating `data-recipient` on the form **and**
  every visible `mailto:` / JSON-LD email placeholder (`info@example.com`).
  For every `mailto:` anchor, the visible link text must equal the address in
  `href` (no pretty-print mismatch) — invariants lock that parity.
- `data-recipient` must stay a **non-empty email-shaped** address
  (`local@domain.tld`). Empty or non-email values still pass many identity
  greps but produce `mailto:?…` / broken client launches.
- Required fields (`name`, `phone`, `email`, `message`) rely on native
  HTML5 validation; the JS path only runs after the browser accepts the form.
- For Netlify Forms, the form’s `name="contact"` attribute **and** the hidden
  `form-name` input’s `value="contact"` must stay identical — Netlify keys
  submissions by that string. Renaming one side orphans dashboard entries.
- The `netlify-honeypot` attribute must equal the honeypot input’s `name`
  (currently `bot-field`). Keep that input `type="text"` (not `hidden`) so it
  remains a fillable spam trap; hide it with `.visually-hidden`, not
  `display: none`.

## Content you must update before launch

This site was built with **clearly marked placeholders** anywhere real
business information wasn't available yet. Search the project for the
following and replace them everywhere they appear:

| Placeholder | Found in | Replace with |
|---|---|---|
| `[Business Name]` | `index.html`, `contact.html` (title, nav, footer, JSON-LD) | Final business name |
| `info@example.com` | `index.html`, `contact.html` (JSON-LD, footer, contact form `data-recipient`) | Real business email |
| `https://www.example.com/` | `index.html`, `contact.html`, `robots.txt`, `sitemap.xml` (canonical, `og:url`, JSON-LD `url`, discovery files) | Final live domain — keep homepage `og:url` === canonical === JSON-LD `url` as the same string |
| `[add license number]` | Footer of both pages | Florida contractor license number, if applicable |
| `Licensed & Insured (add credentials)` | Trust strip on `index.html` | Confirm licensing/insurance status and update or remove this claim accordingly |
| Sample testimonials (marked with a "Sample" badge) | `#testimonials` section of `index.html` | Real client reviews |
| Gallery tiles ("Photos coming soon") | `#gallery` section of `index.html` | Real project photos |
| "Photo of Greg Felton — coming soon" | `#about` section of `index.html` | A real photo of Greg |
| Availability hours | `contact.html` (`.hours-row` under Availability) | Confirm actual working hours. Current locked copy: Mon–Fri `7:00 AM – 5:00 PM`, Saturday `By appointment`, Sunday `Closed` (`site-invariants`). |
| Service-area cities | JSON-LD `areaServed`, homepage `.area-chip`s, contact info list | Keep the same ordered city list in all three places when expanding coverage. |

Everything else on the site (owner name, phone number, service area, and
all service descriptions) reflects the information provided for this
project and should already be accurate — double check it regardless before
launch.

> Tip: your editor's project-wide "Find in Files" (or `grep -rn` from a
> terminal) for `[Business Name]`, `example.com`, and `[add` will surface
> every remaining placeholder.

## Design notes

- **Palette**: warm cedar/walnut tones paired with a soft cream background
  and a muted sage-green accent — evokes craftsmanship and natural
  materials without leaning on any particular existing contractor site's
  look.
- **Type**: [Fraunces](https://fonts.google.com/specimen/Fraunces) (serif)
  for headings, [Inter](https://fonts.google.com/specimen/Inter) for body
  text, loaded from Google Fonts.
- **Layout**: a single long homepage covering everything a homeowner needs
  (services, about, gallery, testimonials, service area) plus one dedicated
  Contact page — intentionally lean, since a one-person business doesn't
  need a deep, multi-page site.
- **Icons**: hand-authored inline SVGs, no icon font or icon library
  dependency.
- All interactive behavior (mobile menu, scroll-reveal animation, active
  nav highlighting, contact form) is in `js/main.js` with no external
  libraries.

## Making future content edits

Because there's no CMS, content changes mean directly editing the HTML
files in a text editor:

- Text content lives directly in `index.html` and `contact.html`.
- Colors, fonts, and spacing are controlled by CSS custom properties at the
  top of `css/styles.css` (the `:root` block) — change a value there to
  update it site-wide.
- To add a new gallery photo, replace one of the placeholder
  `.gallery-tile` blocks in `index.html` with an `<img>` tag pointing at a
  photo in a new `assets/gallery/` folder.
- To add a new testimonial, copy an existing `.testimonial-card` block and
  remove the `sample-badge` element once it's a real review.
- Theme tokens live in the `:root` block of `css/styles.css`. Key variables:

  | Token | Role |
  |---|---|
  | `--color-bg`, `--color-bg-alt`, `--color-surface` | Page / section backgrounds |
  | `--color-text`, `--color-text-muted`, `--color-ink` | Body and emphasis text |
  | `--color-wood*`, `--color-accent*` | Brand cedar + sage accents |
  | `--font-heading`, `--font-body` | Fraunces / Inter stacks |
  | `--container-width`, `--radius-*`, `--shadow-*`, `--transition` | Layout + motion |

## JavaScript ↔ HTML contract

`js/main.js` wires behavior through stable selectors. Renaming these without
updating both the HTML and JS (and the contract tests) will silently disable
features. Guarded by `tests/unit/html-js-contract.test.js` and
`tests/integration/dom-behavior.test.js`.

| Hook | Used by | Behavior |
|---|---|---|
| `.nav-toggle` + `.primary-nav` (`id="primary-nav"`, `aria-controls="primary-nav"`) | `initMobileNav` | Toggles `.is-open` and `aria-expanded`; closes on **every** `<a>` under `.primary-nav` (section links **and** `.nav-cta` Free Quote / `tel:`). Toggle must be `type="button"` with `aria-expanded="false"` initially. Do not narrow the close selector to `.nav-links a` — that leaves the overlay open after CTA/phone taps on mobile. Overlay layout is gated at `max-width: 920px`. At that breakpoint the closed menu needs **both** `opacity: 0` and `visibility: hidden`; `.is-open` restores `opacity: 1` + `visibility: visible`. Losing either pair makes Jest’s class toggle look fine while the UI stays invisible or permanently on. Desktop keeps `.nav-toggle { display: none }`; the `920px` block shows it with `display: inline-flex`. |
| `[data-current-year]` | `initFooterYear` | Sets text to the current four-digit year |
| `[data-reveal]` | `initScrollReveal` | Adds `.is-visible` on intersection (`threshold: 0.12`, `rootMargin: "0px 0px -60px 0px"`), then `unobserve`s. Falls back to immediate `.is-visible` if `IntersectionObserver` is missing. CSS also force-shows reveals under `prefers-reduced-motion: reduce`. **Default CSS sets `[data-reveal] { opacity: 0; transform: translateY(18px) }`**, so these nodes stay invisible/offset until JS runs (or reduced-motion CSS applies). `[data-reveal].is-visible` must restore **both** `opacity: 1` and `transform: translateY(0)` — opacity-only leaves content shifted down. |
| `[data-contact-form]` + `data-recipient` | `initContactForm` | On submit: `preventDefault`, build mailto from named fields (`name`, `email`, `phone`, `service`, `message`), redirect via `navigation.redirect`, set inner `[data-form-status]` (`role="status"`, class `form-status`) to exactly `Opening your email app to send this message…` (unicode `…`) and add `.is-visible` (CSS shows only `.form-status.is-visible`). Submit control stays `type="submit"` with classes `btn btn-primary btn-block` (`.btn-block` is `width: 100%`). |
| `main section[id]` + `.nav-links a[href^='#']` | `initActiveNavHighlight` | Sets `aria-current="true"` on the in-view section's nav link (homepage only; `rootMargin: "-45% 0px -50% 0px"`). Keeps observing (unlike scroll-reveal) so scrolling back still updates the current link |
| `.skip-link` → `#main-content` | Keyboard a11y (CSS + markup) | Both pages keep link text exactly “Skip to main content” targeting `id="main-content"` on `<main>`. CSS keeps it off-screen until `:focus`; skip `z-index` must stay above `.site-header`. Do not retarget the skip href without updating the landmark id. |

Nav / footer href constraints (easy to break when copy-pasting chrome between pages):

- **Homepage** primary nav **and** footer Explore section links must use bare `#services`, `#about`, … hashes — `initActiveNavHighlight` only selects `a[href^='#']`. Prefixed `index.html#…` links silently disable highlighting. Explore “Contact” stays `contact.html`.
- **Contact** primary nav **and** footer Explore section links must use `index.html#…` targets — bare hashes on that page scroll nowhere useful. Explore “Contact” stays `contact.html`.
- Header `.nav-cta` Free Quote and homepage “Get / Request a Free Quote” CTAs must point at `contact.html` (not a `mailto:` or external URL).

Other constraints:

- Both pages load a **synchronous** end-of-body `<script src="js/main.js">` (no `defer` / `async`) so `init()` runs after the hooks exist in the DOM. Every `<script src>` must stay under local `js/` (no CDN / analytics hosts) — a third-party script also forces a CSP `script-src` expansion and a new supply-chain dependency (`site-invariants` locks `src` starts with `js/`).
- `init()` call order is locked by contract tests: `initMobileNav` → `initFooterYear` → `initScrollReveal` → `initContactForm` → `initActiveNavHighlight`. Do not reorder in a way that drops or postpones lead capture.
- Homepage primary-nav section hashes are **bidirectional** with `<main>` `<section id>` values (same ids, same order): currently `services`, `about`, `gallery`, `testimonials`, `service-area`. Contact primary nav must target that same id list via `index.html#…`. Label parity alone is not enough — an “About” link pointing at `#services` still looks fine and breaks active-nav / cross-page jumps.
- Element `id` attributes stay **unique and non-empty** on each page (duplicates break `label[for]`, skip-link, `aria-controls`, and first-only `querySelector` matches). Homepage section ids must stay CSS-selector-safe (`^[a-z][a-z0-9-]*$`) because `initActiveNavHighlight` builds `.nav-links a[href="#` + id + `"]` — spaces, quotes, or CSS specials silently fail to match.
- Lead fields keep matching `id` / `name` / `label[for]` **and** the `FormData.get(…)` keys in `initContactForm` (`name`, `email`, `phone`, `service`, `message`); required fields use native HTML5 validation (no `novalidate`). Keep autocomplete hints (`name` / `tel` / `email`); honeypot `bot-field` stays `autocomplete="off"` + `tabindex="-1"`.
- Homepage service-card **`<h3>` titles** must stay selectable as contact `<option>` **labels** (plus “Not sure yet”). `buildMailtoUrl` reads the option **`value`**, which is usually identical to the label — except Decks, which intentionally abbreviates the value. Changing one side without the other corrupts lead triage without failing a label-only check. Do **not** add a blank / disabled / hidden first `<option value="">` — the first choice must be a real non-empty service so empty service lines never reach mailto/Netlify. Locked catalog order (`site-invariants`):

  | `<option value>` (mailto / Netlify body) | Visible `<option>` label (= homepage `<h3>`) |
  |---|---|
  | `Custom Trim & Millwork` | `Custom Trim & Millwork` |
  | `Custom Cabinetry & Built-Ins` | `Custom Cabinetry & Built-Ins` |
  | `Doors & Entryways` | `Doors & Entryways` |
  | `Decks & Outdoor Structures` | `Decks, Framing & Outdoor Structures` |
  | `Kitchen & Bath Remodels` | `Kitchen & Bath Remodels` |
  | `Repairs & Small Renovations` | `Repairs & Small Renovations` |
  | `Not sure yet` | `Not sure yet` |
- Mailto subject/body strings are inbox contracts: subject is always `New project inquiry from <name|website visitor>`; body lines are `Name:` / `Email:` / `Phone:` / `Service interested in:` then a blank line then the message. Renaming these breaks owner-side filters even when FormData keys stay correct (`tests/unit/main.test.js`).
- Form-status copy is also locked: after a successful mailto handoff, JS sets
  `[data-form-status]` text to exactly `Opening your email app to send this message…`
  (unicode ellipsis `…`, not three ASCII dots). “Fixing” the punctuation fails
  `html-js-contract` / integration assertions and confuses visitors mid-submit.
- `buildMailtoUrl` **percent-encodes** subject/body via `encodeURIComponent`. Service option values intentionally contain `&` (e.g. `Kitchen & Bath Remodels`); unencoded `&`, `?`, `#`, or `=` in fields would truncate or rewrite the mailto query string in many clients. Do not switch to raw string concatenation.
- Scroll-reveal hooks currently wrap lead-capture UI on `contact.html` (`.contact-info-card` + `.contact-form-card`) plus homepage service cards / gallery / testimonials / etc. A blocked or missing `js/main.js` therefore leaves the quote form at `opacity: 0`. Treat reveal CSS changes as lead-gen changes; see Architecture + Troubleshooting.
- Discovery files stay minimal: `sitemap.xml` lists **exactly** `/` and `/contact.html` (homepage `priority` `1.0`, contact `0.8`, both `changefreq` `monthly`); `robots.txt` has **exactly one** `Sitemap:` line. Extra staging URLs or duplicate Sitemap directives still look “present” to soft checks but confuse crawlers.
- When editing shared chrome, keep **both** pages in sync for: brand home `href="index.html"`, shared stylesheet `css/styles.css`, `theme-color` (must match `--color-bg`, currently `#faf6f0`), viewport meta exactly `width=device-width, initial-scale=1.0`, favicon `assets/favicon.svg` with `type="image/svg+xml"`, Google Fonts stylesheet URL (**keep `display=swap`** so text is not invisible while webfonts load; the URL must still request **Fraunces** and **Inter** to match `--font-heading` / `--font-body`; the full `fonts.googleapis.com/css2?…` href string must be **identical** on both pages), **and** both font preconnects: `fonts.googleapis.com` **plus** `fonts.gstatic.com` **with** `crossorigin` (font CORS). Dropping the googleapis preconnect still “works” but slows first paint; dropping gstatic `crossorigin` breaks font CORS. Local `assets/` / `css/` / `js/` `href`/`src` values must also resolve on disk (broken paths still “look fine” until a cold load).
- **Primary-nav label parity**: homepage and contact `.nav-links` keep the **same visible labels in the same order**. Href prefix rules above are separate — “Services” renamed to “What we do” on only one page still passes hash checks and fails `site-invariants`.
- **Footer / tagline chrome parity** (beyond phone/mailto): the footer **Contact** `<ul>`, footer **brand blurb** `<p>`, and header `.placeholder-tag` tagline(s) must stay byte-identical across both pages after normalizing whitespace. Editing the contact-page footer alone is a common copy-paste miss.
- **Visible phone text ↔ `tel:` digits**: every `tel:` href on a page shares one digit string, and each phone link’s visible text digits must equal that string **or** be a suffix of it (country-code `+1` may appear only in the href). Non-breaking hyphens (`&#8209;`) are fine — strip non-digits before comparing.
- Document shell parity: both pages keep `<html lang="en">` and
  `<meta charset="UTF-8">`. Dropping either breaks screen-reader language
  announcement / non-ASCII glyph decoding without failing most content checks.
- Every relative `*.html` `href` (including `index.html#…` / `contact.html`)
  must target a file that exists on disk. Copy-paste typos (`contct.html`,
  stale third-page names) still look fine in the browser until someone
  follows the link — invariants walk hrefs and `fs.existsSync` them.
- **Accessible chrome names** (locked by `site-invariants`; easy to drop during SVG/copy edits):
  - Brand `<a class="brand">` keeps `aria-label` that **includes the JSON-LD business `name`** (currently `[Business Name] — Home`). Visible `.brand-text` alone is not enough for the accessible name when the mark SVG is present.
  - Brand-mark and nav-toggle SVGs keep `aria-hidden="true"` so assistive tech does not announce decorative path noise beside the brand name / “Toggle navigation menu” button.
  - Both pages keep `<nav class="primary-nav" … aria-label="Primary">` — landmark name drift makes SR nav discovery inconsistent after chrome copy-paste.
  - Nav-toggle `aria-controls` must **equal** the `.primary-nav` `id` (extract-and-compare — do not hardcode both sides to a shared typo).
  - Skip link visible/AT name stays exactly `Skip to main content` (not a shortened “Skip”); CSS keeps it off-screen until `:focus`, and `.skip-link` `z-index` must stay **above** `.site-header` so focus is not covered by sticky chrome.
  - Any future `target="_blank"` link must include `rel` with `noopener` (tabnabbing). The site currently has no blank targets; the invariant still enforces the rule when one is added.
- **Business-name dual-honesty beyond OG**: both pages’ meta descriptions **and** the contact `<title>` must include the JSON-LD business `name`. Founder dual-honesty is separate (below); launching the rename from `[Business Name]` in only the header leaves tab/SERP identity stale.
- **Open Graph / founder dual-honesty** (homepage only — contact intentionally omits OG and relies on its meta description as the share fallback): required props are `og:type=website`, `og:title`, `og:description`, `og:url`. `og:url` must equal the homepage `rel=canonical` href **exactly** (same string, not merely same origin). JSON-LD `url` must also equal that canonical. `og:title` must stay aligned with the homepage `<title>` after HTML-entity decoding (e.g. `&amp;` vs `&` — share cards should not disagree with the browser tab). `founder` must appear consistently in JSON-LD, the about heading (`Meet {founder}`), both pages’ meta descriptions, and `og:description`. Renaming the owner in one surface alone fails invariants and produces contradictory SERP/share cards.
- Homepage JSON-LD stays `@type: GeneralContractor` with non-empty `name` / `founder` / `telephone` / `email` / `url` / `description`, `areaServed` array, and `address` as `PostalAddress` with `addressRegion: "FL"` + `addressCountry: "US"`. `telephone` must stay `+1-NANP` shaped (`+1-239-440-2416`) so rich results match the visible `tel:` links.
- Keyboard focus posture: lead inputs may use `outline: none` **only** with the compensatory `box-shadow` + accent border ring; `.btn` must **not** strip the native focus outline; `.nav-links a:focus-visible` keeps a wood-colored cue for keyboard users.
- Primary CTA contrast: `.btn-primary` keeps `background-color: var(--color-accent)` with `color: #fff` (hover uses `--color-accent-dark`). Existence of the class is not enough — transparent/ink fill makes Free Quote / Send Message disappear on light surfaces. `.btn-block` stays `width: 100%` for the lead-form submit control.
- Netlify lead fields (`form-name`, `bot-field`) must stay **nested inside** the `[data-contact-form]` `<form>`. Attributes that match outside the form still look correct to soft greps but are ignored by Netlify POST and `FormData`.
- Service-area cities stay in **three** places that must match in order: JSON-LD `areaServed`, homepage `.area-chip` labels, and the contact-page service-area list. Current locked order: Naples → Fort Myers → Bonita Springs → Estero → Cape Coral → Marco Island → Sanibel. Editing only the marketing chips leaves SEO / contact copy stale.
- Sticky header + mobile overlay stacking: `.site-header` stays `position: sticky; top: 0` with a stacking `z-index`; at `max-width: 920px` `.primary-nav` is `position: absolute; top: 100%` under that header. Losing sticky/`top`/`z-index` makes the open menu paint under page content even when `.is-open` toggles correctly.
- Default `html { scroll-behavior: smooth }` is intentional for in-page nav; under `prefers-reduced-motion: reduce` it must fall back to `scroll-behavior: auto` (same media query that force-shows `[data-reveal]`).
- Discovery schema: `sitemap.xml` keeps the `0.9` urlset namespace (`xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"`). Dropping or swapping it still leaves `<loc>` rows greppable while some crawlers reject the file.
- **JS ↔ CSS toggle-class contract**: `main.js` only flips class names —
  CSS must keep selectors for `.primary-nav.is-open`,
  `[data-reveal].is-visible`, and `.form-status.is-visible`. The status
  element defaults to `.form-status { display: none }` and becomes
  `.form-status.is-visible { display: block }`. Removing those rules leaves
  Jest green while the UI stays invisible.

`module.exports` (browser no-op via `typeof module` check) exposes pure helpers
`sanitizeForHeader`, `buildMailtoUrl`, `getYear`, the `navigation` seam (tests
spy on `navigation.redirect` because jsdom cannot assert real location
changes), and the `init*` / `init` entry points for integration tests. The
export surface is locked by invariants — do not drop `navigation` or any
`init*` name without updating `tests/unit/site-invariants.test.js` and this list.

## Architecture notes / code design decisions

This section documents the reasoning behind a few deliberate trade-offs, in
case they come up in a future review:

- **No framework, no build step.** For a 2-page marketing site maintained
  by a non-developer long-term, the lowest-risk architecture is plain
  static files: nothing to upgrade, no `node_modules` in production, no
  build pipeline that can break, and it runs on literally any static host.
- **Some markup duplication between `index.html` and `contact.html`**
  (header/nav/footer). With only two pages, a templating/build layer to
  eliminate ~60 lines of duplication would add more long-term maintenance
  risk (a build step, a templating dependency) than it removes. Each file
  is self-contained and comments mark the shared blocks so they're easy to
  keep in sync; if the site grows past a handful of pages, revisit this
  with a static site generator (e.g. Eleventy/Astro).
- **No inline styles or inline event handlers.** All presentation lives in
  `css/styles.css`; all behavior lives in `js/main.js`. This keeps
  concerns separated, makes the CSS lintable/consistent, and is what
  allows the strict Content-Security-Policy described below.
- **`js/main.js` is a single IIFE, not a bundle.** Pure helpers
  (`sanitizeForHeader`, `buildMailtoUrl`, `getYear`) are grouped separately
  from DOM-wiring (`initMobileNav`, `initContactForm`, etc.). The file
  conditionally does `module.exports = {...}` at the end — a no-op in the
  browser — so Jest can `require()` both the pure helpers and the `init*`
  entry points (integration tests call them against jsdom fixtures).
- **Scroll-reveal assumes JS always loads.** `[data-reveal]` is hidden with
  `opacity: 0` in CSS until `initScrollReveal()` adds `.is-visible` (or the
  visitor has `prefers-reduced-motion: reduce`). That includes the contact
  info card and quote form. This is a deliberate motion choice, not progressive
  enhancement: a network/CSP/deploy failure that blocks `js/main.js` makes
  lead-capture UI invisible. Do not add `data-reveal` to other critical
  controls without accepting the same dependency; prefer removing the hook
  from lead cards (and updating contract tests) if you need a no-JS fallback.
  (Open PR #44 proposes an `html.js-reveal` gate — do not document that as
  current behavior until it merges.)

## Development tooling (lint + tests)

The site itself has no dependencies, but this repo includes dev-only
tooling to keep it high-quality over time. To use it:

```bash
npm install                 # one-time setup (dev dependencies only)
npx playwright install      # one-time: downloads browsers for e2e tests

npm run lint                # ESLint (js/) + Stylelint (css/) + html-validate (html)
npm run lint:fix            # auto-fix what can be auto-fixed

npm run test:unit           # Jest: pure-function + DOM-integration tests
npm run test:e2e            # Playwright: real-browser regression + accessibility tests
npm test                    # everything above
```

`.github/workflows/ci.yml` runs all of this automatically on every push and
pull request.

### Linting

| Tool | Checks | Config |
|---|---|---|
| ESLint | `js/main.js` and the test suite itself | `eslint.config.js` |
| Stylelint (`stylelint-config-standard`) | `css/styles.css` | `.stylelintrc.json` |
| html-validate (`html-validate:recommended`) | `index.html`, `contact.html` | `.htmlvalidate.json` |

All three currently pass with zero errors. Notable fixes made during the
initial lint pass: removed all inline `style="..."` attributes in favor of
CSS classes, switched void elements (`<meta>`, `<link>`, `<input>`) to
HTML5-style (no trailing `/>`), added non-breaking hyphens/spaces to
visible phone numbers so they don't awkwardly line-wrap, and added a
`type` attribute to the honeypot input.

### Testing

| Layer | Tool | Location | What it covers |
|---|---|---|---|
| Unit (pure) | Jest | `tests/unit/main.test.js` | Mailto URL construction (subject/body triage prefixes + percent-encoding of `&` / `?` / `#` / `=`), CR/LF header sanitization, year formatting — no DOM. |
| Unit (contracts) | Jest | `tests/unit/html-js-contract.test.js` | Selector / `data-*` / `init()` order + FormData field names; homepage bare-hash vs contact `index.html#` nav rules; mobile-nav close on all `.primary-nav a`; form field id/name/label pairing; lead cards marked `data-reveal`; form-status copy + class. |
| Unit (security) | Jest | `tests/unit/security-headers.test.js` | `_headers` ↔ `vercel.json` parity; CSP four-way sync with HTML `<meta>` tags; exact `frame-ancestors 'none'`, no `'unsafe-eval'`, embed/worker/media posture (see Security). |
| Unit (invariants) | Jest | `tests/unit/site-invariants.test.js` | Cross-file lead-capture identity (mailto/tel/JSON-LD `GeneralContractor` + `+1-NANP` phone; visible mailto text ↔ href; visible phone digits ↔ `tel:`), SEO discovery cardinality + sitemap `0.9` xmlns + priority/changefreq tokens, Open Graph / founder dual-honesty (`og:url` === canonical === JSON-LD `url`; `og:title` ↔ `<title>`), business-name dual-honesty (meta descriptions + contact `<title>`), chrome/footer drift (Explore hrefs, shared `css/styles.css`, primary-nav **label order**, footer Contact/`brand` blurb/`.placeholder-tag` parity), quote CTA destinations, service catalog labels **and** option value↔label pairs (no blank first option), service-area triple parity (`areaServed` / chips / contact list), Availability hours rows, skip-link name/z-index / `theme-color` ↔ `--color-bg`, font `display=swap` + Fraunces/Inter ↔ CSS stacks + googleapis/gstatic preconnects + favicon `image/svg+xml` + viewport tokens + on-disk local asset refs, CTA contrast (`.btn-primary` accent/white + `.btn-block` width), sticky header bg/`z-index` + mobile-nav `920px` overlay stacking (closed `opacity`+`visibility`), Netlify `name`↔`form-name` + honeypot attr/`type=text` + fields nested in form, submit `btn-block`, focus rings / `:focus-visible`, primary-nav ↔ section-id bidirectional parity, unique/selector-safe ids, local-only `script src` under `js/`, HTML referrer meta ↔ host Referrer-Policy, accessible chrome (`brand` `aria-label` ⊇ JSON-LD name; brand/nav-toggle SVG `aria-hidden`; `aria-label="Primary"`; nav-toggle `aria-controls` ↔ nav `id`; `target=_blank` ⇒ `rel`+`noopener`), `main.js` export surface, CI workflow gates. |
| Integration | Jest + jsdom | `tests/integration/dom-behavior.test.js` | DOM ↔ `js/main.js` wiring: mobile nav (including `.nav-cta` close), footer year, scroll-reveal (with/without `IntersectionObserver`; `.is-visible` opacity + translate restore), active-nav, contact form → mailto redirect + status, `data-recipient` CRLF sanitization. |
| End-to-end / regression | Playwright (Chromium + Mobile Safari emulation) | `tests/e2e/homepage.spec.js`, `tests/e2e/contact.spec.js` | Real-browser rendering: titles, heading hierarchy, alt text, nav scrolling, mobile menu, internal 404 checks, CSP-violation checks, form fill + HTML5 validation + submit. |
| Accessibility | Playwright + `@axe-core/playwright` | `tests/e2e/accessibility.spec.js` | Automated WCAG 2 A/AA scan of both pages (0 serious/critical violations). |

Current status: **238 Jest tests + 38 Playwright tests, all passing**
(Playwright: 19 specs × desktop Chromium + Mobile Safari/iPhone 13 → 38 runs).
`js/main.js` statement coverage is **98.75%** (~99%) via `npm run test:unit:coverage`
(only the live `navigation.redirect` assignment is uncovered — tests spy the seam).

When editing markup or CSP, prefer the contract/invariant suites above as the
source of truth for “what must stay in sync” — they exist specifically to catch
silent cross-file drift that e2e alone often misses.

### Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and on every pull
request:

1. Node **22** + `npm ci`
2. `npm run lint` (ESLint + Stylelint + html-validate)
3. `npm run test:unit` (Jest)
4. `npx playwright install --with-deps chromium webkit`, then `npm run test:e2e`
5. `npm audit --audit-level=high`
6. Uploads `playwright-report/` as a CI artifact (14-day retention), even on failure

Locally, Playwright starts its own static server on port **4173**
(`python3 -m http.server 4173` via `playwright.config.js`). CI always
starts a fresh server; locally it reuses one if already running.

`playwright.config.js` operational contract (edit carefully — e2e count and
flake posture depend on it):

| Setting | Value | Why it matters |
|---|---|---|
| `testDir` | `./tests/e2e` | Specs outside this folder never run in CI. |
| Projects | `chromium-desktop` (Desktop Chrome) + `mobile-safari` (iPhone 13) | 19 specs × 2 projects = **38** runs; dropping a project silently halves coverage. |
| `fullyParallel` | `true` | Specs share no mutable server state; keep it that way. |
| `forbidOnly` | `!!process.env.CI` | A leftover `test.only` fails CI instead of shipping a one-spec suite. |
| `retries` | `2` in CI / `0` locally | Flakes retry in Actions only — don’t “fix” intermittent failures by raising local retries. |
| `use.baseURL` | `http://127.0.0.1:4173` | Must match `webServer.url` / the python static server port. |
| `use.trace` | `retain-on-failure` | Failed runs keep a trace for the `playwright-report` artifact. |
| `webServer.timeout` | `20000` | Cold `python3 -m http.server` must bind within 20s or the job fails before any spec runs. |
| `webServer.reuseExistingServer` | `!process.env.CI` | Local `npm run test:e2e` reuses an already-running :4173; CI always starts fresh. |

## Security

This is a static, backend-less site, which already eliminates most
categories of web vulnerability (no server code, no database, no user
authentication, no server-side template injection). The hardening below
covers what's left:

- **Content-Security-Policy** is set in **four places that must stay aligned**
  when you change allowed origins: the `<meta>` tags in `index.html` and
  `contact.html`, plus `_headers` (Netlify) and `vercel.json` (Vercel).
  Locked by `tests/unit/security-headers.test.js`. Rules of the sync:

  | Copy | Must match host CSP? | Notable differences |
  |---|---|---|
  | `_headers` / `vercel.json` | Each other, exactly | Include `frame-ancestors 'none'` **exactly** (HTTP-only — do not append host allowlists). Site-wide: Netlify `/*`, Vercel `/(.*)`. |
  | `index.html` `<meta>` | Host CSP minus `frame-ancestors` | `script-src 'self' 'unsafe-inline'` for the static JSON-LD block (hash allowlists were rejected — regenerating a SHA on every JSON-LD edit conflicts with “safe for a non-developer to edit”). Never add `'unsafe-eval'`. |
  | `contact.html` `<meta>` | Shared fetch allowlists + `form-action` | `script-src 'self'` only (no JSON-LD / no `'unsafe-inline'`). Must not be more permissive than the host policy. |

  Shared allowlists: `style-src` / `font-src` = `'self'` + Google Fonts;
  `form-action 'self' mailto:` (Netlify POST **and** the JS mailto path);
  `img-src 'self' data:`; `connect-src` / `default-src` / `base-uri` `'self'`;
  `object-src 'none'`. Prefer **omitting** `frame-src` / `child-src` / `worker-src` / `media-src`
  so `default-src 'self'` applies; if you add them, keep tokens to `'self'` / `'none'` only.
- **No inline styles or event handler attributes anywhere** — besides
  being cleaner code, this means the CSP `style-src` needs no
  `'unsafe-inline'` exception.
- **Headers that can only be set via a real HTTP response** are provided via
  `_headers` (Netlify) and `vercel.json` (Vercel) and applied automatically on
  those platforms. Locked exact values (both hosts must match):

  | Header | Locked value |
  |---|---|
  | `X-Frame-Options` | `DENY` |
  | `X-Content-Type-Options` | `nosniff` |
  | `Strict-Transport-Security` | `max-age=63072000; includeSubDomains; preload` |
  | `Permissions-Policy` | `camera=(), microphone=(), geolocation=(), payment=()` |
  | CSP `frame-ancestors` | `'none'` exactly (no host allowlists appended) |

  If you use a different host, configure the same headers there for full
  protection against clickjacking, MIME-sniffing, and protocol downgrade.
- **`Referrer-Policy: strict-origin-when-cross-origin`** (exact value on both
  hosts **and** on each page’s `<meta name="referrer">`) limits how much of
  your URL is leaked to other sites when a visitor clicks an outbound link.
  Do not “simplify” to `no-referrer` or `unsafe-url`, and do not let the HTML
  meta drift from the host header — invariants require all four copies.
- **Contact form input sanitization.** The mailto builder
  (`sanitizeForHeader` in `js/main.js`) strips CR/LF characters from the
  `data-recipient` attribute **and** name/email/phone/service fields before
  they're placed into the `mailto:` URL, as defense-in-depth against
  email-header injection. Covered by unit + integration tests.
- **No `innerHTML`/`eval`/`document.write` anywhere in `js/main.js`** — all
  DOM text updates use `textContent`, so there's no DOM-based XSS surface
  even though the codebase has no build-time sanitizer.
- **Honeypot field + Netlify's built-in spam filtering** on the contact
  form (`bot-field`) for when the site is deployed on Netlify; the field
  is hidden from sighted users via the same `.visually-hidden` pattern
  used for screen-reader-only text (not `display: none`, so it still
  works as an anti-bot honeypot).
- **`npm audit --audit-level=high`** runs in CI on every push. The audit
  surface is **dev tooling only** and never ships to production. If CI fails
  on audit, run `npm audit` locally and refresh the lockfile with a **safe**
  bump (`npm audit fix` for high/critical transitive fixes only, or a tiny
  lockfile pin for packages like `ws` / `cross-spawn` / `source-map-js` /
  `brace-expansion`). Prefer a small lockfile delta over a full rewrite that
  churns Jest majors. Never run `npm audit fix --force` — it wants breaking
  downgrades (e.g. stylelint@7 / eslint@4 / jest@29 / `jest-environment-jsdom@28`)
  that break this repo’s tooling. When a nested transitive (today: `parse5`
  via `jsdom` / `@types/jsdom`) has no non-breaking parent bump yet, pin it
  with a **single-package** `overrides` entry in `package.json` (currently
  `"parse5": "8.1.1"`) rather than `--force`. Do not weaken or remove the CI
  gate; residual moderates that only clear with `--force` can stay.
- **No secrets, API keys, or credentials** anywhere in the repo — there's
  nothing to leak because the site has no backend to authenticate to.
- **HTTPS-only absolute URLs**: every absolute `href` / `src` / `content`
  URL in the HTML must stay on `https://` (locked by invariants). Today the
  only third-party hosts are the two Google Fonts domains; do not introduce
  `http://` CDNs, mixed-content previews, or protocol-relative `//…` URLs.

## Troubleshooting & common pitfalls

| Symptom | Likely cause | Fix |
|---|---|---|
| Fonts missing / CSP console errors after adding a CDN or analytics script | CSP allowlists are strict and duplicated | Update **all four** CSP copies together (see Security table). Prefer hosting assets under `assets/` so `'self'` is enough. Never add `'unsafe-eval'` or wide `frame-src` / `media-src` / `worker-src` allowlists. |
| Netlify Forms dashboard stays empty | `initContactForm()` still intercepts submit | Remove `initContactForm();` from `init()` in `js/main.js` (see contact-form runbook above). Redeploy. |
| mailto form does nothing / opens blank | Inbox still `info@example.com`, empty/non-email `data-recipient`, or opened via `file://` | Set `data-recipient` to a real `local@domain.tld` (and other email placeholders); serve over `http://localhost`. |
| Internal “page missing” after a chrome edit | Relative `*.html` href typo / stale third-page name | Keep only on-disk targets (`index.html`, `contact.html`); invariants walk relative hrefs. |
| One page loads different fonts / FOIT than the other | Fonts stylesheet href drifted between pages | Keep the exact same `fonts.googleapis.com/css2?…` string (with `display=swap` + Fraunces/Inter) on both pages. |
| Form status never appears even though JS sets `.is-visible` | CSS lost `.form-status { display: none }` / `.form-status.is-visible { display: block }` | Restore the JS ↔ CSS toggle-class rules (see contract above). |
| Screen reader speaks wrong language / mojibake | Dropped `lang="en"` or `charset="UTF-8"` on one page | Restore both declarations on `index.html` and `contact.html`. |
| Mixed-content / insecure font or meta URL | Absolute `href`/`src`/`content` used `http://` | Keep every absolute URL on `https://` (invariants enforce this). |
| Form submit blocked by CSP (`form-action`) | Host/meta CSP missing `mailto:` or `'self'` | Keep `form-action 'self' mailto:` on every CSP copy — `'self'` alone breaks mailto; `mailto:` alone breaks Netlify Forms POST. |
| Active nav highlight never moves on homepage | Nav links use `index.html#…` instead of bare `#…` | Restore bare hashes in the homepage `.nav-links` list (see contract above). |
| Active nav skips a section / jumps to the wrong label | Primary-nav hashes drifted from `<section id>` order (or contact `index.html#` list diverged) | Keep homepage nav hashes **equal** to `main section[id]` in order; mirror that same id list on contact via `index.html#…`. |
| Skip link / label / mobile toggle targets the wrong node | Duplicate or empty `id` attributes on a page | Keep ids unique per page; section ids stay `[a-z][a-z0-9-]*` so active-nav `querySelector` can match them. |
| CSP / supply-chain surprise after adding analytics | Non-local `<script src>` (CDN) without CSP + allowlist updates | Keep script `src` under `js/` only, or update **all four** CSP copies + invariants together. |
| Contact “Explore” / section links go nowhere | Contact nav uses bare `#…` hashes | Use `index.html#section` on `contact.html` only. |
| New service on homepage missing from quote form | Catalog / `<option>` drift | Add a matching `<option>` (label must equal the service-card `<h3>`); keep value↔label pairs (Decks value is shorter); `site-invariants` enforces this. |
| Quote form / contact card permanently invisible (even after scroll) | `[data-reveal]` on `.contact-info-card` / `.contact-form-card` + missing/blocked `js/main.js` (CSP, 404 deploy, ad blocker) | Confirm the script loads over HTTP(S) with no console errors. Reduced-motion users still see content via CSS. To keep lead UI visible without JS, remove `data-reveal` from those cards **and** update `html-js-contract` / invariants — do not only tweak CSS opacity without changing both. |
| Quote form invisible until scroll (JS healthy) | Reveal observer threshold / rootMargin + off-screen start | Expected: scroll until the card intersects; or temporarily add `.is-visible` while debugging. |
| Revealed content still sits low / looks “stuck” mid-animation | `[data-reveal].is-visible` lost `transform: translateY(0)` (opacity-only restore) | Keep both `opacity: 1` and `translateY(0)` on `.is-visible`; reduced-motion should also clear `transform` / `transition`. |
| Mailto truncates after “Kitchen ” / service name | Unencoded `&` (or `?` `#` `=`) in subject/body | Keep `encodeURIComponent` on subject and body in `buildMailtoUrl`. |
| Netlify never treats bot-field as honeypot / field is missing | `netlify-honeypot` drifted from input `name`, or input became `type="hidden"` / `display:none` | Keep `netlify-honeypot="bot-field"` ↔ `name="bot-field"` `type="text"` inside `.visually-hidden`. |
| Submit button shrinks / no longer posts | Lost `type="submit"` or `btn btn-primary btn-block` | Restore those classes; `.btn-block` must stay `width: 100%`. |
| Keyboard users see no focus on form / buttons / nav | Form ring dropped after `outline:none`, or `.btn`/`button` outline stripped, or nav `:focus-visible` removed | Restore the compensatory form `box-shadow` ring; do not copy `outline:none` onto `.btn`; keep `.nav-links a:focus-visible` wood color. |
| Screen reader announces SVG path noise / loses brand name | Brand or nav-toggle SVG lost `aria-hidden="true"`, or brand `aria-label` dropped / no longer includes JSON-LD `name` | Restore `aria-hidden="true"` on those decorative SVGs; keep brand `aria-label` containing the business name (e.g. `[Business Name] — Home`). |
| Primary nav landmark name differs across pages | `aria-label="Primary"` edited on only one page | Keep `aria-label="Primary"` on both `.primary-nav` landmarks. |
| New-tab link can reach `window.opener` | Added `target="_blank"` without `rel` containing `noopener` | Always pair `target="_blank"` with `rel="noopener"` (or `noopener noreferrer`). |
| Rich results show wrong phone / business type | JSON-LD `@type`, `telephone`, or `PostalAddress` edited casually | Keep `GeneralContractor`, `+1-239-440-2416`, and FL/US `PostalAddress` fields. |
| Mobile menu stays open after Free Quote / phone tap | Close handler narrowed to `.nav-links a` | Keep `primaryNav.querySelectorAll("a")` so `.nav-cta` anchors close the overlay too. |
| Footer Explore links broken on contact (or active-nav dead on homepage) | Explore / primary-nav hash rules mixed across pages | Same rules as primary nav: bare `#…` on homepage, `index.html#…` on contact; Contact item stays `contact.html`. |
| Mailto body shows wrong service name after renaming a card | `<option value>` drifted from label (or Decks abbreviation lost) | Keep label = homepage `<h3>`; keep the locked value↔label pairs (Decks value is shorter than its label). |
| Inbox filters miss new inquiries | `buildMailtoUrl` subject/body prefixes reworded | Keep `New project inquiry from …` and the `Name:` / `Email:` / `Phone:` / `Service interested in:` body labels. |
| Form submits but status never appears | Missing `form-status` class on `[data-form-status]`, or status node outside the form | Keep `data-form-status` **inside** the form with class `form-status`; CSS only shows `.form-status.is-visible`. |
| Status text “looks fine” but contract tests fail | Replaced unicode `…` with `...` (or reworded the sentence) | Keep the exact locked copy: `Opening your email app to send this message…`. |
| `npm run test:e2e` hangs / exits before any spec | Port **4173** busy with a non-site server, or `webServer.timeout` (20s) too aggressive on a cold host | Free :4173 or raise timeout only if the python static server is genuinely slow to bind; CI must keep `reuseExistingServer: false`. |
| CI e2e count suddenly halves | One Playwright project removed / renamed away from Chromium + iPhone 13 | Keep both `chromium-desktop` and `mobile-safari` projects in `playwright.config.js`. |
| CI passes a focused one-spec suite | `test.only` left in a spec while `forbidOnly` was disabled | Keep `forbidOnly: !!process.env.CI` so leftover `.only` fails the Actions job. |
| Skip link does nothing / lands mid-header | Missing `id="main-content"` on `<main>`, skip `href` retargeted, link text shortened, or skip `z-index` ≤ header | Restore `.skip-link` → `#main-content` with text `Skip to main content`; keep `:focus` `top` on-screen and skip `z-index` above `.site-header`. |
| Browser autofill skips name/phone/email (or fills honeypot) | Missing autocomplete hints / honeypot autofillable | Keep `autocomplete="name|tel|email"` on lead fields; honeypot stays `autocomplete="off"` + `tabindex="-1"`. |
| Free Quote / Send Message invisible on light surfaces | `.btn-primary` lost accent fill or white text | Keep `background-color: var(--color-accent)` + `color: #fff` (hover `--color-accent-dark`). |
| Fonts fall back to Georgia/system after a “font tweak” | Google Fonts URL families drifted from `--font-heading` / `--font-body` (or the reverse) | Keep Fraunces + Inter in **both** the shared fonts URL and the CSS variables. |
| Tab title / meta snippet still says `[Business Name]` after launch rename | Contact `<title>` or a meta description missed the rename | Update JSON-LD `name`, both meta descriptions, contact `<title>`, brand chrome, and OG title together. |
| Hamburger toggles but AT/aria pairing is wrong | `aria-controls` drifted from `.primary-nav` `id` | Keep the attribute value equal to the nav `id` on both pages (not merely both equal to a wrong string). |
| Netlify ignores honeypot / form-name after markup move | Fields moved outside the `<form>` | Keep `form-name` and `bot-field` nested under `[data-contact-form]`. |
| Sitemap rejected by a crawler despite valid `<loc>` rows | `xmlns` dropped or swapped away from the `0.9` urlset schema | Restore `xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"`. |
| Dark CTA “Call” button invisible on homepage | Missing `btn-outline-light` on the dark `.cta-band` | Pair the tel CTA with `.btn-outline-light` (white text + light border); plain `.btn-outline` inherits ink and disappears. |
| Sticky header text unreadable over hero | Transparent / wrong `.site-header` background | Keep header background derived from `--color-bg` (semi-opaque RGB). Invariants lock this. |
| Mobile menu opens but is invisible / clipped under content | Header lost `position: sticky` / `top: 0` / `z-index`, or overlay left the `920px` absolute block | Restore sticky header stacking and the `max-width: 920px` `.primary-nav` absolute overlay (see contract above). |
| Mobile menu “works” in Jest but stays invisible (or always visible) in the browser | Closed `.primary-nav` lost `opacity: 0` / `visibility: hidden`, or `.is-open` lost the matching reveal | Keep both hide tokens on the closed rule and both show tokens on `.is-open` inside the `920px` block. |
| Desktop shows a hamburger / mobile has no toggle | `.nav-toggle` default `display: none` or mobile `inline-flex` rule drifted | Restore desktop hide + `920px` `display: inline-flex` (see contract above). |
| Share/SERP cards disagree with the about section / canonical | Founder renamed in only one surface, or `og:url` / JSON-LD `url` drifted from canonical | Keep founder in JSON-LD, `Meet {founder}`, both meta descriptions, and `og:description`; keep `og:url` === canonical === JSON-LD `url`. |
| Visible email text doesn’t match the mailto target | Pretty-printed link text drifted from `href="mailto:…"` | Keep visible text identical to the mailto address on every page. |
| Leads arrive with a blank “Service interested in” line | Blank / disabled first `<option>` added to the service select | First option must keep a real non-empty `value` (no placeholder blank). |
| Fonts slow / CORS-blocked after chrome edit | Missing `fonts.googleapis.com` preconnect or gstatic preconnect lost `crossorigin` | Restore both preconnects; gstatic must keep `crossorigin`. |
| Referrer meta disagrees with host header | HTML `<meta name="referrer">` edited independently of `_headers` / `vercel.json` | Keep `strict-origin-when-cross-origin` on both pages and both hosts. |
| CI audit fails after “helpful” lockfile rewrite | Used `npm audit fix --force` (breaking tooling majors) | Revert; apply only safe non-`--force` transitive bumps for high findings. |
| Service-area cities disagree across homepage / contact / rich results | Only one of JSON-LD `areaServed`, `.area-chip`s, or contact list was edited | Update all three to the same ordered list; invariants enforce parity. |
| Netlify dashboard shows an unexpected form name / misses posts | Form `name` drifted from hidden `form-name` value | Keep both exactly `contact` (or rename **both** together). |
| Text invisible for a beat on slow networks | Google Fonts URL lost `display=swap` | Keep `display=swap` on the shared fonts stylesheet query string. |
| In-page nav still animates under reduced motion | Smooth-scroll media query dropped | Keep `scroll-behavior: auto` inside `prefers-reduced-motion: reduce` alongside the reveal force-show rules. |
| Crawlers indexing staging/extra URLs | Extra `<loc>` rows or multiple `Sitemap:` lines | Keep discovery cardinality: two sitemap locs + one robots Sitemap directive (see contract above). |
| `npm run test:e2e` fails on browser download | Playwright browsers not installed | Run `npx playwright install` (CI uses `chromium` + `webkit` with OS deps). |
| axe color-contrast failures on reveals | Elements measured mid-fade (`opacity: 0`) | Accessibility e2e already emulates `prefers-reduced-motion: reduce`, which CSS uses to show `[data-reveal]` immediately — keep that pattern if you add more animated content. |
| Mobile menu never opens after markup edit | Missing `.nav-toggle` / `.primary-nav` / `id="primary-nav"` / `aria-controls` pairing | Restore the contract in the table above; covered by contract + integration + e2e tests. |
| Header/footer drift between pages | Intentional duplication (no templating) | Edit **both** `index.html` and `contact.html`; comments mark the shared blocks. Invariants fail if brand, phone, mailto, nav **labels**, footer Contact/`brand` blurb, or `.placeholder-tag` diverge. |
| Visible phone digits disagree with click-to-call | Reformatted display text without updating `tel:` (or vice versa) | Keep digits in sync (NB hyphens OK); visible digits may omit a leading `+1` that stays in the href. |
| Share-card title disagrees with the browser tab | `og:title` edited without the homepage `<title>` (or the reverse) | Keep `og:title` aligned with the homepage document title (entity-decode before comparing). |
| CI green locally but fails in GitHub Actions | Different Node / missing Playwright OS deps / audit | Match CI: Node 22, `npm ci`, `npx playwright install --with-deps chromium webkit`, and `npm audit --audit-level=high`. Download the `playwright-report` artifact from the failed run. |
