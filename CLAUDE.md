# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Personal website / portfolio for Matteo Tomasini (https://matteotomasini.com), built with **Hugo (extended)**. The theme is a Git submodule at `themes/mattetom` (a fork of portio-hugo). Content is mostly Italian, mixed with English.

## Commands

```bash
# Initial clone — required to fetch the theme submodule
git submodule update --init --recursive

# Local dev server with live reload (includes drafts)
hugo server -D

# Production build (CI uses --minify)
hugo --minify
```

There is no test suite, linter, or package.json — pure Hugo + SCSS + a small amount of vanilla JS in `assets/js/`.

## Deployment

Two deploy paths are wired up; both fire off `main`:

- **Netlify** (primary — serves matteotomasini.com; site name `matteotomasinicom`, repo linked via `netlify` CLI, `.netlify/` gitignored) — auto-builds on push. Forms use `useNetlifyForm = true` in `config.toml`. Netlify CMS lives at `/admin/` (`static/admin/config.yml`, git-gateway backend pointing to `main`). Serverless functions live in `netlify/functions/` (auto-detected, no `netlify.toml`); redirects in `static/_redirects`, response headers in `static/_headers`.
- **GitHub Pages** via `.github/workflows/gh-pages.yml` — builds with `hugo --minify` and pushes `./public` to the `gh-pages` branch. Secondary deploy: `_redirects` and functions don't work there, only on Netlify.

`/public/` and `/resources/_gen/` are gitignored — never commit build output. **`.DS_Store` is tracked in this repo** — when committing, stage specific files instead of `git add -A`/`.` to avoid pulling in macOS metadata.

**Future-dated posts are silently dropped from production.** Both deploy paths build without `--buildFuture`, so a `content/blog/` post whose `date` is later than the build moment (e.g. today at a time still in the future, in UTC) is skipped and never published — the build succeeds with no error. When adding a post, set `date` safely in the past. Symptom: `hugo` exit 0 but `public/blog/<slug>/` missing; confirm with `hugo --buildFuture` (page appears) vs plain `hugo` (page absent).

## Architecture

### Theme override pattern (important)
Hugo resolves files from the project root first, falling back to `themes/mattetom/`. Almost every layout in `layouts/` shadows a same-named file in the theme. **When changing a layout, edit the project copy in `layouts/`, not the theme submodule.** If a needed file only exists in the theme, copy it into `layouts/` before editing. The theme submodule should generally be left clean so it can be updated from upstream.

The same override applies to `assets/scss/` and `assets/js/` (project) shadowing `themes/mattetom/assets/`.

Icons use **Font Awesome 4** syntax (`<i class="fa fa-android"></i>`), not FA5/6 (`fa-solid`, `fab`).

### Content model
Section pages on the homepage are driven by **data files**, not Markdown:

- `data/*.yml` (e.g. `aboutSection.yml`, `portfolioSection.yml`, `serviceSection.yml`, `skillSection.yml`, `resumeSection.yml`, `blogSection.yml`, `testimonialSection.yml`, `hero.yml`) — each has an `enable` flag and content for the corresponding partial.
- `layouts/index.html` just composes partials (`hero.html`, `aboutSection.html`, …) which read from `.Site.Data.*`.

So to change copy on the landing page, edit YAML in `data/`, not HTML.

The Markdown content under `content/` populates these section types:

- `content/blog/` — articles (rendered via `layouts/blog/`).
- `content/portfolio/` — case studies; the homepage portfolio grid lists `Site.RegularPages` filtered by `Type "portfolio"` in reverse order. Each entry uses front matter fields `thumbnail`, `service`, `client`, `screenshots`, `shortDescription`, `challenge`, `solution`. Portfolio entries also support **`*URL` front-matter fields** (`projectURL`, `playStoreURL`, `appStoreURL`) which `layouts/portfolio/single.html` renders as buttons only when populated. To add a new external link type, follow the same `{{ with .Params.fooURL }}` pattern.
- `content/privacy/` — privacy policies for shipped apps (`layouts/privacy/single.html`).
- `content/ccard/` — account deletion / app support pages (`layouts/ccard/single.html`).
- `content/contact/`, `content/posts/` — minor.

### Multilingual (i18n)
The site is multilingual since 08/2026, but **deliberately only where a translation actually exists**. English is the default language and is **not** served from a subdirectory (`defaultContentLanguageInSubdir = false`), so every pre-existing URL is unchanged. Italian lives under `/it/`.

`[languages.it]` sets `disableKinds = ["home", "taxonomy", "term", "RSS", "section"]`. This is the load-bearing part: without it Hugo publishes an Italian homepage and Italian taxonomy pages that contain the untranslated English content, which is thin duplicate content. With it, `/it/` renders **only** pages that have a translation file.

