# Handoff for Jordan's Claude: The Nelipot Project website

Hi Claude. Jordan will ask you to make changes to her agency's website, mostly design and copy. **You don't deploy.** You prepare the files, and Anderson's Claude Code reviews and publishes them. Please read this whole file before changing anything.

## 1. Start from the live version, not an old draft

The site has changed since the first design draft (the zip / claude.ai artifact). **Always start from the current file in the repo:**

- Current `index.html`: https://raw.githubusercontent.com/aokas0/thenelipotproject/main/index.html
- Repo (browse files, images, docs): https://github.com/aokas0/thenelipotproject
- Live site: https://thenelipotproject.com
- How it is built: [BLUEPRINT.md](https://github.com/aokas0/thenelipotproject/blob/main/BLUEPRINT.md)

If Jordan pastes or uploads an older version, ask her to use the link above instead, or the live changes below will be lost.

## 2. What changed since the original draft

| Change | What it means for you |
|---|---|
| **Real pages instead of `#hash` views.** Each section has its own URL (`/about/`, `/services/`, `/case-studies/`, `/katjes-usa/`, `/royal-codes/`, `/charlton/`, `/contact/`). | Internal links are written `href="about/"`, `href="./"` (home), `href="contact/"`. **Don't** go back to `href="#about"`. |
| `<base href="/">` in `<head>` | It makes `img/…` paths work on every page. Keep it exactly like this. |
| `PAGES` object in the script: a title and description per page | Edit it to change a page's Google title or description. A new section needs an entry here. |
| The contact form sends through **Web3Forms** (to jordan@), with a `mailto:` fallback and a hidden `botcheck` field | Restyle the form freely, but keep the field `id`s (`n`, `e`, `c`, `m`, `need`, `bot`, `sent`), the form `id="f"` and the submit handler. |
| SEO tags in `<head>`: canonical, `og:*`, JSON-LD Organization | Leave them alone. Anderson's build script fills them in per page. |
| Anderson's bio rewritten, and Jordan's bio now properly capitalized | Both are in the `team` array. |
| Hosting moved to GitHub Pages, no Netlify | Nothing to do on your side. |

## 3. Rules so the change can ship

1. **One file.** The site is a single `index.html` (HTML, CSS in `<style>`, JS in `<script>`). Don't split it, don't add frameworks or build tools, and don't add external scripts. The only external resource is the Google Fonts Inter link.
2. **Content lives in JS arrays** near the bottom of the script: `pages` (nav), `logos`, `svc`, `expertise`, `results`, `stats`, `Q` (testimonials), `team`, `cases`, `minis`, `steps`, `tl`, `content`, `paid`, `where`, `why`, `needs`, `pills`. To change copy, edit the array and not the generated HTML.
3. **Design tokens** are CSS variables in `:root` (`--bg`, `--card`, `--ink`, `--rose` …). Change colors there, not scattered through the file.
4. **Style:** headings, nav and labels are lowercase by design. Body copy, including bios, uses normal capitalization.
5. **Don't touch** the `<base>` tag, the `route()` function, the click/`popstate` handlers, the form submit handler, the Web3Forms key, or the SEO tags in `<head>`, unless Jordan's request is about exactly that. In that case, say so clearly in the change notes.
6. **Images:** `img/<folder>/<name>.jpg|png`, lowercase, no spaces. Compress to under ~300 KB. Team photos are portrait 4:5 in `img/t/`, named after the `team` id. Every `<img>` needs meaningful `alt` text.
7. **Accessibility:** keep text contrast readable, keep the focus styles, and give buttons and links clear labels.
8. **Mobile:** check the change at phone width (~375 px) as well as desktop.

### Previewing in a claude.ai artifact

Images load from the site root, so they don't show in an artifact preview. For the preview only, you may change `<base href="/">` to `<base href="https://thenelipotproject.com/">` so the images load from the live site. The nav may not switch sections inside the preview. That's expected. **Change it back to `<base href="/">` before you deliver.**

## 4. How to deliver the change to Anderson

Give Jordan these three things to send to Anderson:

1. **The complete updated `index.html`** as one downloadable file. Not a snippet, not a diff, not "replace this part with…".
2. **Any new or replaced images**, each with the exact path it goes to (for example `img/t/jordan.jpg`, replacing the current one). If an image is no longer used, say which.
3. **A short change list** in this form:

```
## Change request: <short title>
Requested by: Jordan, <date>

What changed:
- <section/page>: <what and why>
- ...

Files:
- index.html (full file attached)
- img/... (new / replaces / delete)

Touched protected areas? no / yes: <which and why>
Check on: <pages to look at, e.g. /about/ on mobile>
```

Anderson's Claude Code then compares the file with the live version, checks the protected areas, runs `node build-pages.js` (which regenerates the per-page copies and the sitemap), previews it and deploys. If something conflicts with a newer live version, Anderson's side merges it or asks.

## 5. Good to know

- The live site updates about a minute after Anderson deploys. Jordan may need `Ctrl+F5` or an incognito window to see it.
- Google titles and descriptions per page: the `PAGES` object (keep titles under ~60 characters and descriptions under ~155).
- Google Business Profile, Search Console and Web3Forms live in Jordan's Google account and aren't part of the website files.
