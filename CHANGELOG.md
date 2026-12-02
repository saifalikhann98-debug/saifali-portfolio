# Changelog

## 2026-12-02: Senior / Lead positioning overhaul

### Homepage (`index.html`), rebuilt
- New information architecture: Nav → Hero → Scope at a glance → Selected work → What I bring → Principles → Experience and leadership → About → Contact.
- **Hero:** "Senior Product Designer · Fintech · Design Systems / I design complex products. And build them." Two CTAs (View selected work, Download CV), portrait, and four verified facts (current role, focus, practice, location).
- **Scope at a glance:** four figures, each labelled Personal / Leadership / Design system / Company scale, with a note separating company scale from personal impact.
- **Selected work:** professional fintech first. Three flagship cards (BitDelta, Design system, BrickBrief), each with role, problem, platform, outcome and a status tag. Orfyx and Mizan as secondary cards; white-label and freelance work as an "Also shipped" list.
- **What I bring:** four capability areas, each linking to evidence in a case study.
- **Principles:** four principles drawn from real decisions in the case studies.
- **Experience and leadership:** dated timeline with scope bullets for D24 (leadership, system, product, collaboration).
- **About:** concise, fintech- and build-focused.
- **Contact:** "Building a complex product? Let's talk." Email, copy, LinkedIn, resume, phone, Behance.
- **Kept at your request:** the "At a glance" bento (restored after the hero, replacing the "Scope at a glance" strip); its 400K+ card now says "company figure".
- **Removed:** typed multilingual greeting and its four Noto font subsets, skills marquee, approach manifesto, Design/Build/Ship marquee, tools list, nav "Available" badge. All remain in git history.

### Case studies
- **New:** `/work/design-system`: context, problem, architecture layers, three-brand theme board, white-label, governance, design-to-code (real token code from this site and the Orfyx kit), outcomes.
- **BitDelta:** rebuilt around the money-in problem; executive summary, constraints of financial UX, money-in journey (labelled indicative), system section, collaboration, shipped vs not measured. Hidden App Store gallery kept hidden.
- **BrickBrief:** executive summary, data → insight → workflow framing, decisions as Decision / Instead of / Why, shipped vs deliberately left out, honest stage statement.
- **Orfyx, Mizan:** executive summary, status tags, contents, section anchors, "Not claimed" lines; placeholder TODO comments removed from source.
- All case pages: new nav, `<main>` landmark, on-page contents, evidence notes, case order BitDelta → Design system → BrickBrief → Orfyx → Mizan, `en-GB`, `og:type=article`, keyword-accurate titles.

### System and code
- `assets/site.css`: v2 semantic token layer (colour, type scale, space, radius, motion) with a `.light` scope theme; new components (see DESIGN_SYSTEM.md).
- `assets/site.js`: custom cursor removed; accessible small-screen menu; privacy-safe named analytics events (`data-track`: Resume download, Contact click, LinkedIn click, External project visit, Case study view).
- `sitemap.xml`: new route, `lastmod`, priorities by importance.
- `.vercelignore`: internal `*.md` docs not deployed.

### Documentation
- Added PORTFOLIO_AUDIT, CONTENT_NEEDED, CONTENT_VERIFICATION, DESIGN_SYSTEM, ACCESSIBILITY_REPORT, FINAL_REVIEW, CHANGELOG.
