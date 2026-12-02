# Saifali Khan — Portfolio

Personal portfolio for **Saifali Khan**, product designer in Dubai who designs products and then builds them.

Plain static site — hand-written HTML, CSS and JS. No build step, no dependencies.

## Structure

| Path | What it is |
| --- | --- |
| `index.html` | Home: hero, scope at a glance, selected work (3 flagship + 2 secondary), what I bring, principles, experience and leadership, about, contact |
| `work/*.html` | Case studies, served at `/work/<name>` (`cleanUrls` in `vercel.json`) |
| `orfyx-design-system.html` | ORFYX design system & UI kit, linked from the Orfyx case study |
| `assets/site.css` | The one stylesheet every page shares (v2 semantic tokens at the end, see `DESIGN_SYSTEM.md`) |
| `assets/site.js` | Shared behaviour: scroll reveal, interactions, view transitions |
| `img/` | Screenshots and portrait — each `NAME.jpg` has `NAME.webp` + a half-size WebP |
| `404.html` | Not-found page (Vercel serves it automatically) |
| `og-v2.png` | 1200×630 social share card |
| `resume.pdf` | Résumé, generated from `cv/cv.html` (see `cv/README.md`) |
| `tools/webp.py` | Makes the WebP copies for new images |

`.vercelignore` keeps repo-only files (all `*.md`, `cv/`, `tools/`) out of the deployment.

Internal docs: `PORTFOLIO_AUDIT.md`, `CONTENT_NEEDED.md`, `CONTENT_VERIFICATION.md`, `DESIGN_SYSTEM.md`, `ACCESSIBILITY_REPORT.md`, `CHANGELOG.md`, `FINAL_REVIEW.md`.

## Local preview

```bash
npx serve .          # honours cleanUrls, so /work/mizan works
# or: python3 -m http.server 8000   (then open /work/mizan.html)
```

## Adding a case study

1. Copy `work/design-system.html` (the cleanest template) to `work/<name>.html` and replace the content.
   Keep the `<head>` links to `/assets/site.css` and `/assets/site.js`.
2. Screenshots: export at 1500px wide as `img/NN-<name>-<what>.jpg`, then
   `python3 tools/webp.py img/NN-*.jpg` and wrap the `<img>` in the same
   `<picture>` markup the other case studies use.
3. Add a card to `index.html` (`.fcard` for flagship work, `.pc` for secondary)
   with role, problem, platform and a status tag.
4. Add the URL to `sitemap.xml` and fix the prev/next links in `.case-nav`.

## Deploy

Vercel, Git integration: pushes to `main` deploy to production, other
branches get preview URLs. Framework preset **Other**, no build command,
output directory `./`.

**Analytics:** pages load Vercel Web Analytics (`/_vercel/insights/script.js`).
Turn it on once in the dashboard — Project → Analytics → Enable — or the
script 404s harmlessly.

## Custom domain — how to switch

The site lives at **saifalikhan.vercel.app** (primary; the original
`saifali-portfolio-sooty.vercel.app` redirects to it).

Absolute URLs (canonical, OG, JSON-LD, sitemap, robots, and the portfolio line
in `cv/cv.html`) are hardcoded and verified consistent. To move to a custom
domain, run this from the repo root, regenerate `resume.pdf` (see `cv/README.md`)
and push:

```bash
grep -rl 'saifalikhan.vercel.app' --include='*.html' --include='*.xml' --include='*.txt' . \
  | xargs sed -i '' 's|saifalikhan.vercel.app|YOUR-DOMAIN.com|g'
```

Then, in the Vercel dashboard (project **saifali-portfolio**):

1. Settings → Domains → Add → enter the domain.
2. At your registrar: apex `A` record → `76.76.21.21`; `www` `CNAME` → `cname.vercel-dns.com`.
3. Set the custom domain as **primary** (Vercel then 308-redirects the *.vercel.app URL).
4. Push the URL swap commit (step above) so canonical/OG/sitemap match the new domain.
5. Re-scrape the OG cards (opengraph.xyz or the platform debuggers) — they cache.