**To translate a page**, add a sibling `<name>.it.md` next to `<name>.md` (e.g. `content/portfolio/ccard.md` + `content/portfolio/ccard.it.md`). Nothing else is required: hreflang, the language switcher, and the `/it/` sitemap follow automatically. Only `content/portfolio/ccard.*` is translated today.

**German (`/de/`, since 12/2026)** follows the same rules (`[languages.de]` with the same `disableKinds`, menu under `[[languages.de.menu.main]]`, strings in `i18n/de.toml`). It holds **German-only Blink articles for GeoCam** that have no English sibling: `content/blog/<german-slug>.de.md` is published only at `/de/blog/<german-slug>/`, with no hreflang (there is no translation). If a German page ever translates an English one, give it the English file name (`<name>.de.md`) so hreflang and the language links appear. German texts use "du", no em or en dashes, and never claim support for Blink devices GeoCam has not been tested with.

**Blog layout strings are i18n keys** (`allPosts`, `minsRead`, `dateFormat`, `cta*` for `partials/geocam-cta.html`): the English values must stay identical to the old hard-coded text, so English output does not change. Tags and categories are shown only when the page has terms with a page (`.GetTerms` is empty on `/it/` and `/de/`, where taxonomies are disabled). Check with Hugo 0.147.7 (`hugo -d <dir>` on `main` and on the branch, then `diff -rq` / `diff -wB`): unchanged English pages may differ only in whitespace.

Interface strings live in `i18n/en.toml` and `i18n/it.toml` and are read with `{{ i18n "key" }}`. **The English values must stay byte-identical to the text that was previously hardcoded in the layouts**, otherwise the English output changes.

Gotchas, both hit during the initial setup:

- **A kind disabled per language still reports `.IsTranslated`, but its `.Permalink` is empty.** The homepage was emitting `<link rel="alternate" hreflang="it" href="" />`. Any hreflang or language-switcher loop must filter on a non-empty `.Permalink` first (see `layouts/partials/head.html` and `layouts/portfolio/single.html`).
- **Hugo 0.104 does not localise month names**, so `.Format` with `"January 2, 2006"` prints English months on Italian pages. The Italian `dateFormat` in `i18n/it.toml` is numeric (`02/01/2006`) for this reason.
- Enabling `[languages]` turns `sitemap.xml` from a `urlset` into a **`sitemapindex`** pointing at `/en/sitemap.xml` and `/it/sitemap.xml`. That is valid and Google accepts it, but the sitemap is registered in Search Console, so expect the change to show up there.
- Menu labels come from `.Site.Menus.main`, which is per-language: Italian entries are defined under `[[languages.it.menu.main]]` in `config.toml`. `navbar.html` builds links from `.Site.BaseURL`, which resolves to the site root, so Italian nav links correctly point at the English homepage anchors (there is no Italian homepage).

**When changing a layout, verify the English output did not move**: build to a temp dir before and after and `diff -rq` the two. That check is what caught both gotchas above.

### Hugo version, taxonomies, sections and canonical
- **Netlify builds with Hugo `0.147.7`** (`HUGO_VERSION` env var on the Netlify site, build command `hugo`); the GitHub Pages workflow uses `latest`; a local Homebrew install may be much older (0.104 was). Template lookup changed in 0.146, so a local build can render pages that production silently drops. Before trusting a local build for anything URL-related, build with the production version (official release binary from github.com/gohugoio/hugo, kept outside the repo) and check that every `<loc>` in `en/sitemap.xml` and `it/sitemap.xml` has a file.
- **Term pages (`/tags/<x>/`, `/categories/<x>/`) use `layouts/<taxonomy>/term.html`.** They were `taxonomy.html`, which Hugo >= 0.146 no longer uses for term pages: from the Netlify upgrade until 11/2026 every tag page linked from the posts answered 404 while staying in the sitemap. The tag index (`/tags/`) uses `_default/terms.html`.
- **`_default/list.html` is empty on purpose**: sections without their own list layout (`privacy`, `portfolio`, `ccard`, `posts`) have no page. Their `_index.md` sets `build: render: never` (not `_build`: removed in recent Hugo, the GitHub Pages workflow builds with `latest`), so they are neither generated nor listed in the sitemap; the pages inside are published as usual. A new content section needs the same `_index.md` unless it gets a list layout.
- **Every HTML page needs a self-referencing `<link rel="canonical">`.** Pages rendered through `baseof.html` get it (and hreflang) from `layouts/partials/canonical.html`, included by `head.html`. `layouts/privacy/single.html` and `layouts/ccard/single.html` are standalone documents with a minimal `<head>` using the same partial (store-linked privacy URLs: keep the paths unchanged). Hand-written pages in `static/` carry the canonical in their own `<head>` (the `.html` URL, which Netlify serves with 200).

