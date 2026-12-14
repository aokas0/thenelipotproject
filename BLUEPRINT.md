# Blueprint: The Nelipot Project website

## 1. Purpose

The agency's storefront. It needs to show the work (case studies, client logos, results), introduce the people, and turn visitors into calls (Calendly) or inquiries (email). Nothing else, so the site stays static, fast and free to host.

## 2. Architecture

```
nelipot-site/
├── index.html     the whole site: markup, CSS (<style>) and JS (<script>)
├── favicon.ico
├── .nojekyll      tells GitHub Pages to serve files as they are, with no Jekyll build
├── CNAME          the custom domain for GitHub Pages (added at go-live)
├── img/
│   ├── icon/      favicons (48/96/192/512) and apple-touch-icon
│   ├── m/         single-tone brand logos for the scrolling strips
│   ├── c/         client logo tiles
│   ├── p/ h/ rc/ ch/   photography (hospitality, Royal Codes, Charlton)
│   ├── t/         team photos: <id>.jpg, matching the id in the `team` array
│   └── *.jpg/png  Katjes photos, brand marks
├── README.md  BLUEPRINT.md  DEPLOY.md
```

- **One page, many views.** Each view (`.view`) is a section of `index.html`. `route()` reads the URL hash (`#about`, `#katjes-usa` …) and shows the matching view, so links and the back button work with no server.
- **Content as data.** Repeated content is stored in JS arrays and rendered into the page on load. To change content, edit the arrays and leave the HTML alone.
- **One dependency.** The Inter font loads from Google Fonts. There are no other external scripts and no trackers.

## 3. Where the content lives

All of these are `const` arrays in the `<script>` block near the end of `index.html`.

| Array | Content |
|---|---|
| `pages` | Navigation tabs (hash and label) |
| `logos` | Client logos in the scrolling strips |
| `svc`, `expertise`, `pills`, `needs` | Services and capabilities |
| `results`, `stats` | Headline numbers |
| `Q` | Testimonials |
| `team` | The people behind it: `[photoId, name, role, bio]`. In `bio`, `\n\n` starts a new paragraph |
| `cases`, `minis` | Case studies and their cards |
| `steps`, `tl` | Process and timeline |
| `content`, `paid`, `where`, `why` | Case study detail (content, paid media, retail, reasons) |

Contact:
- **Book a call** goes to Calendly: `https://calendly.com/thenelipotproject/the-nelipot-project-consultation`.
- **Contact form** posts to **Web3Forms** (free, 250 submissions a month), which emails each inquiry to jordan@thenelipotproject.com with reply-to set to the visitor. The access key is in the submit handler and is public by design. Manage it at web3forms.com, signed in as jordan@. If the service fails, the form falls back to opening the visitor's email app (`mailto:`). A hidden `botcheck` field filters spam bots.
- **Instagram** is the `IG` constant.

## 4. Design rules

- Palette: CSS variables in `:root`: background `--bg #DDD6D2`, cards `--card #F2EEEA`, text `--ink #2A2A2A`, accent `--rose #885949`. Font: Inter (light weights).
- Headings, navigation and labels are written in lowercase by design. Body copy, including bios, uses normal capitalization.
- Team bios are written in the first person, warm and direct. Keep each bio to a few short paragraphs.
- Photos: compress to under ~300 KB. Team photos are portrait 4:5.
- Every image needs a meaningful `alt` text.

## 5. Hosting and domain

| Piece | Where |
|---|---|
| Code and hosting | GitHub, repo `aokas0/thenelipotproject`, served by GitHub Pages from `main` |
| Domain | `thenelipotproject.com`, registered at Squarespace Domains |
| Email | Google Workspace. **The DNS records for email are never touched.** |

The DNS records and steps are in [DEPLOY.md](DEPLOY.md).

## 6. Decisions

| Decision | Why |
|---|---|
| Static single file, no framework | Small site. Nothing to build, update or patch, and anyone can edit it |
| GitHub Pages instead of Netlify | Free with no "Powered by" badge (Netlify's free plan forces one). Works with A records at Squarespace, so the nameservers and email stay as they are |
| Not Cloudflare Pages | Using the apex domain there requires moving the nameservers, which puts email at risk |
| Not Vercel | The free plan doesn't allow commercial use |
| Web3Forms for the contact form | A static site can't send email. Web3Forms is free, needs no account beyond Jordan's email, and filters spam. `mailto:` alone failed for visitors with no email app set up |

## 7. Possible next steps

- Privacy-friendly analytics, if the team wants visitor numbers.
- Google Search Console verification, so Google shows the favicon and description (see DEPLOY.md).
