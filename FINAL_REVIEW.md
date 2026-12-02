# Final review

## Definition of done

| Criterion | Status |
| --- | --- |
| Homepage positions you as a Senior Product Designer | Done |
| Enterprise fintech work has primary visibility | Done: BitDelta and the design system lead |
| Flagship case studies have dedicated routes | Done: `/work/bitdelta`, `/work/design-system`, `/work/brickbrief` (+ Orfyx, Mizan) |
| Case studies explain decisions, not just screens | Done where evidence exists; **BitDelta still lacks screen-level decisions** (missing evidence) |
| Design-system capability visible and accurately represented | Done, at the level of public evidence |
| Leadership communicated where supported | Done (team of six, review, mentoring); needs confirmation of reporting lines |
| Design-to-code demonstrated | Done (real token code, Orfyx kit, this site) |
| Unsupported claims removed or flagged | Done (see CONTENT_VERIFICATION) |
| Visual experience refined and consistent | Done; legacy CSS still present |
| Mobile layouts functional | Done: no overflow 360–1920px |
| Navigation and contact actions work | Done (verified) |
| Accessibility reviewed | Done (axe 0 violations on all main pages; no SR testing) |
| Performance reviewed | Done |
| Builds without introduced errors | No build step; HTML tag balance validated; no console errors besides the Vercel analytics script, which 404s locally |
| Missing evidence documented | Done (CONTENT_NEEDED) |
| No fabricated research or metrics | Confirmed: every figure traces to the old site or the CV |

## Test results (lab, local, 2 Dec 2026)

Google Fonts are blocked in the test sandbox, so production numbers will differ (likely slightly slower text rendering, unchanged layout). These are **lab** results; no field (CrUX / Vercel Speed Insights) data was available.

| Page | Perf | A11y | Best practices | SEO | LCP | CLS | TBT |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Home, before | 95 | 100 | 96 | 100 | 2.5 s | 0 | 0 ms |
| Home, after | 99 | 100 | 96 | 100 | 1.8 s | 0 | 0 ms |
| BitDelta, before | 94 | 100 | 100 | 100 | 3.0 s | 0 | 0 ms |
| Design system (new) | 100 | 100 | 96 | 100 | 1.4 s | 0.007 | 0 ms |
| BrickBrief, after | 90 | 100 | 96 | 100 | 2.9 s | 0 | 0 ms |

Best practices 96 is the local 404 of `/_vercel/insights/script.js`, which exists only on Vercel.

Functional checks (Playwright): mobile menu open/close/Escape/focus return ✔ · skip link ✔ · focus visible ✔ · one h1 and no skipped heading levels on 6 pages ✔ · title/description/canonical/OG on 6 pages ✔ · all internal links and `#anchors` resolve ✔ · `resume.pdf` served as PDF ✔ · reduced motion shows all content ✔ · analytics events queued without personal data ✔ · no horizontal overflow at 360/390/768/1024/1440/1920 on 6 pages ✔.

Not run: there is no test suite, linter or TypeScript in the repository, and none was added (a static site with no build).

## Competency evaluation

Scores are for **evidence visible on the site**, not your actual ability. A redesign alone does not earn points; evidence does.

| Area | Before | After | What changed | Remaining gap | Gap type | Next level needs |
| --- | --- | --- | --- | --- | --- | --- |
| 1. Product thinking | 5 | 6.5 | BrickBrief framed as data → insight → workflow, decisions with alternatives, shipped vs left out, honest stage; capability links to evidence | No research or validation evidence anywhere; BitDelta has no product decision story | Missing evidence | B3, B4, R1, R2 in CONTENT_NEEDED |
| 2. UX and interaction design | 6 | 6.5 | Money-in journey named; Orfyx/Mizan state work surfaced from the homepage | No fintech flow shown at screen level: the most important gap for fintech hiring | Missing evidence | B1, B2 (one real flow with states) |
| 3. Visual and UI craft | 7 | 7.5 | Calmer, editorial hierarchy; consistent cards; real product imagery; mobile reworked | Little close-up UI detail from BitDelta (gallery hidden) | Presentation + evidence | B8; annotated close-ups |
| 4. Design systems | 4 | 6 | Dedicated case study: architecture layers, brand theming, white-label, governance, token code | Architecture, components and governance of the D24 system are undocumented | Missing evidence | D1–D7 |
| 5. Design-to-build fluency | 6 | 7 | Real token code, Orfyx kit, "how this site is built" | No code from an actual product; which parts you built is unstated | Missing evidence | T1, T3 |
| 6. Communication | 6 | 7.5 | 10-second hero, 30-second executive summaries, scoped numbers, evidence notes, UK English | Reflection sections absent (deliberately not invented) | Missing evidence | B9, R6, O4 |

### Readiness

- **Senior Product Designer: credible now.** The homepage states the level and specialisation within seconds. Professional fintech work leads. Claims are scoped and honest. The independent products show end-to-end ownership that many senior candidates lack. **The biggest risk** is a fintech hiring manager asking "show me a flow". The BitDelta page cannot answer that yet. Closing B1/B2 is the single highest-value action.
- **Lead Product Designer: not yet evidenced.** The claims are there (team of six, design review, system ownership), but the site has no story that *shows* leadership: a decision influenced, a person developed, a standard raised. Lead panels will probe exactly that. Whether this is a gap in evidence or in experience is something only you can answer. Start with L1–L4 and D5.

## Remaining recommendations

1. **Add one real BitDelta flow with states** (B1, B2). Highest impact.
2. **Answer L1** (line management or not) and adjust the wording everywhere it appears.
3. **Remove dead CSS/JS** for the removed homepage sections (bento, marquees, process walkthrough, greeting, custom cursor): roughly 20–25 KB unminified. Not done this round, to keep the change reviewable.
4. **Regenerate `resume.pdf`** if you change any title or claim (see `cv/README.md`). Titles already match; the availability line differs ("full-time roles and freelance" vs "Senior and Lead roles").
5. **Update `og-v2.png`** to the new positioning ("Senior Product Designer · Fintech · Design Systems").
6. **Enable Vercel Web Analytics** (and custom events, if your plan supports them) to see the new `data-track` events.
7. **Fix contrast on `/orfyx-design-system`** swatch labels.
8. **Typed content model:** the brief suggested typed project data. Not done: the site has no build step, and rendering case studies from JSON on the client would hurt SEO and no-JS reading. If the portfolio grows past ~8 case studies, move to a static generator (Astro or Eleventy) with a typed collection.
