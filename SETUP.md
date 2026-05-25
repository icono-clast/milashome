# Mila's Home — Site Setup & Iteration Guide

## Current Status — 2026-05-25

| Item | Status |
|---|---|
| Site built (HTML/CSS/JS) | ✅ Done |
| Git repo created | ✅ github.com/icono-clast/milashome |
| Cloudflare Pages deployed | ✅ Live on `*.pages.dev` |
| Git → Cloudflare auto-deploy | ⚠️ Needs GitHub reconnect in Pages settings |
| Custom domain milashome.com | 🔄 In progress — nameservers already on Cloudflare |
| Logo added | ❌ Needed — drop in `public/images/logo.png` |
| Hero image | ❌ Needed — drop in `public/images/hero.jpg` |
| About image | ❌ Needed — drop in `public/images/about.jpg` |
| Contact form backend | ❌ Not yet — recommend Cloudflare Worker + Resend |
| Google Search Console | ❌ After domain is live |
| Google Business Profile | ❌ After domain is live |

---

## Project Overview

| Field | Value |
|---|---|
| Business | Mila's Home — Personal Organizing |
| Domain | milashome.com |
| Hosting | Cloudflare Pages |
| DNS | Nameservers already on Cloudflare ✅ |
| Service area | Hudson Valley — Columbia, Greene, Dutchess counties; ~1 hr from Hudson, NY |
| Primary goal | Lead generation (free consultation bookings) |
| SEO strategy | Organic only (no paid search) |

---

## Repository

- **Local path:** `~/Documents/GitHub/milashome`
- **Remote:** To be created — recommend GitHub repo named `milashome`
- **Branch strategy:** `main` → auto-deploys to Cloudflare Pages

---

## Cloudflare Pages Setup

### Initial Deployment Steps

