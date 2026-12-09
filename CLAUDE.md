# FMP website — CLAUDE.md

Source of truth for this repo. Read it at the start of every chat. Update it in the same pull request whenever a fact here changes.

Last verified: 2026-12-09 against `main` at commit `c3b0cb9` and the live site.

**This repo is PUBLIC.** Anything committed here, including this file, can be read by anyone. Never commit passwords, account logins, internal notes about people, customers or security, or anything not meant for the public. Internal facts live in the Claude Team project files, not here.

## 1. What this is

- Marketing website for Final Mile Providers LLC (FMP). Static site built with Astro 4 (4.16.x, pinned in `package-lock.json`). No server, no database, no CMS, no login.
- Live: https://finalmileproviders.com. Netlify address: https://finalmileproviders.netlify.app
- Six pages: Home, Who we are, Why FMP, Clients, Contact, Privacy.
- It replaced the old Wix site. Wix is no longer part of this site.

## 2. Hosting, domain, accounts

| Thing | Where |
|---|---|
| Code | GitHub `Final-Mile-Providers/fmp-website`, branch `main`, public |
| Hosting | Netlify free tier, site `finalmileproviders`, builds from GitHub |
| Build | `npm run build`, publish `dist`, Node 20 (see `netlify.toml`) |
| Domain | finalmileproviders.com, registered at GoDaddy |
| DNS | GoDaddy (nameservers `ns43`/`ns44.domaincontrol.com`). Nameservers stay at GoDaddy |
| Contact form | Web3Forms free plan (250 submissions a month) |
| Company email | Microsoft 365 on the same domain |

All accounts are company accounts. Which login owns each one is recorded in the Team project files. The repo is public on purpose: Netlify's free tier does not auto-deploy a private organization repo. Do not make it private without Roberto's OK.

## 3. DNS (never touch without Roberto's OK)

Only two records belong to the website: `A @` and `CNAME www`, both pointing at Netlify. Every other record (MX, TXT/SPF/DKIM/DMARC, autodiscover, enterpriseregistration, enterpriseenrollment, SRV) runs Microsoft 365 email and Teams. Editing any of them breaks company email. Never make Netlify the DNS provider.

## 4. Repo layout

```
src/data/site.js          central content: contact info, nav, brands (client logos), form key
src/layouts/Base.astro    page shell: head, fonts, favicon, Header, Footer
src/components/           Header.astro, Footer.astro, LogoMarquee.astro
src/pages/                index, who-we-are, why-fmp, clients, contact, privacy (.astro)
src/styles/global.css     all styling and brand colors
public/img/               photos and site logos, served at /img/<name>
public/img/logos/         client logos used by the brands list
astro.config.mjs, netlify.toml, package.json, package-lock.json
```

`astro.config.mjs` sets `site` to `https://www.finalmileproviders.com`. `netlify.toml` also sets security headers and long caching for `/img/*`.

`dist/` and `node_modules/` are not committed. Netlify builds `dist/`.

Commands: `npm install`, `npm run dev` (http://localhost:4321), `npm run build`.

## 5. How every change is made

1. Restate the request in one line and list the files you will change.
2. Create a branch. Never commit to `main`: a push to `main` publishes to the live site immediately.
3. Make the change, matching the existing design (section 7).
4. Run `npm run build` and fix any error.
5. Open a pull request. Give Roberto the Netlify deploy-preview link and a 3-line summary.
6. Merge only when Roberto or Santiago says "publish". Then confirm the change shows on https://finalmileproviders.com (hard refresh).

Roberto's approval is required, stated as the exact change, before touching:
- client names or logos (they are customer claims and must be accurate)
- anything on the Privacy page
- the contact form recipient or the Web3Forms setup
- DNS, domain, Netlify settings, repo visibility, billing, account ownership

## 6. Recipes

**Change contact details, nav or social links**: edit `src/data/site.js`. Header and footer read the `nav` array from there. Two links are hard-coded instead: the "Get a quote" button in `Header.astro` and the "Privacy Policy" link in `Footer.astro`.

**Add a page**
1. Create `src/pages/<name>.astro`. Copy the structure of `why-fmp.astro`: import `Base` and wrap the content in `<Base title="Page name | Final Mile Providers LLC" description="...">`.
2. Add `{ label, href }` to the `nav` array in `src/data/site.js` if it should appear in the header and footer. "Get a quote" is not in that array; it is hard-coded in `Header.astro` after the nav links and stays last.
3. Reuse classes from `global.css`. Add CSS only if nothing existing fits.
4. Pass a page-specific `description`. Today no page passes one, so all six share the default description in `Base.astro`.
5. There is no sitemap.xml, robots.txt or 404 page today. If one is added, note it here.

**Add or remove a client logo** (needs Roberto's approval): put the file in `public/img/logos/`, then edit the `brands` array in `site.js` using the existing shape `{ name: "...", file: "..." }`. That array feeds both the home banner and the Clients page. A missing comma there is the usual cause of a failed build. Customer-facing copy says "AJ Madison", never "AJM".

**Images**: lowercase, hyphenated, no spaces or parentheses. Netlify is case-sensitive; a name that works on Windows can 404 live. Compress to WebP, target under 200 KB. Site images go in `public/img/`, client logos in `public/img/logos/`.

**Contact form** (`src/pages/contact.astro`)
- Submits with JavaScript `fetch` (the script calls `preventDefault`) so the visitor stays on the site. The `<form>` tag still carries `action`/`method` as a no-JavaScript fallback. Do not turn it back into a plain HTML POST: that sends visitors to `api.web3forms.com`, which some security tools flag as phishing.
- Keep the hidden `botcheck` field (spam protection). The hidden `subject` field overrides the subject set in the Web3Forms dashboard.
- The Web3Forms access key in `site.js` is a public form identifier, not a password. Leave it in `site.js`; do not copy it into chat or other files.
- After any change to the contact page, submit one real test and confirm the email arrives. A page that loads is not proof the form works.

## 7. Brand

- Colors (CSS variables in `global.css`): navy `#0B1E3B`, navy2 `#10294d`, blue `#1B4D9B`, blue-br `#2E6BD4`, red `#C8102E`, steel `#7C8695`, steel-light `#AEB6C2`, ink `#152238`, paper `#F4F6FA`, line `#e5e9f0`.
- Fonts: Archivo (display), Inter (body), from Google Fonts (loaded in `Base.astro`).
- Favicon: a single PNG, `/img/logo-shield.png`.
- Tagline: "Delivering excellence, every mile."
- CSS note: nav link color (`.menu a`) outranks button classes; the header button needs the scoped override already in `global.css`.

## 8. Known gaps in the repo (as of 2026-12-09)

| Item | Detail |
|---|---|
| Unused files | `public/img/`: Experienced-leadership.webp, Talent-focus.webp, warehouse.jpg, who-we-are-team.webp, who-we-are-team-sm.webp. `public/img/logos/`: aj-madison.png, aj-madison-gray.png, aj-madison-gray.webp (the site uses aj-madison.webp), plus logos of brands commented out in `site.js`: arhaus.png, best-buy.png, crate-barrel.png, williams-sonoma.png |
| Not built yet | 404 page, sitemap.xml, robots.txt, full favicon set, analytics, chat widget |
| Privacy page | Carries a visible "general template" note. Any edit needs Roberto's approval |
| Team photo | `width`/`height` are missing on the Who-we-are team image (`/img/who-we-are-team.jpg`); restoring them with `width:100%; height:auto` would stop layout shift |

## 9. People

- Approves changes: Roberto Pazmino.
- Owns websites and apps: Santiago Ramirez. Spanish is fine with Santiago.
