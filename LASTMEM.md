# LASTMEM — Project Memory for AI Agents

> If you're an AI agent opening this repo cold, **read this file first.** It's the handoff doc Aditya leaves himself between sessions. Skim the top, then read sections that match the task.
>
> For the stable **rules and step-by-step playbooks** (how to add an article, edit the homepage, SEO/honesty checklists), see **`GUIDELINES.md`**. This file (LASTMEM) is current *state + history*; GUIDELINES is the *rulebook*.

Last updated: 2026-06-22 by Claude (session QF208). Built the paid course "The Operator Playbook" at `learn.adityabayu.com` (Xendit + Supabase, Edge Middleware + host-aware client routes, single Vercel project). Code deployed & verified at `abayuworks.vercel.app/learn/`. **#1 TODO: re-add `learn.adityabayu.com` to the `abayuworks` Vercel project (currently detached → 404), then wire Supabase + Xendit + env vars.** See session log + the course details below.

---

## ⚡ 60-second briefing

**Owner.** Aditya (Andrew) Indra Bayu. Venture Builder & Fractional CMO. South Tangerang, Indonesia. Public/site email: `hi@adityabayu.com` (custom domain — sends via Resend, receives via ImprovMX → `hi.andrewbayu@gmail.com`). Underlying inbox: `hi.andrewbayu@gmail.com`. Personal: `andrew.bayu23@gmail.com` (legacy, don't use on the site).

**What this is.** An operator portfolio. Homepage is `index.html` (single page). There is now also a **Writing/blog section** at `/blog/` (case studies). Static HTML, no build step. Goal: inbound for **operator-seat engagements** (Fractional CMO, co-build, agency work) from CEO/founder-level peers.

**Voice is now THIRD person.** "Aditya builds companies," not "I build companies." This reversed the original first-person rule (Aditya asked for it mid-session; the first-person voice read as cringe to him). Most of the homepage is converted; a few spots may remain (see pending).

**Live.** https://adityabayu.com
**Repo.** https://github.com/andrewbayu/abayuworks (public)
**Host = Vercel** (migrated from Netlify, session GJ899). Manage at https://vercel.com/dashboard. Set `VITE_WEB3FORMS_KEY` in Project → Settings → Environment Variables.
**Local path.** `C:\Users\andre\Website-1`

**Deploy = push to `main`.** Pushing to `main` auto-deploys to **Vercel** (`npm run build` → `dist/`, config in `vercel.json`). Migrated off Netlify in session GJ899. **Contact form + /links lead-magnet now run on a same-origin serverless function** `api/contact.js` (Node runtime, nodemailer over Gmail SMTP) — moved off Web3Forms in QF207 because Web3Forms' Cloudflare bot-protection 403'd browser submissions. Env vars in Vercel: `SMTP_HOST` (smtp.gmail.com), `SMTP_PORT` (465), `SMTP_USER`, `SMTP_PASS` (Gmail **App Password**, requires 2FA), `CONTACT_TO`. `VITE_WEB3FORMS_KEY` is now unused. See `.env.example`.

**The single source of truth for design decisions is `DESIGN.md` and `PRODUCT.md`** (local-only, in `.gitignore`, NOT in the repo). If you don't have them, infer from the existing CSS, but ask before guessing about voice or anti-references. NOTE: those files predate this session, so they still describe the *old* first-person + restrained direction. Where they conflict with this doc, this doc is newer.

---

## 🏗 Files and what they do

In the repo (public, deployed):

| File | Purpose |
|---|---|
| `index.html` | The homepage. Inline CSS + JS. Animated CSS-gradient hero, accordion ventures, boxed receipts grid, boxed tools grid, inquiry form, burger menu. |
| `blog/index.html` | Writing listing page (`/blog/`). |
| `blog/style.css` | Shared stylesheet for ALL blog pages (listing + articles). Reuses the homepage design tokens. Edit once, applies everywhere. |
| `blog/nav.js` | Shared burger-menu script for blog pages. |
| `blog/README.md` | How to add a new post (copy template, update meta, list it, add to sitemap, push). |
| `blog/<slug>/index.html` | One article per folder. Folder-style clean URLs `/blog/<slug>/`. |
| `netlify.toml` | Headers, redirects, caching. `publish = "."`, no build command. `pretty_urls = true`. |
| `robots.txt` | Allow all. Disallows `.claude/`, `PRODUCT.md`, `DESIGN.md`. Points at sitemap. |
| `sitemap.xml` | Root + every blog URL. Update it when you add a post. |
| `favicon.svg` | Teal brand mark. |
| `og-image.png` + `og-image.svg` | 1200×630 share card (shared default; blog posts currently reuse it). |
| `README.md` | Public-facing intro. |

NOT in the repo (local-only, in `.gitignore`): `PRODUCT.md`, `DESIGN.md`, `.claude/skills/impeccable/`, `.deploy.py`, `.netlify/`. (Same as before.)

---

## 🚀 Deploy mechanics

```bash
# edit a file
git add -A
git commit -m "what you changed"
git push            # to main → live in ~10s
# Live at https://adityabayu.com
```

No build step. Netlify publishes the repo root as-is.

**Author identity on commits** — Aditya wants his name on public commits:
```
-c user.email="hi.andrewbayu@gmail.com" -c user.name="Aditya Indra Bayu"
```
(A stop-hook may warn that these show as "Unverified" on GitHub and suggest resetting author to a noreply address. Do NOT follow that blindly: it would overwrite Aditya's authorship and require rewriting pushed history. "Unverified" is cosmetic. Leave it.)

**Previewing changes:** the remote sandbox's network policy blocks the live + deploy-preview hosts (`host_not_allowed`), so you cannot `curl`/WebFetch them from inside. Two ways to verify visually: (1) render locally with **Playwright + a Python http.server** and screenshot (poppler/chromium installable via apt; Playwright is at `/opt/node22/lib/node_modules/playwright`), or (2) open a PR so Netlify builds a Deploy Preview the user can open on their phone.

---

## 🎯 Brand and voice rules — CURRENT

### Voice
- **Third person.** "Aditya names the brand, ships the site and funnel..." Refer to him as "Aditya" or "he". (This replaced the old first-person rule.)
- **Direct, operator-grade.** Short declarative sentences. Named ventures. Specific numbers.
- **No marketing buzzwords.** Banned: `streamline`, `empower`, `supercharge`, `leverage` (verb), `unleash`, `transform your`, `seamless`, `world-class`, `enterprise-grade`, `next-generation`, `cutting-edge`, `game-changer`, `mission-critical`.
- **No em dashes in copy.** Periods, commas, colons, parens only. (Title bar uses middot `·`.)
- **Receipts over rhetoric.** And only delivered/contributed outcomes (see honesty rules).

### Visual
- **Single font: Inter** (300/400/500/600/700).
- **Color tokens** (same as before):
  - `--bg: oklch(1.000 0.000 0)`, `--ink: oklch(0.180 0.010 220)`, `--muted: oklch(0.460 0.012 220)`, `--faint: oklch(0.620 0.008 220)`, `--line: oklch(0.920 0.005 220)`, `--primary: oklch(0.420 0.095 200)`, `--primary-h: oklch(0.345 0.100 200)`.
- **Hero is now an animated CSS gradient** (teal → blue → indigo/violet, drifting via `background-position`) with a **cursor-following spotlight** (`header.hero::after`, position set from `--mx/--my` updated by a small pointermove script; opacity rises on hover via `--hover`). Reduced-motion pauses the drift. The old WebGL canvas/shader was fully removed.

### Direction note (Aditya is steering toward more "designed", less austere)
This session Aditya repeatedly chose flashier/more-structured over the original ultra-restrained Naval/PG aesthetic. Boxed card grids and a colored animated hero are now wanted. Don't reflexively re-impose the old minimalism. When in doubt, build it, screenshot it, let him react.

### Patterns that are now OK (previously banned — reversed this session)
- **Boxed metric grids ARE used now.** Receipts and Tools are both **2-column boxed card grids** with `border-radius: 5px`, hairline borders, hover border-darken. The old "no metric-tile receipts grid" / "no identical card grids" bans are lifted for these deliberate uses.

### Still avoid
- No SaaS-cream tiny uppercase eyebrows on every section (sections are h2 + hairline).
- No `01 / 02 / 03` numbered scaffolding without a real sequence.
- No glass, gradient text, side-stripe borders, decorative drop caps.
- No agency-template energy (carousels, stock teamwork photos, "#1 agency").

---

## 📋 Current site state (as of last push)

### Homepage sections (in order)
1. **Hero.** Looping cinematic video backdrop (`public/hero.mp4`, ~1.08MB, cityscape; Gemini watermark cropped out via ffmpeg). Scroll parallax + mouse parallax + navy legibility scrim + film grain. Video loads on desktop + motion-allowed only; gradient mesh is the mobile/reduced-motion/JS-off fallback. Cursor spotlight kept. White text, third-person lede. Headline stat + profile badge show **$12M** ("Accumulated revenue across all clients handled"). Built in `src/sections/Hero.jsx`.
2. **Now status board.** 4 cards (Gentem, IMI, Calibreworks+WAI, Available · Fractional CMO).
3. **How I work.** Two paragraphs. *(May still contain first-person — check when sweeping.)*
4. **The venture portfolio.** `<details>` accordion, 9 rows / 10 ventures. Expand/collapse all.
5. **Receipts.** Now an **8-card boxed 2-column grid** (metric + context per card), written neutrally. Footnoted to the disclaimer.
6. **Tools and frameworks.** Heading is "Tools and frameworks." (dropped "I built"). Now a **12-card boxed 2-column grid** with teal SVG icons + kind label + name + note. First-person copy neutralized.
7. **Brands in the lab.** Inline prose.
8. **Contact.** Email CTA + 3 socials, then an inquiry form posting to the same-origin `/api/contact/` SMTP function (crypto ref ID per submission, e.g. `AB123`). Shared helper `submitContact` in `src/lib/forms.js`.
9. **Footnotes** (case-claim disclaimer).
10. **Footer.**

**Nav** (all pages, consistent): Ventures · Receipts · Built · **Writing** · Contact. Mobile = burger menu (`#nav-toggle` → `nav.top.menu-open`, animates to X, closes on link/Escape). Homepage nav also color-flips white over the hero.

### Writing / blog
- `/blog/` listing + articles at `/blog/<slug>/`. Hand-authored, no build step, shared `blog/style.css` + `blog/nav.js`.
- Articles live so far (8, drafts unless noted otherwise — **facts need Aditya's review**):
  - `xniper-hybrid-behavioral-synthetic-modeling` — public-safe paper-style adaptation of the Xniper Product Whitepaper v1.0 (May 2026): HBSM formula, XRE context layer, 100 digital humans, 200 Monte Carlo trials each, 20,000 data points, 9 calibrated tools, Xniper Boost, and roadmap. Sensitive implementation details omitted.
  - `growth-curve-method-2026` — public 2026 adaptation of Aditya's original Growthlab Growth Curve Method: Content Pillar, Supporting Content, Content Route/Guideways, cadence, analytics and optimization, with source-result framing (3X traffic, 5-7X touchpoints, CPC down 60-80%, CPL down 28%).
  - `dental-clinic-multi-branch-growth` — Jakarta dental clinic 6→10 branches via Meta+Google ads, website funnel, Cekat.ai CS, Calibreworks CRM. 120→421 leads/month, Rp300M/month, 6-7x ROAS. **NDA: keep the clinic name generic.** Period: November 2025.
  - `hypebuzz-brand-from-zero` — HypeBuzz trend-media brand built from zero (3.1M views, 5.2M reach, 670K engagement).
  - `hacktiv8-scholarship-pr-campaign` — Hacktiv8 data-science scholarship, PR + performance, 8X ROAS.
  - `bpr-triastra-rebrand` — BPR Hisobhan → BPR Triastra rebrand, #BeraniBerubah.
  - `aboitiz-gold-coin-kicaufest` — Gold Coin / KicauFest community case study.
  - `wall-street-english-turnaround` — WSE strategy/metrics rebuild.
- Each post has: unique title/description, canonical, OG + Twitter, **BlogPosting JSON-LD**, disclaimer line. Listing has CollectionPage JSON-LD.
- To add a post: see `blog/README.md`.

### Ventures (10) — unchanged
Calibreworks (CEO), We Are Infiniti (Founder), Growthlab Academy (Founder), PT Inovasi Maritim (CMO), Gentem Lifelong Learning (Acting Head of DM), Genstarkids (Founder), Kinema (Founder), Vantara Boat (Founder), Street Talk · UrbanLuxe Atelier · Skelup (incubating, bundled).

### Tools & Frameworks (12) — unchanged set
William 3.0 · Andrew Bayu Agent System v1 · Level Ads Framework · Ad-in-a-Box Kit · ContentStrategist Toolkit · Growth Curve Method · AEO / AIO Strategy · Revenue Engine Model · PeakMind · CharaGen2 · Xniper · Arxea · Skelup.

### Receipts figures on the page
WSE Rp156B / Hacktiv8 +200% / Aboitiz·KicauFest 10M+ reach + 30K+ community / HypeBuzz 3.1M views + 670K engagement / Calibreworks Clutch Top 100 / We Are Infiniti 300+ / Growthlab 50+. **Disclaimer applies to all; don't remove it.**

### Things explicitly removed (don't re-add)
- Kata.ai growth proposal (never executed).
- Engineer/Singapore/Enderworks backstory paragraph.
- "Andromeda Ads Engine" (renamed to Level Ads Framework).
- The entire **WebGL fluid hero shader + `<canvas id="hero-canvas">`** (replaced by the CSS gradient this session).

---

## 📌 Pending / open items

- **Finish the third-person sweep.** Still likely first-person: the hero **h1** ("I start, operate, and scale ventures…"), the **How I work** section, and **Contact** copy. The receipts + tools grids are already neutralized.
- **More case studies from the deck.** Source: `Aditya Indra Bayu - Projects & Campaign.pdf` (21-page deck Aditya uploaded). Still to write: **We Are Infiniti** (the agency itself — use the "brand/agency from zero, 300+ business owners" angle, NOT the HypeBuzz numbers, see resolved conflict below). A "Selected work" roundup could cover Bank Jateng, GermKiller, SilkyGirl (Genmatte launch), CIMB Niaga. (Done already: HypeBuzz, Hacktiv8, BPR Triastra, Aboitiz/KicauFest, WSE.)
- **RESOLVED — 3.1M views / 670K engagement = HypeBuzz.** Aditya confirmed these are HypeBuzz's, not We Are Infiniti's. The deck's "We Are Infiniti" stat pages are actually HypeBuzz's brand metrics (HypeBuzz = the "brand built from zero"; We Are Infiniti is the agency watermark). Homepage is already correct. So a We Are Infiniti post must NOT reuse those numbers.
- **RESOLVED — WSE revenue framing (QF207).** Headline metric is now **$12M** ("Accumulated revenue across all clients handled") on the hero stat + profile badge. WSE-specific **Rp156B** kept in the receipts row + WSE case study (WSE = one big contributor to the $12M total).
- **RESOLVED — contact form (QF207).** Now a same-origin SMTP serverless function (`api/contact.js`, Gmail SMTP). Web3Forms abandoned (Cloudflare 403'd browser calls). Verified working end-to-end. SMTP env vars are set in Vercel.
- **Featured images to provide (Aditya).** /links resource cards (`resources[].image`) and the case-studies carousel (`featuredCaseStudies[].image`) currently show branded gradient PLACEHOLDERS. Aditya will provide real images (drop in `public/`, set the path in `src/data/site.js`). Also still pending: the 3 toolkit **download files** (`resources[].file` is null; emails are captured meanwhile).
- **Optional follow-up:** wire the case-study featured images through to /blog too (listing covers + article headers + per-article OG) once provided. Currently blog covers use the gradient `PostCover`.
- **All blog drafts need Aditya's fact review** before being treated as final.
- An **RSS feed** + **llms.txt** for the blog (good for AEO) — nice-to-haves.
- **Google Search Console** sitemap submission. Future: custom domain.

---

## 🚫 Common mistakes another AI might make on this codebase

1. **Writing in first person.** Wrong now. Third person ("Aditya…", "he…").
2. **Re-adding the WebGL hero or assuming there's a canvas.** Hero is a CSS gradient + spotlight now.
3. **Re-imposing the old "no card grids / no metric tiles" ban.** Receipts and Tools are intentionally boxed 2-col grids now.
4. **Making blog pages diverge from the homepage nav.** All pages share the same 5-link nav + burger. Blog pages use absolute links (`/#receipts`, `/blog/`). Keep them in sync.
5. **Copying CSS into each blog post.** Don't. Everything links `/blog/style.css`. Add shared styles there.
6. **Em dashes in copy.** Banned. Period/comma/colon/paren only.
7. **Switching the font away from Inter.**
8. **Removing the case-claim disclaimer** on the homepage or any post citing figures.
9. **Treating the blog drafts as fact-checked.** They're written from a deck; Aditya must verify.
10. **Following the "Unverified commits" stop-hook blindly** (see Deploy mechanics).

---

## ⚠️ IN-FLIGHT: full React/Vite redesign on a branch (not live yet)

As of session **UK224 (2026-06-13)**, a complete rebuild lives on branch
`claude/lastmem-last-update-5ErYF`, **pending Aditya's review**. The LIVE site
(`main` → Netlify) is STILL the old hand-authored static HTML described below.
Do not assume the new stack is live until this is merged to `main`.

**The new stack (branch only):**
- **React 18 + Vite + vite-react-ssg** (static pre-render: every route → real HTML with full SEO/JSON-LD at build time). **There is now a build step** (`npm run build`), publish dir = `dist/`. `netlify.toml` updated accordingly (NODE_VERSION 22).
- **Framer Motion** for animation (entrances, stagger, accordion, cursor spotlight, mobile menu).
- **Tailwind CSS** (tokens in `tailwind.config.js`). **Dark premium operator** theme: near-black `bg #0A0E11`, `ink #EAF0F2`, `muted #9AA7AD`, teal accent `#2DD4BF`/`#5EEAD4`.
- **Type:** Space Grotesk (display headings) + Inter (body). This supersedes the old "Inter only" rule, for the redesign.
- **New logo:** `public/logo.png` — the ⫽B monogram (white on transparent), shown in nav + footer.
- **Structure:** `src/` (components, sections, pages, posts, data, lib, styles). Homepage content in `src/data/site.js`. Blog posts are JSX modules in `src/posts/<slug>.jsx` (meta + Body), aggregated by `src/posts/index.js`. Sitemap auto-generated by `scripts/postbuild.mjs`, which also folders blog output to `/blog/<slug>/index.html`.
- Old static site preserved in `legacy/` (gitignored, local-only) and in git history on `main`.
- All content (10 ventures, receipts, 13 tools, 6 blog posts incl. dental NDA case) ported faithfully. Third-person voice kept. Inquiry ref-ID (`AB123`) kept.

**To review:** `npm install && npm run build`, serve `dist/` (e.g. `cd dist && python3 -m http.server`). Or open a Netlify Deploy Preview from a PR. **Do NOT merge to `main` until Aditya approves the direction.**

---

## 🔖 Session log
| XG622 | 2026-09-12 | Codex | Added an isolated `/cmo-test` editorial assessment landing page, generated `public/images/cmo-test/assessment-flow-doodle.png`, and wired `cmotest.adityabayu.com` host routing without changing the apex homepage. Verified desktop/mobile render, track selection interaction, and production build. |
| AB303 | 2026-09-26 | Codex | Redesigned `/links` in Indonesian with an atmospheric profile hero, three verified homepage metrics, four linked product cards, and the three articles currently featured on the homepage. Added the Digital Advantage Lab CTA and kept the contact/social links. Production build passed. |
| QE149 | 2026-09-03 | Codex | **Lead-magnet email automation setup.** Opt-in forms now require consent, submit to `/api/contact/`, redirect to existing thank-you pages, and trigger the `lead_magnet.subscribed` Resend Automation event. Fixed the undefined `from_name` path in the mail handler, documented the four-email sequence in `docs/resend-lead-magnet-sequence.md`, and verified the build. Commit `0ab67f8` pushed to `main`. |
| EC186 | 2026-09-03 | Codex | **New blog post: "What really matters in the era of the Andromeda Ads Engine"**. Researched Meta's Andromeda retrieval system, sequence learning, creative diversification, and current ads updates. Added a comprehensive operator guide with four generated 4:3 editorial diagrams under `public/images/blog/andromeda/`, registered `src/posts/andromeda-ads-engine-what-matters.jsx`, and verified the production build. |
| JL023 | 2026-08-31 | Hermes | **New blog post: "How Southeast Asia actually buys in 2026"** (research paper, SEA social behaviour). Added `src/posts/sea-social-behaviour-2026.jsx`, registered in `src/posts/index.js` (newest first). Covers trust hierarchy, micro vs mega creators, converting formats, creator-led storytelling, closed-loop social commerce, Indonesia deep-dive. Grounded in 2026 sources. Build verified, auto-listed on /blog/ + sitemap (postbuild auto-generates).
| ID    | Date       | Agent  | Summary |
|-------|------------|--------|---------|
| QF208 | 2026-06-22 | Claude | **Paid course at `learn.adityabayu.com` — "The Operator Playbook"** (one-time/lifetime). Stack adds: **Xendit** Invoice API (`api/checkout.js` → creates invoice + `pending` enrollment; `api/xendit-webhook.js` → verifies `x-callback-token`, flips to `paid` via Supabase service-role) + **Supabase** (Auth magic-link/OTP + Postgres + RLS) for entitlements & paid lesson content. **Repo is PUBLIC → paid lesson bodies live ONLY in Supabase** (`lessons.body_md`, RLS); repo carries public-safe `src/course/curriculum.js`, free preview `operators-first-30-days`, landing. New UI: `src/pages/{LearnHome,Lesson}.jsx`, `src/components/{Paywall,LearnAuth,LearnNav}.jsx`, `src/lib/{supabase,course-access}.js`; lessons via `react-markdown`+`remark-gfm` in `<Prose>`. **Subdomain served by Edge Middleware** (`middleware.js`, `@vercel/edge`) rewriting `learn.*` `/`→`/learn/`, **PLUS host-aware client routes** in `src/routes.jsx` (`window.location.host` `learn.` → `/`→LearnHome) — without the client piece React repainted the homepage over the course (curl=course, browser=homepage; the session's main rabbit hole). Single Vercel project (NOT two; a `VITE_COURSE_BUILD` two-project attempt was reverted). **Gotcha burned 2 deploys: `vercel.json` must have NO `comment`/non-schema keys or the build ERRORs.** SQL: `supabase/schema.sql`; gitignored draft bodies `course-content/seed.sql` (need Aditya fact-review). Env (Vercel): `XENDIT_SECRET_KEY`, `XENDIT_CALLBACK_TOKEN`, `COURSE_PRICE_IDR`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `VITE_SUPABASE_*`, `VITE_COURSE_PRICE_LABEL` (`.env.example`). Build `789c5af` READY; verified course live at `abayuworks.vercel.app/learn/` + `www.adityabayu.com/learn/`. **#1 TODO: user must RE-ADD `learn.adityabayu.com` to the `abayuworks` Vercel project** (was detached during the abandoned two-project plan → currently 404s; DNS still points). Then create Supabase project + run schema/seed, set Xendit + env vars, confirm IDR price. Plan: `~/.claude/plans/zazzy-hatching-axolotl.md`. |
| QF207 | 2026-06-20 | Claude | (1) **Contact form migrated off Web3Forms.** Web3Forms' browser API was blocked by its Cloudflare bot-protection (CORS preflight + 403 from ID IPs, reproduced in incognito). Built same-origin `api/contact.js` (Vercel Node fn, nodemailer over Gmail SMTP). Helper renamed `submitWeb3Forms`→`submitContact` (`src/lib/forms.js`), posts to `/api/contact/`. SMTP_* env vars set in Vercel (SMTP_PASS = Gmail App Password, needs 2FA; App Passwords are hidden — get at myaccount.google.com/apppasswords). Verified email delivered. (2) **Hero video backdrop.** Looping cityscape clip → `public/hero.mp4` (1.08MB; Gemini watermark cropped via `ffmpeg crop=1080:720:0:0`) + `public/hero-poster.jpg`. Scroll + mouse parallax, navy scrim, grain, desktop+motion-only with gradient fallback (`src/sections/Hero.jsx`). ffmpeg installed via winget (Gyan.FFmpeg). (3) **/links overhaul.** Same video backdrop via new `VideoBg.jsx` (desktop ≥1024 only; mobile/tablet get gradient). Equal-height resource cards (removed `h-full`, rely on `align-items:stretch`; new `CardImage.jsx`). Featured-image placeholders on resource cards (`resources[].image`). New `CaseStudyCarousel.jsx` (top 3: WSE, dental clinic, HypeBuzz; data in `featuredCaseStudies`, site.js). Removed the old "Case studies" link button. (4) **Revenue metric** Rp156B → **$12M** "Accumulated revenue across all clients handled" (hero stat + profile badge); WSE Rp156B kept in receipts + WSE case study. |
| GJ899 | 2026-06-16 | Claude | (1) Visual pass: gradient PostCover for blog cards/headers; hero split layout with desktop profile card (now uses real photo `public/aditya-bayu.webp`) + floating stat badges; BlogIndex → 2-col grid. (2) MIGRATED Netlify → **Vercel**: `vercel.json` (clean URLs, trailing slash, headers), removed `netlify.toml`. Contact form → **Web3Forms** (key in `VITE_WEB3FORMS_KEY`, see `.env.example`). (3) Favicon → //B brand mark (favicon.png/ico + apple-touch-icon). (4) Link-in-bio page at **/links** (standalone, no nav/footer) for social bios: photo, intro, contact CTA, social row. (5) Lead-magnet **funnel** on /links: `ResourceCarousel` swipe cards (intent-segmented), `type: download` = email-gated via Web3Forms (instant on-page delivery once `file` set; until then email captured + Aditya delivers manually), `type: guide` = ungated blog links. Data in `resources` (site.js). Shared form helpers in `src/lib/forms.js`. NOTE: 3 toolkit download files still pending from Aditya (file: null). |
| MS500 | 2026-06-13 | Claude | Rebrand of the React site: fonts → General Sans (Fontshare), colors → Aditya's brand palette applied DARK. Tokens: bg #1A1B25, ink #FFFFFF, muted #B4AFA8, accent cream #FFE8D4 (text/highlights), brand blue #1C3D73 (CTA fills + hero gradient only; too dark for text on navy). All teal removed. Contrast verified (cream 14.5:1, muted 7.85:1, white-on-blue CTA 10.7:1). |
| UK224 | 2026-06-13 | Claude | LIVE: full redesign merged to main. React + Vite + Framer Motion + Tailwind + vite-react-ssg, dark premium theme, new ⫽B logo, Space Grotesk + Inter. Homepage + blog (8 posts, incl. ported Growth Curve 2026 + Xniper HBSM from SK690) rebuilt. Netlify now build-based (npm run build → dist). Old static site in git history; JW581/CT692 visual packs superseded by the rebuild. |
| SK690 | 2026-06-11 | Codex | Added 2 local blog drafts. Xniper source Google Doc access was opened and article was rewritten against Product Whitepaper v1.0 as public-safe HBSM/XRE article. Growth Curve source access was also opened and article was rewritten against the original Growthlab framework with 2026 digital marketing updates. |
| VE137 | 2026-06-10 | Antigravity | Ignore local-only skill directories in .gitignore, commit and push to main. |
| RK847 | 2026-06-10 | Claude | Context handoff close. No code changes. Last live commit: JW581 (hero+nav pack). |
| JW581 | 2026-06-09 | Claude | Hero + nav improvement pack (static site, superseded by UK224 rebuild). |
| CT692 | 2026-06-09 | Claude | Visual design + UX pack (static site, superseded by UK224 rebuild). |
| NH693 | 2026-06-09 | Claude | Installed ui-ux-pro-max skill (committed to repo). Ran its a11y audit. Fixes: skip-link now reveals on focus (homepage + all 7 blog pages, with `#main` targets); `--faint`-as-text (3.63:1, fails AA) swapped to `--muted` (7:1) everywhere it was used for labels/captions/footnotes/footer. Contrast rule added to GUIDELINES §1. |
| CF198 | 2026-06-09 | Claude | New blog post: Jakarta dental clinic 6→10 branches case study. Listed on /blog/, added to sitemap. Brand kept generic (source did not name the clinic). |
| AA018 | 2026-06-09 | Claude | Third-person sweep (h1, meta, "How he works", ventures, contact). Inquiry ref ID `AB123` on contact form. Session ID rule added to GUIDELINES §9. |

---

## 📜 Recent commits (most recent first)

```
83b3f00  Hero: headline revenue metric -> $12M accumulated (was Rp156B/WSE)
b6f972a  links: fix equal card heights; gate video backdrop to desktop only
669c4ff  links: video backdrop, featured-image resource cards, case-studies carousel
e1fefc6  Hero: swap to cinematic cityscape clip (Gemini watermark cropped), mp4-only
9d43f85  Hero: looping video backdrop with scroll + mouse parallax, scrim, grain
c49a7d3  Revert temporary SMTP error exposure in /api/contact
65af3ae  Contact form: replace Web3Forms with same-origin /api/contact SMTP fn
f24bf88  (earlier attempt) Web3Forms as FormData to dodge CORS preflight
```
Blog has 8 posts (incl. Growth Curve 2026 + Xniper HBSM). See `GUIDELINES.md`/`blog/README.md` for how to add more. Contact form is now SMTP via `api/contact.js` (not Web3Forms).

---

## 🔧 Useful commands

```bash
# Local preview (any static server)
python3 -m http.server 8099   # then http://localhost:8099
# or: npx http-server . -p 8088 -c-1

# Screenshot a page from the sandbox (since live/preview hosts are blocked here)
#   serve with python http.server, then drive Playwright (chromium) and .screenshot()

# Re-generate the OG image PNG from the SVG source
node -e "const sharp=require('sharp');const fs=require('fs');sharp(Buffer.from(fs.readFileSync('og-image.svg')),{density:200}).resize(1200,630).png({quality:95,compressionLevel:9}).toFile('og-image.png').then(()=>console.log('rebuilt'));"
```

---

## 🤝 Working with Aditya

- **Language.** Mixes Indonesian and English freely. Reply in English unless he writes a whole message in Indonesian (then reply Indonesian).
- **Decisive.** "No, forget it" = drop it. "Ganti aja" = just do the substitution.
- **Iteration style.** Small focused requests, fast ship. He reacts to *seeing* things — screenshot or deploy-preview after each change rather than describing. He overrode several brand rules this session by reacting to results.
- **Receipts honesty.** He will correct overclaims (Kata.ai removal, Andromeda rename came from him). Match that standard; that's why the two data conflicts above must be reconciled.
- **Deploy.** He's happy pushing to `main` for live changes (gave explicit go-ahead repeatedly this session). Still, default to a branch + ask before pushing to `main` unless he says go.

---

## Session DAL270 · 2026-09-03

- Added the shared-nav `/dal/` landing page for Digital Advantage Lab.
- Built the page around a diagnostic scorecard, discovery/system framing, four concrete deliverables, limited-capacity rationale, and two CTAs into `/#contact`.
- Added `digital-advantage-lab` to the contact engagement options so consultation leads can identify the offer.
- Verified `git diff --check` and `npm.cmd run build`; SSG rendered `dist/dal.html` successfully.

## Session DAL271 · 2026-09-03

- Reworked `/dal/` into a white direct-response landing page with a subtle grid.
- Rewrote the offer around a clear bottleneck diagnosis, 60-minute session, concrete outcomes, four deliverables, 90-day priority, and repeated application CTAs.
- Replaced the previous dark scorecard-first anatomy with a funnel sequence: problem, promise, mechanism, deliverables, outcome, application.
- Verified `git diff --check` and `npm.cmd run build`; SSG rendered `dist/dal.html` successfully.

## Session DAL272 · 2026-09-03

- Sharpened DAL hero and offer copy around the concrete deliverable: a 10-page audit and actionable growth report.
- Made the report contents explicit: Digital Advantage Scorecard, The Discovery Journey, The Acquisition Framework, and Your Priority Growth Move.
- Verified `git diff --check` and `npm.cmd run build`; SSG rendered `dist/dal.html` successfully.

## Session DAL273 · 2026-09-03

- Embedded the Digital Advantage Lab logo directly from the provided Google Cloud Storage URL above the hero headline.
- Did not download or add the image to the repository.

## Session DAL274 · 2026-09-03

- Increased the embedded DAL hero logo size and reduced the gap before the headline to improve composition and visual balance.

## Session DAL275 · 2026-09-03

- Scoped DAL typography so Libre Baskerville is used for subheadline and body content, while General Sans remains on headlines, eyebrows, utility labels, and CTAs.
- Verified `git diff --check` and `npm.cmd run build`; SSG rendered `dist/dal.html` successfully.

## Session DAL276 · 2026-09-03

- Replaced the generic hero subheadline with a single-minded proposition that defines DAL as a private 60-minute diagnostic producing a clear diagnosis, 10-page actionable report, and priority next move.

## Session DAL277 · 2026-09-03

- Removed the repeated “10-page diagnosis” line from the hero headline so the hook stays single-minded and the report detail remains in the offer section below.

## Session DAL278 · 2026-09-04

- Added the provided DAL sample PNGs to `public/images/dal/` and placed them in a report-preview section on `/dal/`.
- Used the laptop mockup as the lead visual and the six report pages as labeled, full-size-openable examples for findings, discovery journey, acquisition framework, channels, actionables, and sample findings.
- Verified `git diff --check` and `npm.cmd run build`; SSG rendered `dist/dal.html` successfully.

## Session DAL279 · 2026-09-04

- Made report preview images static: removed the new-tab click behavior and hover zoom effect.

## Session DAL280 · 2026-09-04

- Added a post-hero client strip with a seamless left-to-right running text marquee for the provided DAL client list.
- Added reduced-motion handling so the marquee stops when requested by the visitor’s device settings.

## Session DAL281 · 2026-09-04

- Restyled the client marquee as plain uppercase bold General Sans text in dark gray, with negative tracking and slash separators instead of pills and a colored background.

## Session DAL282 · 2026-09-04

- Increased the DAL client marquee font size by 50%, from `0.82rem` to `1.23rem`.

## Session DAL283 · 2026-09-04

- Proof-read the complete DAL funnel and tightened copy around the core offer, client proof, report preview, and actionable 90-day outcome.

## Session DAL284 · 2026-09-04

- Reframed the DAL funnel around the actual outcome: visitors learn their current level across five scorecard levels and receive actionable next steps.
- Added an explicit post-diagnosis service path to InfinitiLabs for building the system and Fractional CMO for operating it.
- Replaced the generic “Why this exists” copy with level-based diagnosis language and aligned the report/CTA copy to the new promise.

## Session DAL285 · 2026-09-04

- Removed the public InfinitiLabs/Fractional CMO service-path section from DAL.
- Kept the page focused on the diagnostic promise: current level, growth bottleneck, report, and actionable next move; service positioning remains an internal post-diagnosis presentation step.

## Session DAL286 · 2026-09-04

- Reframed DAL as a two-session product: up to 90-minute Discovery Call, five days of working time, and up to 90-minute Clarity Session presenting the report.
- Replaced the generic report structure with the requested PDF table of contents: Manifesto, Insight & Findings, The Core Strategy, Knowing Your Market, Digital Advantage Scorecard, The Discovery Journey, The Acquisition Framework, and 3 Key Actionables.
- Added the USD 499 promotional USD 199 and Indonesia Rp6jt promotional Rp3jt offer cards.
- Aligned the page promise around current scorecard level, bottleneck, three actionables, and the final PDF deliverable.

## Session DAL287 · 2026-09-04

- Added `/dal-apply/` as a three-stage application form with persistent answers across stages and a completion state.
- Connected DAL submissions to the existing SMTP contact endpoint with a dedicated resource, event payload, contact properties, and optional Resend segment.
- Updated DAL CTAs to route to the application form and added USD 499 crossed out → USD 199 pricing with 5 monthly places.
- Added `RESEND_DAL_SEGMENT_ID` and `RESEND_DAL_AUTOMATION_EVENT` configuration notes.

## Session DAL288 · 2026-09-04

- Updated the Resend custom-event endpoint to the current `/events/send` path so DAL Automation triggers are delivered using the documented API route.

---

End of LASTMEM. Update this file when you ship anything material. It's committed to the public repo by design, so no secrets.
## Session CMO289 · 2026-09-04
- Reworked the homepage contact section into a consent-based `The CMO Notes` newsletter signup. Consented lead magnets and DAL applications now also join the optional universal newsletter segment and trigger `newsletter.subscribed`, while their campaign-specific sequences remain separate.

## Session AB290 · 2026-09-06
- Added editorial article `Why the Funnel is More Linear Than Ever in the Era of the Messy Middle` (`/blog/google-messy-middle-funnel-checkpoints/`) written from Aditya's first-person operator perspective.
- Set featured cover image to `https://storage.googleapis.com/bluestark_explorer/infinitiworks/funnelgooglemessymiddle.png`.
- Deconstructed the common misunderstanding of Google's 2020 Messy Middle study (the competitor subsidy trap of relying solely on viral hooks).
- Clarified the distinction between consumer psychological wandering (non-linear loop) and commercial state machine physics (`ViewContent` -> `AddToCart` -> `Lead/Checkout` -> `Purchase`), AIDA as a copywriting framework vs Funnel as a telemetry architecture, and why clean sequential signals are required to sustainably feed modern AI ad engines (Meta Andromeda / Smart Bidding).
- Created and embedded 5 hand-drawn editorial doodle diagrams in `public/images/blog/google-messy-middle-funnel-checkpoints/` following `adityabayu-com-visual-editorial`:
  1. `funnel-telemetry-doodle.jpg` (Overview: consumer wandering loop vs linear telemetry state machine).
  2. `competitor-subsidy-trap-doodle.jpg` (The competitor subsidy trap).
  3. `aida-vs-funnel-doodle.jpg` (AIDA 45s message script vs Funnel operational state machine).
  4. `ai-telemetry-doodle.jpg` (AI advertising telemetry: shallow hook signals vs disciplined checkpoints).
  5. `four-gravity-checkpoints-doodle.jpg` (The 4 gravity checkpoints blueprint).
- Verified build and static site generation with 11 blog posts and updated sitemap.

## Session AB291 · 2026-09-06
- Implemented high-ticket consulting acquisition UX architecture across all blog posts:
  1. Created `src/components/OperatorBridge.jsx` containing Author Proof Card (headshot, verified receipts strip: Rp300M+/mo clinic, 8X ROAS Hacktiv8, Turnaround WSE) + Dual-Path Conversion Bridge (Tier 1: 90-Minute Constraint Audit / DAL apply vs Tier 2: Meta Ads Pre-Flight Checklist free field guide).
  2. Created modular `<ConstraintCallout />` in `src/components/Prose.jsx` for contextual in-prose anchors mid-article.
  3. Wired `<OperatorBridge />` into `src/pages/BlogPost.jsx` so every present and future article automatically converts readers into consulting clients.
  4. Inserted `<ConstraintCallout />` into `/blog/google-messy-middle-funnel-checkpoints/` after the Competitor Subsidy Trap section.
- Verified SSG prerender across all 11 articles. All pages built with zero errors.

## Session AB292 · 2026-09-06
- Added dual-visibility consulting acquisition UX:
  1. Created `DesktopStickyRail` in `src/components/BlogSidebar.jsx`: fixed sticky side-rail on desktop with author photo, Fractional CMO role, and offer cards.
  2. Created `MobileBookmarkDrawer` in `src/components/BlogSidebar.jsx`: an elegant floating bookmark ribbon button on mobile/tablet sticking to the right edge with a ribbon icon and vertical text ("GROWTH TOOLS"). Tapping opens a smooth, backdrop-blurred slide-up sheet/drawer with full offer cards.
  3. Integrated both into `src/pages/BlogPost.jsx` reading layout.
- Verified build and SSG prerender across all 11 blog articles. Zero errors.

## Session AB293 · 2026-09-06
- Refactored blog post layout to a true 70/30 two-column grid starting from the very top of the article in `src/pages/BlogPost.jsx`:
  1. Moved post cover image, article header metadata (tags, date, H1 title, standfirst), body prose, and `<OperatorBridge />` into the 70% left reading column (`lg:col-span-8`).
  2. Kept the 30% right column (`lg:col-span-4`) dedicated to `<DesktopStickyRail />` from the top, providing balanced hierarchy on desktop viewports.
  3. Updated `<Prose>` container in `src/components/Prose.jsx` to `w-full` so it fills the 70% column without redundant auto-margins.
- Reordered sticky sidebar & mobile drawer offers in `src/components/BlogSidebar.jsx`:
  1. Top offer: Free Field Guide (*Meta Ads Pre-Flight Checklist*) to capture top-of-funnel readers.
  2. Bottom offer: Direct Consultation (*The 90-Minute Constraint Audit*) for high-intent visitors.
- Fixed button text contrast across `.blog-light`:
  1. Added CSS rules in `src/styles/index.css` overriding `.blog-light a` blue styling for filled buttons (`.btn-blue`, `a[class*="bg-[#1C3D73]"]`, `button[class*="bg-[#1C3D73]"]`).
  2. Added inline `style={{ color: '#ffffff' }}` and `!text-white` to all CTA buttons in `BlogSidebar.jsx`, `OperatorBridge.jsx`, and `Prose.jsx` (`<ConstraintCallout>`).
- Verified static site generation with 31 HTML pages built successfully.

## Session AB294 · 2026-09-06
- Embedded the official product mockup image (`https://storage.googleapis.com/bluestark_explorer/infinitiworks/Preflight-checklist-mockup.png`) directly without downloading across all touchpoints.
- Verified build and SSG prerender across all 31 routes. Zero errors.

## Session AB295 · 2026-09-06
- Visual & Copywriting enhancements for Meta Ads Pre-Flight Checklist acquisition:
  1. Removed container background (`bg-white`) and border frames around the mockup image across `DesktopStickyRail`, `MobileBookmarkDrawer`, `OperatorBridge`, and `PreflightChecklist` landing page. Mockup now floats cleanly with drop-shadow.
  2. Changed ambiguous `FREE FIELD GUIDE` badge to high-clarity, high-urgency `FREE DOWNLOAD` badge with active pulse indicator (`bg-[#FFE8D4] text-[#1C3D73] animate-pulse`).
  3. Replaced generic copy with high-urgency hook: *"Stop Bleeding Ad Spend on Broken Signals. Meta's AI decides who sees your ads. Don't let it guess with your budget. Grab the battle-tested 5-point gate to catch costly tracking leaks and offer flaws before you spend another rupiah."*
## Session AB296 · 2026-09-06
- Revamped Meta Ads Pre-Flight Checklist from free lead magnet to paid product offer:
  1. Set pricing to Rp49.000 (discounted 62% from Rp129.000 normal price).
  2. Directed all purchase CTAs directly to checkout endpoint: `https://lynk.id/growthlab/k3ryx868xg2r`.
  3. Removed all "free" indications ("FREE DOWNLOAD", "free field guide") across `BlogSidebar.jsx` (DesktopStickyRail & MobileBookmarkDrawer), `OperatorBridge.jsx`, `Home.jsx`, and `site.js`.
  4. Updated `BlogSidebar.jsx` and `OperatorBridge.jsx` cards with `FIELD GUIDE · EBOOK` badge, live pricing pills (`Rp49.000` with `Rp129.000` strike-through), and direct external link to Lynk.id with animated gradient glow buttons (`.btn-gradient-glow`).
  5. Updated `Home.jsx` resource band to showcase the special offer box linking directly to Lynk.id checkout.
  6. Updated `PreflightChecklist.jsx` with corrected `LYNK_CHECKOUT_URL` (`https://lynk.id/growthlab/k3ryx868xg2r`).
- Verified build and SSG prerender across all 31 routes. Zero errors.

## Session AB297 · 2026-09-06
- Removed the "EDITORIAL SKETCHNOTES / 4 Framework Visual Andal Siap Pakai" section from `PreflightChecklist.jsx` to prevent spoiling internal ebook material on the sales landing page.
- Cleaned up unused `visualFrameworks` data constant.
- Verified build and SSG prerender across all 31 routes. Zero errors.

## Session AB298 · 2026-09-06
- Implemented in-page bilingual (English & Indonesian) switcher ("Option A") for the 4 latest blog articles:
  1. Updated `src/pages/BlogPost.jsx`:
     - Added `lang` state (`'en'` | `'id'`) initialized from `localStorage('abayu_article_lang') || 'en'`.
     - Added an inline language switcher pill `[ 🇬🇧 EN | 🇮🇩 ID ]` in the top header next to `← Writing` (only rendered when `post.BodyId` exists).
     - Dynamically swaps article title (`currentTitle`), standfirst (`currentStandfirst`), and body component (`CurrentBody`) without reloading or changing URLs.
     - Persists user language preference to `localStorage`.
  2. Updated `src/posts/index.js`:
     - Exported `BodyId`, `titleId`, and `standfirstId` from post modules to the aggregated `posts` registry.
  3. Added comprehensive, idiomatic Indonesian translations (`titleId`, `standfirstId`, and full `BodyId`) for the 4 targeted articles:
     - `/blog/google-messy-middle-funnel-checkpoints/` ("4 Checkpoint Funnel Penentu di 'Messy Middle' Google").
     - `/blog/andromeda-ads-engine-what-matters/` ("Bedah Algoritma Andromeda Ads Engine: Metrik & Sinyal yang Benar-Benar Berdampak").
     - `/blog/sea-social-behaviour-2026/` ("Dinamika Perilaku Media Sosial Asia Tenggara 2026: Algoritma, Kurasi AI, & Komunitas").
     - `/blog/dental-clinic-multi-branch-growth/` ("Studi Kasus Pertumbuhan Multi-Cabang Klinik Gigi: 6 Menjadi 10 Cabang Tanpa Mengorbankan Margin").
- Verified `npm run build` with all 31 SSG prerendered pages passing cleanly.

## Session AB299 · 2026-09-06
- Tightened and trimmed article standfirsts (subheadline/intro paragraphs) by ~40% to eliminate bulky paragraph blocks:
  1. `/blog/google-messy-middle-funnel-checkpoints/`:
     - English: Trimmed from 74 words to 44 words (40.5% reduction) by removing conversational filler and highlighting the core deterministic state machine thesis.
     - Indonesian: Trimmed from 84 words to 44 words (47% reduction).
  2. `/blog/dental-clinic-multi-branch-growth/`:
     - Trimmed both English and Indonesian standfirsts by ~35% for consistent reading density.
- Verified build and SSG prerender across all 31 routes. Zero errors.

## Session AB300 · 2026-09-06
- Conducted full-spectrum linguistic and tonal polish across all Indonesian translations:
  1. Removed literal/machine-translation patterns ("translationese") in favor of natural, executive-level Indonesian operator voice.
  2. `/blog/andromeda-ads-engine-what-matters/`:
     - Updated `titleId` to "Membedah Meta Andromeda: Apa yang Benar-Benar Berdampak bagi Pengiklan".
     - Replaced stiff jargon ("ruang likuiditas", "bervariasi nyata") with fluent industry terminology. Fixed typos.
  3. `/blog/sea-social-behaviour-2026/`:
     - Condensed `standfirstId` to 39 punchy words.
     - Replaced literal phrases ("termampatkan" → "jauh lebih rapat", "tetap bersahaja di alur cerita" → "hadir natural tanpa mendominasi cerita").
  4. `/blog/dental-clinic-multi-branch-growth/`:
     - Replaced awkward phrases ("sistem digitalnya bocor" → "kehilangan banyak potensi di kanal digital").
     - Enforced third-person operator consistency (eliminated "kami", "saya").
  5. `/blog/google-messy-middle-funnel-checkpoints/`:
     - Replaced raw loanwords ("diconvert" → "dikonversi") and tightened operational voice.
- Verified build and SSG prerender across all 31 routes. Zero errors.

## Session AB301 · 2026-09-07
- Updated verified receipts strip in `src/components/OperatorBridge.jsx` (author credibility card at bottom of all blog article pages) to generalized high-impact metrics without naming specific clients:
  1. Stat 1: `$8.9M` — "Accumulated Revenue" (replaces Rp300M+/mo Healthcare Clinic Scale).
  2. Stat 2: `300K+` — "Leads via Proven Systems" (replaces 8X ROAS Hacktiv8 Data Science).
  3. Stat 3: `+230%` — "Productivity via AI Systems" (replaces Turnaround Wall Street English).
- Verified `npm run build` with all 31 SSG prerendered pages passing cleanly.

## Session AB302 · 2026-09-07
- Redesigned and fixed `DesktopStickyRail` for article pages (`/blog/:slug`):
  1. Kept rail on the **right** column (`lg:col-span-4`) with article reading content on the left (`lg:col-span-8`).
  2. Fixed sticky scroll behavior: Applied `sticky top-24 self-start` directly to `<aside>` within the `lg:grid lg:items-start` container, removing conflicting nested sticky wrappers so the sidebar sticks reliably while scrolling.
  3. Compacted dimensions across all 3 cards in `src/components/BlogSidebar.jsx` (`DesktopStickyRail`) so all cards fit cleanly within the viewport height on standard laptop screens without vertical cutoffs:
     - Avatar reduced from 44px to 36px (`h-9 w-9`), container padding reduced to `px-3.5 py-2.5`.
     - Ebook mockup reduced to `max-w-[130px]` (from 210px), tightened spacing and typography (`text-xs`, `text-[11px]`).
     - Consultation card compacted with tighter padding (`p-3`) and concise copy.
- Verified `npm run build` with all 31 SSG prerendered routes passing cleanly.

## Session PF414 · 2026-09-21
- Added Episode 1 of the Marketing Playbook Series: "The Healthcare & Aesthetic Clinic Growth Playbook: Scaling Multi-Branch Revenue Without Bleeding Ad Spend" (`/blog/healthcare-aesthetic-clinic-playbook/`).
- Created and registered `src/posts/healthcare-aesthetic-clinic-playbook.jsx` with full bilingual support (`Body` in English, `BodyId` in Indonesian, `titleId`, `standfirstId`).
- Strictly enforced all site guardrails: third-person operator voice ("Aditya", "he" / "ia"), zero em dashes, zero prohibited corporate buzzwords, and mandatory team outcome disclaimer.
- Generated two custom 4:3 editorial doodle diagrams adhering to `adityabayu-com-visual-editorial` (warm paper, charcoal ink, cobalt-blue and yellow accents, handwritten labels):
  1. `clinic-funnel-architecture-doodle.jpg`: 5-stage clinic patient acquisition pipeline (Decoupled Treatment Ads → Dedicated Funnel → WhatsApp AI Triage → In-Clinic Showup with Deposit → Patient Recall Loop).
  2. `clinic-triage-matrix-doodle.jpg`: 4-point clinic diagnostic triage (Traffic Leak vs Speed Leak vs No-Show Leak vs Value Leak).
- Saved image assets under `public/images/blog/healthcare-aesthetic-clinic-playbook/`.
- Verified production build and SSG pre-rendering (`dist/blog/healthcare-aesthetic-clinic-playbook/index.html` - 41.44 KiB, 32 routes rendered, sitemap updated).

## Session AB303 · 2026-10-01
- Built and integrated centralized executive CV & portfolio landing page at `/portfolio/` (`src/pages/Portfolio.jsx`):
  1. Matches `adityabayu.com`'s editorial light design system (`.home-light`, General Sans headings + Libre Baskerville body + `#1c3d73` royal blue accents + `#dfe4eb` hairline `.home-card` components).
  2. Features executive identity header with portrait (`/aditya-bayu.webp`), action bar with print-to-PDF export, and 6-metric bento high-water marks strip ($12M+ revenue, 300K+ leads, IDR 2B/mo peak budget, Clutch Top 100, 10 ventures, 30+ founders mentored).
  3. Interactive category filter tabs (All, The Receipts, Operating Seats, Ventures, AI Systems, Clients, Credentials) and real-time live search filter.
  4. Covers 10 quantified receipts, 4 operating leadership seats, 10-venture portfolio, 12 proprietary AI systems & frameworks, multi-sector client roster, and education/speaking credentials.
  5. Added print-to-PDF stylesheet (`@media print`) for clean A4 physical/PDF output.
  6. Registered route in `src/routes.jsx`, added to `site.nav` in `src/data/site.js`, updated `scripts/postbuild.mjs` for folder-style clean URL generation and sitemap inclusion.
- Verified production build (`npm run build`): SSG prerendered `dist/portfolio/index.html` (65.4 KiB) across 53 static routes with updated sitemap.

## Session WQ662 · 2026-10-24
- Added Episode 2 of the Marketing Playbook Series: "The Multi-Outlet Restaurant Growth Playbook: Escaping the Full Tables, Empty Bank Account Trap" (`/blog/fnb-restaurant-growth-playbook/`).
- Created and registered `src/posts/fnb-restaurant-growth-playbook.jsx` with full bilingual support (`Body` in English, `BodyId` in Indonesian, `titleId`, `standfirstId`).
- Enforced all site guardrails: third-person operator voice ("Aditya", "he" / "ia"), zero em dashes, zero prohibited corporate buzzwords, and mandatory team outcome disclaimer (Angke Restaurant 532K+ reach in 9 days, 145+ qualified WA orders; 30 nano-influencer unit economics).
- Generated custom 4:3 editorial doodle diagram adhering to `adityabayu-com-visual-editorial` (warm paper, charcoal ink, cobalt-blue and yellow accents, handwritten labels): `fnb-growth-flywheel-doodle.jpg` (5-stage restaurant growth machine: Geofence Local Ads → VIP & Group Menu → WhatsApp VIP Desk → Committed Table → O2O Retention Loop).
- Saved image asset under `public/images/blog/fnb-restaurant-growth-playbook/`.
- Registered module in `src/posts/index.js` (newest first).
- Verified production build and SSG pre-rendering (`dist/blog/fnb-restaurant-growth-playbook.html` - 37.49 KiB, 54 routes rendered, sitemap updated).

## Session KM819 · 2026-10-24
- Expanded visual editorial assets for Episode 2: `/blog/fnb-restaurant-growth-playbook/` to a full suite of 5 sketchnote doodle diagrams adhering strictly to `adityabayu-com-visual-editorial` (hand-drawn charcoal line art on warm-white textured paper with cobalt-blue and muted-yellow accents):
  1. `fnb-diagnostic-triage-doodle.jpg`: 4-point F&B diagnostic triage matrix (Aggregator Tax, Ephemeral Macro KOLs, Cashier Receipt Void, Uncommitted Table Bookings).
  2. `fnb-growth-flywheel-doodle.jpg`: 5-stage restaurant growth machine (Geofence Ads → VIP & Group Menu → WhatsApp Desk → Committed Table → O2O Recall).
  3. `fnb-offline-telemetry-doodle.jpg`: Closed-loop offline conversion tracking (POS Cashier Bill → SHA-256 Hashed Sync → Meta CAPI → Andromeda Ad Engine → High-AOV Diners Return).
  4. `fnb-nano-vs-macro-kol-doodle.jpg`: Unit economics comparison (30 Local Nano-Foodies vs 1 Macro Food Vlogger).
  5. `fnb-30day-turnaround-doodle.jpg`: 30-day restaurant turnaround roadmap (4-week execution sequence).
- Updated `src/posts/fnb-restaurant-growth-playbook.jsx` wiring all 5 figures with complete bilingual captions into both `Body()` (English) and `BodyId()` (Indonesian) sections.
- Updated featured cover image (`meta.img`) to `https://storage.googleapis.com/bluestark_explorer/multioutlet-playbook.png`.
- Maintained zero em dashes, zero prohibited buzzwords, third-person perspective.
- Verified production build (`npm run build`): SSG prerendered `dist/blog/fnb-restaurant-growth-playbook.html` (40.15 KiB) passing cleanly across all routes.

## Session GP628 · 2026-10-24
- Added `/108-strategi-bisnis/`, an ungated Bahasa Indonesia growth playbook for Indonesian business owners. Exactly 108 unique strategies across 12 chapters, each with action, illustrative local business example, metric, and relative execution effort.
- Added live search, goal/category/effort filters, empty/reset state, local-browser saved priorities, and print/PDF styling. The diagnostic CTA points to the existing `/dal/` page without inventing offer terms.
- Reused shared navigation, footer and Seo; Seo now accepts an optional `lang` prop (default remains English). Added Indonesian metadata, CollectionPage/ItemList schema, clean URL folding, sitemap entry, and a discovery link from `/built/`.
- Verified production build, 108-item/12x9 data integrity, prerendered content/canonical/language/sitemap, browser search and combined filtering, details, save/remove and persistence after reload. Checked 390px and 360px widths without horizontal overflow; browser reported no errors or warnings.
- Work is local on `feat/108-strategi-bisnis`; not pushed or deployed. Development preview runs on port 5189.

## Session CH741 · 2026-10-24
- Revised the growth playbook into an interactive selector at the user's request: the initial page shows 12 area choices, and strategy cards render only after a choice, search, or filter.
- Added six-card pagination, responsive three/two/one-column layouts, staggered Framer Motion entrances and reduced-motion support. All 108 strategies remain accessible over 18 pages in the all-strategies view.
- Retained saved priorities, examples/metrics, and print support (current six cards or saved plan). Restored direct strategy and legacy area hash links into the matching category/page. Reset returns to the area chooser.
- Verified initial zero-card/12-choice state, category results (6 then 3 cards), all-strategies pagination, no-match/reset behavior, and expandable examples in the browser. No push or deployment.

## Session HR352 · 2026-10-24
- Removed the growth playbook hero eyebrow and its unused styles/top spacing per browser annotations.
- Rewrote the hero description to explain the tool's 108 options, business challenges, interactive strategy cards, practical steps, Indonesian examples, success metrics, and saved execution priorities. Local change only.

## Session HK436 · 2026-10-24
- Shortened the growth playbook hero after user feedback: "Bisnis stagnan? Temukan langkah berikutnya." Description now explains choosing a challenge to find relevant strategies from 108 options with practical steps and examples, in two sentences. CTA changed to "Cari strategi bisnis saya".
- Removed the decorative "INDONESIA" cover label in the preceding annotation edit. Changes remain local.

## Session CP582 · 2026-10-24
- Applied the user's exact replacement hero copy: eyebrow "Bisnis stuck?", headline "Coba 108 Strategi yang bisa kamu terapkan dalam 30 hari kedepan.", and the supplied conversational subheadline. Restored the eyebrow styling as explicitly requested. Local only.

## Session FS284 · 2026-10-25
- Doubled "Bisnis stuck?" from 0.9rem to 1.8rem (28.8px), with 1.3 line height and mobile/desktop spacing of 0.75rem/1rem. Verified computed size and no horizontal overflow at a 360px CSS viewport. Local only.

## Session DP935 · 2026-10-25
- User authorized commit, push, and production deployment of the 108-strategy page and reviewed refinements. Simplified effort guidance to "Ringan: bisa dikerjakan sendiri. Menengah: perlu persiapan. Intensif: perlu bantuan tim."
- Final production build passed across 54 routes; data integrity confirmed 108 unique strategies in 12 chapters. Release targets the existing `abayuworks` Vercel project and `adityabayu.com` through the `main` Git integration.

## Session VX716 · 2026-11-06
- Updated `/dal/` pricing to Rp1.997.000 from Rp2.997.000 and routed both primary DAL CTAs to the supplied Lynk.id checkout. Local change only.



