# Portfolio design system

The site is plain HTML/CSS/JS with no build step. The system lives in `assets/site.css`; behaviour in `assets/site.js`. The v2 layer (semantic tokens and evidence-led components) is at the end of `site.css` under `PORTFOLIO SYSTEM v2`. New markup should use v2 tokens and components.

## 1. Token architecture

Three tiers, the same model described in the design-system case study (`/work/design-system#code`).

**Primitives** (raw values; only referenced by semantic tokens)

| Token | Value | Notes |
| --- | --- | --- |
| `--black` | `#0A0A0A` | Page background (dark) |
| `--ink` | `#141414` | Raised dark surface |
| `--g-800` `--g-600` `--g-400` `--g-300` `--g-200` `--g-100` | `#1E1E1E` `#3A3A3A` `#6E6E6E` `#8F8F8F` `#C9C9C4` `#E7E7E2` | Neutral ramp |
| `--white` | `#FAFAF7` | Warm off-white |
| `--paper` | `#FFFFFF` | |

**Semantic** (what components use). Defined on `:root` (dark) and re-pointed by the `.light` scope theme.

| Token | Dark (`:root`) | Light (`.light`) | Use |
| --- | --- | --- | --- |
| `--bg` | black | white | Section background |
| `--surface` / `--surface-2` | ink / g-800 | paper / `#F1F1EC` | Cards, raised areas |
| `--text` | white | black | Primary text |
| `--text-muted` | g-300 (6.4:1 on black) | g-600 (11:1 on white) | Secondary text; both pass AA |
| `--border` / `--border-strong` | g-800 / g-600 | g-100 / `#BDBDB6` | Dividers / interactive outlines |
| `--accent` / `--on-accent` | white / black | black / white | Primary action |
| `--success` `--warning` `--error` `--info` | `#4ADE80` `#F5B544` `#F87171` `#7DB8FF` | `#157A45` `#8A5A00` `#B3271E` `#1D5FB8` | Status dots, evidence-note borders. Never the only signal: always paired with a text label |

**Type**

| Token | Value | Use |
| --- | --- | --- |
| `--display` | Bricolage Grotesque | Headings, numbers |
| `--body` | Hanken Grotesk | Body copy |
| `--mono` | JetBrains Mono | Labels, metadata, code |
| `--fs-display` | `clamp(2.5rem, 6.4vw, 5.4rem)` | Home hero, contact |
| `--fs-h1` | `clamp(2.2rem, 5vw, 4rem)` | Case subtitles (`.case-h1`) |
| `--fs-h2` | `clamp(1.7rem, 3.4vw, 2.6rem)` | Section headings, card titles |
| `--fs-h3` | `clamp(1.2rem, 1.8vw, 1.45rem)` | Sub-sections |
| `--fs-lead` | `clamp(1.12rem, 1.6vw, 1.32rem)` | Intro paragraphs |
| `--fs-body` | `1.0625rem` (17px) | Body |
| `--fs-small` | `.9375rem` (15px) | Card copy, definitions |
| `--fs-label` | `.72rem` | Mono eyebrows (uppercase, tracked) |
| `--lh-body` / `--measure` | `1.65` / `68ch` | Long-form readability |

Case-study titles keep the original giant uppercase `.case-title` as the visual signature.

**Space, radius, motion, layout**

- Spacing: `--s-1` … `--s-9` = 4, 8, 12, 16, 24, 32, 48, 64, 96 px. Section padding `--section: clamp(72px, 10vw, 128px)`.
- Radius: `--radius` 4px (images, boxes), `--radius-l` 10px (menu panel). Pills use 999px.
- Motion: `--dur` .22s, `--ease` `cubic-bezier(.16,1,.3,1)`. All motion is disabled under `prefers-reduced-motion: reduce`.
- Layout: `--maxw` 1280px, `--pad` `clamp(20px, 5vw, 72px)`.
- Breakpoints (by component, not global): 420, 460, 520, 600, 700, 760, 820, 860 (nav), 900, 1000px.

## 2. Components

### Site chrome
| Component | Class | Notes |
| --- | --- | --- |
| Header / nav | `nav`, `.nav-links`, `.nav-cta`, `.menu-btn` | Work, About, Approach, Contact, Resume + "Get in touch". Below 860px collapses to a disclosure (`aria-expanded`, Escape closes and returns focus). Frosted bar once scrolled, matching the section underneath. |
| Skip link | `.skip` | Moves focus to `#main`. |
| Footer | `footer` | |
| Buttons | `.btn`, `.btn-solid` | Mono label; inverts on hover; `.light` variants. |
| Text link | `.tlink` | Underlined, used inline and for evidence links. |
| Tag | `.tag`, `.tag-live`, `.tag-early`, `.tag-pro` | Status labels: Professional, Personal project, Live, Early access. Dot colour plus text. |
| Eyebrow | `.eyebrow` | Mono uppercase section label. |

