# Deploy: The Nelipot Project website

Hosting: **GitHub Pages** (free), repo `aokas0/thenelipotproject`, branch `main`, folder `/`.
Domain: **thenelipotproject.com** at Squarespace Domains. Email: **Google Workspace**.

## 0. The one rule: don't break email

In the DNS settings at Squarespace:
- **Never edit or delete MX records.**
- **Never edit or delete TXT records** for SPF (`v=spf1 …`), DKIM (`google._domainkey`), DMARC (`_dmarc`) or `google-site-verification`.
- **Don't change the nameservers.**

We only change the website records: the `@` A/AAAA records and `www`.
**Take a screenshot of the full DNS list before changing anything.** That is your backup.

## 1. Publish a change

```bash
node build-pages.js
git add -A
git commit -m "Describe the change"
git push
```

`node build-pages.js` regenerates the per-section pages and the sitemap from `index.html`. Skip it and those pages keep the old version. GitHub Pages republishes in about a minute. You can watch it under the repo's **Actions** tab.
To roll back, `git revert <commit>` and push.

## 2. Connect the domain

### 2a. On GitHub
Repo → **Settings → Pages → Custom domain**: `thenelipotproject.com` → Save. This creates the `CNAME` file in the repo.

### 2b. At Squarespace Domains → thenelipotproject.com → DNS

| Type | Host | Value | Action |
|---|---|---|---|
| A | `@` | `185.199.108.153` | Add |
| A | `@` | `185.199.109.153` | Add |
| A | `@` | `185.199.110.153` | Add |
| A | `@` | `185.199.111.153` | Add |
| A | `@` | `216.239.x.x` (old Google site) | **Delete** |
| AAAA | `@` | `2001:4860:…` (old Google site) | **Delete** |
| CNAME | `www` | `aokas0.github.io` | Add, or replace the existing `www` |

If Squarespace shows a "Google Domains defaults" or "Squarespace Defaults" preset with the `216.239…` IPs, delete only that website preset. Leave the Google Workspace preset (MX, SPF, DKIM) alone.

### 2c. Check

```bash
nslookup thenelipotproject.com              # the 4 GitHub IPs 185.199.10x.153
nslookup www.thenelipotproject.com          # aokas0.github.io
nslookup -type=mx thenelipotproject.com     # must STILL show Google (aspmx.l.google.com …)
```

DNS usually switches in minutes to a few hours, and at most 24 hours.

## 3. HTTPS

When DNS resolves, go to repo → **Settings → Pages** and tick **Enforce HTTPS**. GitHub issues the certificate on its own. The checkbox can take up to an hour to become available.

Optional but recommended: **verify the domain** in GitHub (your profile → Settings → Pages → Add a domain). GitHub gives a TXT record `_github-pages-challenge-aokas0`. Add it as a **new** TXT record. It doesn't affect email. This stops anyone else from claiming the domain on GitHub.

## 4. Go-live checklist

- [ ] `https://thenelipotproject.com` loads with the padlock, and `www` redirects to it.
- [ ] The tab title and the cream "n" icon show.
- [ ] Every view works: home, about, services, case studies (Katjes, Royal Codes, Charlton) and contact.
- [ ] Logo and photo strips scroll and swipe on a phone.
- [ ] **Book a call** opens Calendly.
- [ ] The contact form shows "thank you" and the inquiry arrives at jordan@thenelipotproject.com.
- [ ] Instagram and LinkedIn links open the right profiles.
- [ ] Email still works: send a test to jordan@thenelipotproject.com from another account and reply.

## 5. Google Search (favicon and description)

1. Go to search.google.com/search-console → **Add property → Domain → thenelipotproject.com**.
2. Add the `google-site-verification=…` TXT record as a **new** TXT record.
3. **URL Inspection →** `https://thenelipotproject.com/` **→ Request indexing.** Google updates the result in days to weeks.

## 6. History

The site was first published on Netlify. It moved to GitHub Pages on 2026-12-14 because Netlify's free plan forces a "Powered by Netlify" badge, and the Netlify project was deleted the same day.
