# The Nelipot Project website

Source of **thenelipotproject.com**, the site of The Nelipot Project, a boutique social and marketing agency.

It is a static site: one `index.html` (HTML, CSS and JS together) plus images. Each section also has its own real page (`/about/`, `/services/`, `/katjes-usa/` …), generated from `index.html` by `build-pages.js`. There is no build step, framework or server. It is hosted free on **GitHub Pages** from the `main` branch.

| Doc | What it covers |
|---|---|
| [BLUEPRINT.md](BLUEPRINT.md) | How the site is built, where each piece of content lives, design rules, and the decisions behind them |
| [DEPLOY.md](DEPLOY.md) | Publishing, the domain and DNS (without breaking email), and the go-live checklist |

## Edit and publish

1. Change `index.html` or the files in `img/`. Never edit the generated `*/index.html`, `404.html` or `sitemap.xml`.
2. Rebuild the pages: `node build-pages.js`.
3. Preview locally: `python -m http.server 8765`, then open http://localhost:8765.
4. Publish:
   ```bash
   git add -A
   git commit -m "Describe the change"
   git push
   ```
   GitHub Pages republishes in about a minute.

Most text (services, case studies, team bios, testimonials, logos) lives in the JS arrays near the bottom of `index.html`, not in the HTML. See [BLUEPRINT.md](BLUEPRINT.md#where-the-content-lives).