### Homepage
| Component | Class | Notes |
| --- | --- | --- |
| Hero | `.h2-hero`, `.h2-grid`, `.h2-title`, `.h2-lead`, `.facts` | Value proposition, two CTAs, portrait, four verified facts. |
| Section heading | `.sh` | Eyebrow + heading left, context paragraph right. |
| Impact strip | `.impact` (`.n`, `.d`, `.scope`), `.impact-note` | Every figure carries a scope label (Personal, Leadership, Design system, Company scale). |
| Flagship card | `.fcard`, `.fmedia`, `.fmedia.trio`, `.fbody`, `.fdl`, `.fcta` | Image, category, status tag, title (whole card clickable via the title link's `::after`), summary, Role / Problem / Platform / Outcome list. Alternates image side. |
| Secondary card | `.more`, `.pc` | Smaller image card. |
| Also-shipped list | `.also` | Name, one-line context, link. |
| Capabilities | `.caps`, `.cap` | Four areas, each with evidence links. |
| Principles | `.principles` | Principle + where it came from + link. |
| Timeline | `.tl` | Dates, role, company, scope bullets. |
| Prose | `.prose`, `.cols2`, `.h-sec` | About text at reading measure. |
| Contact | `.c2`, `.clinks`, `.clink` | 44px minimum targets. |

### Case studies
| Component | Class | Notes |
| --- | --- | --- |
| Case header | `.case-hero`, `.case-eyebrow`, `.case-title`, `.case-sub`, `.tags`, `.livelink` | |
| Executive summary | `dl.exec` (`.wide` spans 2 columns) | Product, problem, role, team, timeline, platforms, scope, verified outcome. 4 → 2 → 1 columns. |
| Contents | `.toc` (`role="navigation"`) | Pill links to section ids. |
| Section | `.case-body` (+ `id`) | Heading left, `.bodytext` right at 68ch. `h3`, `ul.bl` supported. |
| Evidence note | `.note` (`.note.ok`) | Amber left border: states what is and isn't documented. |
| Decision card | `.dec > article > dl` | Decision / Instead of / Why. |
| Scope split | `.split` | Shipped vs deliberately left out. |
| Flow diagram | `.flow`, `.step`, `.step.key`, `.branch` | Steps with arrows; `role="list"`. Label as indicative when not verified. |
| State matrix | `.states`, `.s` | Interaction and edge states. |
| IA tree | `.ia` | Site maps with expandable chip lists. |
| Layer diagram | `.layers`, `.ly`, `.ly.var` | Architecture tiers; dashed = varies per brand/product. |
| Theme board | `.themes` | Same pattern across brands. |
| Screenshot | `figure.shot` | Click to open lightbox (`site.js`). |
| Code sample | `pre.codeblock`, `.codecap` | Scrollable, focusable. |
| Product family | `.fam` (BitDelta only) | |
| Next / previous | `.case-nav` | Order: BitDelta → Design system → BrickBrief → Orfyx → Mizan. |

## 3. Rules

1. **Components use semantic tokens only.** Raw `--g-*` values belong in the semantic layer. Older components still reference primitives; migrate when touched.
2. **No inline `style` for colour.** Inline spacing is tolerated on one-off section wrappers only.
3. **Every claim has a scope.** Numbers state whose number they are; products state their status with a `.tag`.
4. **Empty is better than fake.** If evidence is missing, omit the section or use `.note`. Never placeholder text.
5. **Colour is never the only signal.** Status dots always sit next to a word.
6. **Targets ≥ 44px** for standalone controls; inline text links are exempt (WCAG 2.5.8).
7. **Motion is optional.** Anything animated must have a static equivalent under reduced motion.
8. **`nav` element is reserved** for the site header (global `nav{position:fixed}` rule); use `role="navigation"` for in-page navigation.

## 4. Adding a case study

1. Copy `work/design-system.html` (cleanest v2 template) to `work/<slug>.html`.
2. Fill the head (title, description, canonical, OG image), the executive summary and the contents list.
3. Use `.case-body` sections with ids matching the contents list. Leave a section out rather than shipping it thin.
4. Images: `python3 tools/webp.py img/NN-<name>.jpg`, then `<picture>` markup as elsewhere.
5. Add the card to `index.html`, the URL to `sitemap.xml`, and fix `.case-nav` links.
