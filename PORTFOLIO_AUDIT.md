# Portfolio audit

Audit of the repository as it stood at commit `90574e3`, before this round of changes. Internal document: `.vercelignore` keeps all `*.md` files out of the deployment.

## 1. What the site is

| Area | Finding |
| --- | --- |
| Stack | Hand-written static HTML, one shared stylesheet (`assets/site.css`, ~52 KB) and one script (`assets/site.js`, ~30 KB). No build step, no dependencies. Deployed on Vercel with `cleanUrls`. |
| Routes | `/`, `/work/bitdelta`, `/work/brickbrief`, `/work/orfyx`, `/work/mizan`, `/orfyx-design-system`, `/404`. Case studies already had dedicated, shareable URLs. |
| Content model | Content lives directly in HTML. No project data layer. |
| Tokens | A primitive grey ramp (`--black` … `--white`), three font families, `--maxw`, `--pad`. No semantic tokens; colours referenced directly (`var(--g-400)`) and in inline `style` attributes. |
| Type | Bricolage Grotesque (display), Hanken Grotesk (body), JetBrains Mono (labels). Good pairing; display used in very large uppercase. Plus four Noto subsets loaded only for the animated greeting. |
| Images | Every screenshot already had JPG + WebP + 750px WebP, `width`/`height`, `loading="lazy"`. Strong. |
| Analytics | Vercel Web Analytics script, page views only. |
| SEO | Titles, descriptions, canonical, OG/Twitter, JSON-LD `Person`, sitemap, robots. Solid. |
| Baseline lab scores | Lighthouse (local, mobile, Google Fonts blocked in the test sandbox): home 95 / 100 / 96 / 100 (Perf / A11y / BP / SEO), LCP 2.5 s; BitDelta 94 / 100 / 100 / 100, LCP 3.0 s. |
| Baseline axe | Home: 0 violations. Every case page: no `<main>` landmark, content outside landmarks. `/orfyx-design-system`: 83 colour-contrast failures (mostly swatch labels). |

## 2. Positioning and competency gaps (the main problem)

The site was technically well made but **positioned as a "designer who builds side projects"**, not as a senior or lead fintech product designer.

1. **Hero led with a typed multilingual greeting** and "leading fintech design by day and building my own products". Specialisation and seniority were implied, not stated.
2. **Personal projects came first.** Mizan, Orfyx and BrickBrief were rows 01–03; BitDelta, the strongest professional evidence, was row 04 under "in-house".
3. **No design-system case study.** The strongest senior claim ("one system, five platforms, 20+ engineers") lived in a bento card and two sentences.
4. **Generic content:** a skills marquee (16 tags), a "Design / Build / Ship / Repeat" marquee, an animated design-principles demo (hierarchy, proximity…), a generic five-step process walkthrough, and a tools list. None of it is evidence; all of it is common to junior portfolios.
5. **Leadership was a single clause** ("Lead a team of 6 designers") in the experience list.
6. **Case studies varied in depth.** Orfyx and Mizan had decisions, IA, flows and state matrices (strong). BitDelta was a product overview with no problem, decision or outcome narrative. BrickBrief was mid-depth.
7. **No 30-second summary** on any case: role, team, timeline, scope and outcome had to be assembled from the prose.
8. **Unlabelled evidence.** Company-scale numbers (400K+ users, 150+ countries) sat next to personal claims with no distinction; the BitDelta case listed "Reach: 400K+ verified users" as if it were the design outcome.
9. **Status ambiguity.** Personal and professional work were separated by group labels only; product stage (live, early access, unvalidated) was not consistently stated.

## 3. Content and claims issues

| Issue | Where | Action taken |
| --- | --- | --- |
| Company user counts presented beside personal impact | Home bento, BitDelta meta "Reach" | Labelled "Company scale" with an explicit note; removed from BitDelta meta. |
| Job title inconsistency: "Junior UI Designer" (site) vs "UI Designer" (CV) at Crazydes | Experience | Site now matches the CV ("UI Designer"); flagged in CONTENT_VERIFICATION. |
| "Lead a team of 6 designers" with title "Senior UI/UX Designer" | Home, CV | Kept (your own claim), flagged for confirmation of reporting lines. |
| Mizan: "live as a product residents check before they pay" implies usage | Mizan outcome | Reworded; usage explicitly not claimed. |
| Orfyx: "live in the UAE and India", Stripe and Razorpay payments | Orfyx | Kept; flagged for verification; added "not claimed" line for gym/member counts. |
| BrickBrief: market framing presented without research | BrickBrief problem | Evidence note added; stage and non-validation stated. |
| "Available" badge in nav | Nav | Removed from nav; contact section keeps your existing wording ("Open to … roles and selected freelance work"). Flagged. |
| TODO comments with placeholder metrics in HTML source | Orfyx, Mizan, BrickBrief | Removed (moved to CONTENT_NEEDED). They were not rendered, but they shipped in the page source. |

## 4. UX, accessibility and technical findings

- **Custom cursor** replaced the system pointer site-wide: an "excessive cursor effect" that also hid the native cursor. Removed.
- **Nav relied on `mix-blend-mode: difference`** for contrast over the light hero; automated tools (and some forced-colour modes) cannot see that. Home nav now uses real dark text until scrolled.
- **Nav on small screens:** four links plus a clock in one row; no menu. Replaced with an accessible disclosure menu below 860px.
- **No `<main>` landmark on case pages** (axe). Fixed on all five case pages.
- **No `prefers-reduced-motion` gaps** found: existing handling was good and is kept.
- **Dead weight:** four Noto font subsets for the greeting; ~25 KB of CSS/JS for the bento, marquees and process demo that no longer render. Fonts removed; the dead CSS/JS is still present (see FINAL_REVIEW, remaining work).
- **No broken internal links** found. External white-label sites (OFZA, DoshFX, Visiion) have changed since the work, as the site already disclosed; they are no longer linked as evidence.

## 5. Planned improvements (all implemented, see CHANGELOG.md)

1. New homepage information architecture: Nav → Hero → Scope at a glance → Selected work (3 flagship + 2 secondary + also shipped) → What I bring → Principles → Experience and leadership → About → Contact.
2. New `/work/design-system` case study.
3. Every case study: executive summary, status tags, on-page contents, evidence notes, explicit "not claimed" statements.
4. BitDelta rebuilt around the money-in problem; BrickBrief around data → insight → workflow, decisions with alternatives, and shipped-vs-excluded scope.
5. Semantic token layer and evidence-led components documented in DESIGN_SYSTEM.md.
6. Accessibility, responsive and performance re-verified (ACCESSIBILITY_REPORT.md, FINAL_REVIEW.md).