### Static assets and app landing pages
`static/` is copied verbatim. It contains both site assets (`images/`, `plugins/`) and **standalone app landing/support sites** served as subpaths (`regestio/`, `auto-meet-screen-share/`, `wheel_of_fortune/`, `teswe/`, `yaspaint/`). These are independent HTML/CSS bundles — not Hugo-rendered — so editing them does not require rebuilding layouts. `static/_headers` configures Netlify response headers (e.g. Tesla `.well-known` MIME type).

### Family practice pages (`/allenamento-tlyp0q/`)
`static/allenamento-tlyp0q/` holds exercises for the owner's daughter (iPad), **not linked anywhere** and `noindex` via `static/_headers`. Shared engine in `app.js`/`app.css`, one folder per exercise. Each finished exercise POSTs to `/api/allenamento` → `netlify/functions/allenamento.mjs`, which stores it in the **Netlify Blobs** store `allenamento` (`results/<day>/<exercise>-<id>.json`) and rejects requests without the `ALLENAMENTO_KEY` env var value (the key travels in the URL hash given to the iPad, never in the repo). `@netlify/blobs` is the only npm dependency (`package.json` exists only for the functions; Hugo does not use it). Listening audio is generated on macOS with `tools/allenamento/build_audio.py` from each exercise's `script.json`. The list page reads `catalog.json`; most pages (tests, games, review sheets, summaries) are **generated** from that private repo by its `strumenti/pubblica_allenamento.py` (source list `strumenti/allenamento.json`), which also strips the parent's answers page: edit them there and re-run the script, not here. Generated pages report results through `track.js`, which reads the classes their engines put on answers; pages written directly here (`cambridge-listening-1`, `inglese-to-be-have-got-2`) call `APP.send` themselves. Reading the results and the full guide live in the owner's private school-material repo (`info/esercizi-online.md` there; its path is in the site_analisys hub CLAUDE.md).

