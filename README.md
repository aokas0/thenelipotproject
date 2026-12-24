# The Nelipot Project website

Source of **https://thenelipotproject.com**, the site of The Nelipot Project, a boutique social and marketing agency for CPG and hospitality brands.

It is a static site with no framework and no server. `index.html` holds the whole site (HTML, CSS and JS), plus `img/`. Each section also has its own real page (`/about/`, `/services/`, `/katjes-usa/` …), generated from `index.html` by `build-pages.js`. It is hosted free on **GitHub Pages** from the `main` branch of `aokas0/thenelipotproject`.

| Doc | What it covers |
|---|---|
| [BLUEPRINT.md](BLUEPRINT.md) | How the site is built, where each piece of content lives, design rules, and the decisions behind them |
| [DEPLOY.md](DEPLOY.md) | Publishing, the domain and DNS (without breaking email), HTTPS, Search Console |
| [HANDOFF-JORDAN.md](HANDOFF-JORDAN.md) | For Jordan's Claude: how to make design changes and hand them over for deploy |

## Who does what

- **Jordan** designs and writes, working with her own Claude. Her Claude delivers the changed files as described in [HANDOFF-JORDAN.md](HANDOFF-JORDAN.md).
- **Anderson** (with Claude Code on his PC) reviews the changes, rebuilds the pages and deploys.

## Edit and publish

1. Change `index.html` or the files in `img/`. Never edit the generated `*/index.html`, `404.html` or `sitemap.xml`.
2. Rebuild the pages: `node build-pages.js`.
3. Preview locally: `python -m http.server 8765`, then open http://localhost:8765. Use the server, not a double-click on the file: the pages use root paths.
4. Publish:
   ```bash
   git add -A
   git commit -m "Describe the change"
   git push
   ```
   GitHub Pages republishes in about a minute.

Most text (services, case studies, team bios, testimonials, logos) lives in the JS arrays near the bottom of `index.html`, not in the HTML. See [BLUEPRINT.md](BLUEPRINT.md#3-where-the-content-lives).

## Accounts and services

| What | Where | Account |
|---|---|---|
| Code and hosting | github.com/aokas0/thenelipotproject (public), GitHub Pages | Anderson (`aokas0`) |
| Domain and DNS | Squarespace Domains, thenelipotproject.com | Jordan |
| Email | Google Workspace (`@thenelipotproject.com`) | Jordan |
| Contact form | Web3Forms, form "Nelipot website inquiry" | jordan@thenelipotproject.com |
| Google Search | Search Console, Domain property `thenelipotproject.com` | Jordan |
| Google Maps and local search | Google Business Profile "The Nelipot Project" | Jordan |
| Booking | Calendly `thenelipotproject/the-nelipot-project-consultation` | Jordan |

## History: what was built (December 2026)

**The site.** Jordan designed it with Claude, and it arrived as `nelipot-site-deploy.zip`: one `index.html` with every section (home, services, case studies with Katjes USA, The Royal Codes and Charlton, about, contact) plus the images.

**Hosting.**
- 2026-12-14: first published on Netlify. Netlify's free plan forces a "Powered by Netlify" badge, so the site moved to GitHub Pages (free, no badge) the same day and the Netlify project was deleted.
- The repo, README, BLUEPRINT and DEPLOY docs were created at that point.

**Domain (2026-12-14).** In Squarespace DNS:
- Removed the old Google website records: 8 A and 8 AAAA records on `@` and `www`, all pointing to `216.239.x.21` / `2001:4860:4802:x::15`.
- Added 4 A records on `@` to GitHub (`185.199.108–111.153`) and a CNAME `www → aokas0.github.io`.
- Email was left untouched (5 MX records, the SPF and DKIM TXT records, and the Google verification CNAME `jfvwcik2bcbp`). A test email was sent and received afterwards.
- Screenshots of the records before and after, plus a text copy, are kept on Anderson's PC (`Desktop\nelipot-dns-backup`), outside this public repo.
- HTTPS: GitHub is issuing the certificate. Once it shows as approved, turn on **Enforce HTTPS** under Settings → Pages.

**Content.**
- Anderson's bio replaced the placeholder. It has the same five-part structure as Jordan's and focuses on data and AI, plus Central, Maido and Mérito.
- Jordan's bio got proper capitalization. The words didn't change.

**Contact form.** It used to open the visitor's email app (`mailto:`), which fails for anyone without one set up. It now sends through Web3Forms straight to jordan@, with reply-to set to the visitor. A hidden spam trap filters bots, and if the service fails the old email-app option comes back. The "in this preview" note was removed.

**SEO.**
- Added `robots.txt`, `sitemap.xml`, a canonical URL, absolute Open Graph image and URL (for link previews), and Organization structured data (JSON-LD).
- Search Console verified the domain automatically through the existing Google CNAME. The sitemap was submitted and read successfully.
- The Google Business Profile already existed: verified, 5.0 stars, 9 reviews. Its website link was updated to the new site.
- The site was split into real pages. Each section has its own URL, title, description and canonical. Old `#section` links redirect to the new paths.

**Jordan's update (2026-12-24).** Brand logos reordered so similar brands are spread out, Walmart added and Monclos removed. "How we work" on the services page gained a fifth step, "month 4+ · ongoing support". Her zip was based on the original draft, so only her changes were merged into the live version.

**Still open.**
- Enforce HTTPS once the certificate is ready.
- In Search Console, run URL inspection → Request indexing for `https://thenelipotproject.com/`.
- Optional: Google Analytics, monthly Business Profile posts, and pre-rendering the JS-built content (see BLUEPRINT).
