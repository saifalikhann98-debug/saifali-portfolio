# Accessibility report

Target: WCAG 2.2 AA. **This is not a conformance claim.** It records automated results, targeted manual checks and known limitations. A full assessment would need screen-reader testing on real devices (VoiceOver iOS/macOS, TalkBack, NVDA) and a manual review of every success criterion.

Test date: 2 Dec 2026. Local static server, Chromium (Playwright), axe-core 4.10.2 with `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa, best-practice` rules, Lighthouse 12.2.1.

## Automated results

| Page | Before (violations) | After |
| --- | --- | --- |
| `/` | 0 | 0 |
| `/work/bitdelta` | 2 (no `main` landmark; content outside landmarks) | 0 |
| `/work/design-system` | new | 0 |
| `/work/brickbrief` | 2 (same) | 0 |
| `/work/orfyx` | 2 (same) | 0 |
| `/work/mizan` | 2 (same) | 0 |
| `/404` | — | 0 |
| `/orfyx-design-system` | 3 (83 contrast nodes, landmarks) | **not changed** (see limitations) |

Lighthouse accessibility: 100 on every page tested (home, BitDelta, design system, BrickBrief).

## Fixes made

- **Landmarks:** every case page now has `<main id="main">`; the site header is a labelled `nav`; in-page contents and next/previous use `role="navigation"` with labels.
- **Skip link** targets `#main` on every page and moves focus (verified: first Tab reaches it, Enter focuses `main`).
- **Nav contrast:** the home nav no longer depends on `mix-blend-mode` over the light hero; it has real dark text until the page scrolls.
- **Mobile menu:** disclosure button with `aria-expanded` and `aria-controls`, at least 44px tall. Escape closes it and returns focus to the button; choosing a link closes it.
- **Custom cursor removed.** The system pointer is no longer hidden.
- **Headings:** one `h1` per page, no skipped levels (verified on all six pages).
- **Language:** `lang="en-GB"` on rewritten pages.
- **Alt text:** decorative card thumbnails are `alt=""` inside `aria-hidden` links that are removed from the tab order (the card title is the accessible link). Content screenshots keep descriptive alt text.
- **Status is never colour only:** every status dot sits beside a text label.
- **Code sample** is focusable (`tabindex="0"`) so keyboard users can scroll it.
- **Reduced motion:** reveal content is fully visible with `prefers-reduced-motion: reduce` (verified); the new card hover scale is disabled too.

## Manual checks

| Check | Result |
| --- | --- |
| Keyboard: all links and buttons reachable, visible focus (`:focus-visible` 2px outline) | Pass (spot-checked nav, menu, TOC, cards, contact) |
| Reflow at 320–390px with no horizontal scroll | Pass: no overflow at 360, 390, 768, 1024, 1440, 1920 on any page |
| Target size (2.5.8) | Pass, with inline links in sentences relying on the inline exception (e.g. "Orfyx states", "CV (PDF)") |
| Text spacing / zoom 200% | Not formally tested |
| Screen reader | **Not tested** on real assistive technology |

## Known limitations

1. **`/orfyx-design-system`** has 83 contrast failures, mostly small labels on colour swatches and volt-on-white specimens. It is a standalone UI-kit page with its own styles; it was left unchanged to preserve the original artefact. Fix by raising label contrast on swatches.
2. **Decorative "design canvas"** (layer selection boxes on hover) still runs on the original case pages. It is `aria-hidden`, but it adds visual noise for some users. Consider removing it.
3. **Lightbox:** focus handling inside the screenshot lightbox was not re-audited this round.
4. **External sites** linked from case studies are outside this report.