### Family advent calendar (`/avvento-6f6be7/`)
`static/avvento-6f6be7/index.html` is a self-contained page (no build step): a December 2026 advent calendar for the owner's daughter (iPad, Chrome). **Not linked anywhere**, `noindex` + `no-referrer` via `static/_headers`. The page is an empty shell: story, puzzles and hiding places are **not in this public repo**. They live in the Netlify Blobs store `avvento` (key `content.json`), uploaded from the owner's Mac by `pubblica.sh` in the advent folder of the private analytics hub (source `contenuto.json` next to it). `netlify/functions/avvento.mjs` serves `/api/avvento`: GET returns only the boxes already open in Europe/Rome time (1-24 December); POST records progress in `progress/<day>.json`. Two keys travel in the link hash (`#k=…`, kept in localStorage): `AVVENTO_KEY` (child) and `AVVENTO_PARENT_KEY` (parent, may preview any date with `?oggi=YYYY-MM-DD`, never recorded). Text is rendered with `textContent` only. Local storage: the child's progress in `avvento-stato`, the parent's previews in `avvento-stato-genitore` (never mixed); the key of a link is stored only after the server accepts it, and a parent link never replaces another key already stored on the device (Margherita's iPad keeps hers).

### Heater status page (`/caloriferi-5d18a8/`)
`static/caloriferi-5d18a8/index.html` is a single self-contained page (no build step) for the owner's Smart Life heaters: per-heater status, presets (named temperature sets with timed activation), temperature editing, switch on/off, an automatic/calendar switch per heater, charts and estimated consumption. **Not linked anywhere**, `noindex` + `no-referrer` via `static/_headers`. It calls `/api/caloriferi/*`, which `static/_redirects` proxies (200 rewrite) to the `heating-api` Cloud Run function on Google Cloud: the backend, its deploy and its data model live in the owner's local `~/Repos/tuya/heating-controller/` (README there), not in this repo. Every request needs the key carried in the link hash (`#k=…`, kept in localStorage, never in the repo). Keep the page free of anything that locates the house. Gotchas: an element with a `display` rule needs an explicit `[hidden] { display: none }`; never name a script variable `history` (it shadows `window.history`, which removes the key from the address bar).

### Daily offers digest (`/offerte-79e16d/`)
`static/offerte-79e16d/index.html` is a self-contained page (no build step) that shows the owner's daily digest of promotional emails. **Not linked anywhere**, `noindex` + `no-referrer` via `static/_headers`. The page is an empty shell: it GETs `/api/offerte` → `netlify/functions/offerte.mjs`, which answers only when the `x-offerte-key` header matches the `OFFERTE_KEY` env var (the key travels in the link hash `#k=…`, is kept in localStorage and removed from the address bar; never in the repo) and returns `status.json` plus the latest 7 `days/YYYY-MM-DD.json` from the Netlify Blobs store `offerte`. **There is no write endpoint**: the digests are built on the owner's Mac and written with `netlify blobs:set offerte …` (generator and its guide live in the owner's private analytics hub, `scripts/offerte/`). Email content is rendered with `textContent` only and links are accepted only if `https://`: keep it that way, the data comes from third-party emails. Changing `OFFERTE_KEY` needs a redeploy before the function sees it.

### Regestio landing + Stripe checkout
`static/regestio/` is the **Regestio** landing, served at **`/regestio/`** (the canonical URL — `static/_redirects` 301s the old `/gestionale-corsi-associazioni/*` path here). It's the Unitre gestionale productized; the related portfolio entries are `content/portfolio/regestio.md` (the product itself) and `content/portfolio/unitre-gestionale.md` (the original build). The pricing section (`#prezzi`) offers monthly subscription plans: Small 99€ (≤300 soci), Medium 299€ (≤1.000), Large 499€ (≤2.000), Ultra on request (mailto). FAQ and JSON-LD carry the same prices — keep all three in sync when changing them.

Checkout flow: the "Abbonati" buttons POST `{plan}` to `/api/checkout` → `netlify/functions/checkout.mjs` (zero npm deps, calls the Stripe REST API via `fetch`) creates a Checkout Session in `subscription` mode with **inline `price_data`** — prices are defined server-side in the function's `PLANS` map, deliberately no product catalog in Stripe (Stripe still auto-creates ad-hoc Product objects per session; that's expected). Return URLs land on the landing with `?checkout=success|cancel`, handled by a banner script in the page. Requires the **`STRIPE_SECRET_KEY`** env var on Netlify — **as of 2026-06-16 a live `sk_live_…` key: real charges are active** (never commit keys; the publishable key is unused — flow is server-side only). Changing the key = `netlify env:set STRIPE_SECRET_KEY … --context production` + redeploy (`netlify deploy --build --prod`). No webhooks/auto-provisioning: a paid subscription just notifies via Stripe email, instance setup is manual.

Site-wide Netlify forms gotcha: the AJAX submit handler `assets/js/form-handler.js` binds only to `#contact-form`. The main contact form (`layouts/contact/list.html`, Netlify variant) must therefore carry `id="contact-form"` AND an explicit `name="contact"` + hidden `<input name="form-name" value="contact">` + honeypot — otherwise the handler never attaches, there's no on-page confirmation, and submissions silently fail to register (this bit the contact form until 2026-06-16). Submissions email the owner via the site-wide `submission_created` hook.

Demo request form (`#contatti`): a **Netlify form** named `regestio-demo` (`data-netlify="true"`, honeypot `bot-field`), submitted via AJAX (`fetch` POST form-encoded to the page path) with a success/error banner; a mailto is kept as fallback. Submissions email the owner via a pre-existing **site-wide** Netlify notification (`submission_created` hook, `form_id: null` → covers every form) — do NOT add a per-form email hook (the API rejects it as a duplicate). The field literally named `name` becomes the dashboard submission title.

Links from the main site to `/regestio/`: (1) its own **portfolio entry** `content/portfolio/regestio.md` (shows as a card in the portfolio grid like the other projects, with a branded cover `images/portfolio/regestio-feature.png`; its `projectURL` points to the landing); (2) the **Unitre case study** `content/portfolio/unitre-gestionale.md` — front-matter `productURL: /regestio/` renders a primary "Discover Regestio" button in `layouts/portfolio/single.html` (the `projectURL` button is `btn-outline-primary`), plus an inline link in the body. (There was briefly a dedicated homepage card — `regestioSection` partial/data — but it was removed in favor of the portfolio entry.)

Brand assets: `static/regestio/brand/` — `icon.svg` + `icon-*.png` (R mark, green tile) and `logo[.svg|.png]` / `logo-white.*` (icon + "Regestio" wordmark, light/dark bg). SVG masters have glyphs converted to paths (DM Serif Display, font-independent). Brand color `#2e8b57`, accent `#0e1f16`. Used for the favicon/apple-touch-icon/og:image and for Stripe branding (icon = `icon-512.png`, logo = `logo.png`).

### Config touchpoints
`config.toml` holds site metadata, the homepage anchor menu, social links, Google Analytics ID, and Netlify form toggle. The `[params]` block is read throughout partials.