1. Push repo to GitHub
2. Log into [Cloudflare Dashboard](https://dash.cloudflare.com)
3. **Pages → Create a project → Connect to Git**
4. Select the `milashome` repo
5. Build settings:
   - **Framework preset:** None (static HTML)
   - **Build command:** *(leave blank)*
   - **Build output directory:** `public`
6. Deploy — Cloudflare will give you a `*.pages.dev` preview URL

### Custom Domain

1. In Cloudflare Pages project → **Custom domains → Set up a custom domain**
2. Enter `milashome.com`
3. **DNS cutover from WPEngine:**
   - Update nameservers at your domain registrar to Cloudflare's nameservers, OR
   - Add a CNAME record pointing `milashome.com` → `<project>.pages.dev`
   - Also add `www` CNAME → `<project>.pages.dev`
4. Cloudflare Pages handles SSL automatically

---

## File Structure

```
milashome/
├── public/
│   ├── index.html          ← Main page
│   ├── css/
│   │   └── styles.css      ← All styles
│   ├── js/
│   │   └── main.js         ← Nav, form, utilities
│   └── images/
│       ├── logo.png        ← ⚠️ ADD THIS — the Mila's Home logo
│       ├── hero.jpg        ← ⚠️ ADD THIS — hero section image
│       └── about.jpg       ← ⚠️ ADD THIS — about section portrait
├── .gitignore
├── wrangler.toml           ← Cloudflare config (optional)
└── SETUP.md                ← This file
```

---

## Images Needed

### Logo
- **File:** `public/images/logo.png`
- The logo PNG (attached at project start) — export at 2x for retina
- Recommend also having an SVG version for crispness at all sizes

### Hero Image (`public/images/hero.jpg`)
- A beautiful, calm, organized interior space
- Ideally: kitchen, living room, or bedroom — light and airy
- Dimensions: at least 1600×1200px
- Stock sources: [Unsplash](https://unsplash.com), [Pexels](https://pexels.com)
- Search terms: "organized home interior", "minimalist living room", "tidy kitchen shelves"

### About Image (`public/images/about.jpg`)
- Photo of Mila, OR a warm lifestyle image (hands organizing a shelf, etc.)
- Dimensions: portrait orientation, at least 800×1000px
- If no headshot yet: use a styled lifestyle image until one is ready

---

## Design System

### Colors

| Name | Hex | Usage |
|---|---|---|
| Navy | `#1E3060` | Headings, buttons, nav, footer |
| Navy Dark | `#152248` | Button hover, footer bg |
| Steel Blue | `#6B9EC8` | Accents, icons, eyebrows |
| Blue Light | `#A8C8E8` | Subtle text on dark bg |
| Blue Pale | `#EAF2FA` | Section backgrounds, placeholders |
| Off White | `#F8F9FB` | Alternating section bg |

### Typography

| Role | Font | Weight |
|---|---|---|
| Headings | Playfair Display (serif) | 700 |
| Subheadings | Playfair Display | 600 |
| Body / UI | Inter (sans-serif) | 400/500/600 |

### Breakpoints
- **Desktop:** > 900px (2-column layouts)
- **Tablet:** 641–900px (stacked sections)
- **Mobile:** ≤ 640px (single column, hamburger nav)

---

## Page Sections (in order)

1. **Nav** — sticky, logo + links + CTA button
2. **Hero** — headline, subhead, two CTAs, hero image
3. **Trust bar** — county/service area callouts
4. **Services** — 6 service cards (3-column grid)
5. **How It Works** — 4 steps with arrows
6. **About** — two-column with image + copy
7. **Service Area** — 4 area cards (Columbia, Greene primary; Dutchess, Albany secondary)
8. **SEO copy block** — keyword-rich prose paragraph
9. **Contact** — form (Netlify-compatible) + contact details
10. **Footer** — logo, nav links, copyright

---

## Contact Form

The form uses Netlify form detection attributes (`data-netlify="true"`). If hosting on Cloudflare Pages (not Netlify), you have two options:

### Option A — Cloudflare Workers (recommended)
Create a small Worker to receive POST submissions and send email via:
- **Resend** (resend.com) — simple, generous free tier
- **Mailchannels** — free for Cloudflare Workers

### Option B — Third-party embed
Replace the form with an embed from:
- **Tally** (tally.so) — free, clean, embeds easily
- **Jotform** — more features, has a free tier

### Option C — Mailto fallback (simplest)
Change form action to `mailto:hello@milashome.com` — no backend needed, but less user-friendly.

> **Recommended:** Implement a Cloudflare Worker + Resend for a clean, first-party solution.

---

## SEO Checklist

- [x] Title tag with location + service keywords
- [x] Meta description with service area
- [x] Meta keywords
- [x] Canonical URL
- [x] Open Graph tags
- [x] H1 on hero
- [x] Logical H2/H3 hierarchy
- [x] County/city names in body copy and headings
- [x] SEO prose block with natural keyword usage
- [ ] Add `robots.txt`
- [ ] Add `sitemap.xml`
- [ ] Add Google Search Console verification meta tag
- [ ] Set up Google Business Profile (search "Google Business Profile")
- [ ] Add structured data / LocalBusiness schema (JSON-LD)
- [ ] Get listed on Yelp, Thumbtack, Houzz, NAPO directory

---

## Target Keywords

### Primary
- `personal organizer Hudson Valley`
- `home organizer Columbia County NY`
- `professional organizer Hudson NY`

### Secondary
- `home organizer Greene County NY`
- `professional organizer Dutchess County`
- `decluttering services Hudson Valley`
- `home organization near me Hudson NY`
- `personal organizer Catskill NY`
- `home organizer Rhinebeck NY`

---

## Future Improvements (Backlog)

### Near-term
- [ ] Add real photos (hero + about) once sourced
- [ ] Wire up contact form with Cloudflare Worker + Resend
- [ ] Add `robots.txt` and `sitemap.xml`
- [ ] Add LocalBusiness JSON-LD schema
- [ ] Google Search Console setup
- [ ] Google Analytics (GA4) or privacy-friendly alternative (Plausible)

### Medium-term
- [ ] Add testimonials section (once collected from clients)
- [ ] Add an FAQ section (common questions about professional organizing)
- [ ] Add a gallery page or "before & after" section
- [ ] Consider a simple blog for long-tail SEO (e.g. "How to organize a small Hudson Valley home")

### Long-term
- [ ] Booking integration (Calendly or similar for consultation scheduling)
- [ ] Gift card / package pricing page
- [ ] Email newsletter opt-in

---

## Iteration Workflow

1. Edit files locally in `~/Documents/GitHub/milashome`
2. `git add . && git commit -m "description of change"`
3. `git push origin main`
4. Cloudflare Pages auto-deploys within ~30 seconds
5. Check live site at `milashome.com`

---

## Contacts & Credentials (fill in)

| Service | Login / Note |
|---|---|
| Cloudflare | Account at — |
| Domain registrar | — |
| WPEngine | Current DNS host — redirect when ready |
| Email (hello@milashome.com) | Set up via Cloudflare Email Routing or Google Workspace |
| Google Search Console | Add after launch |
| Google Business Profile | Create at business.google.com |
