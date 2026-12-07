# CLIENT_RESEARCH.md — Nemo Pool Service

**Project:** nemo-pool-service
**Client:** Nemo Pool Service
**Type:** Residential swimming pool cleaning & maintenance
**City:** Port St. Lucie, FL
**Website:** https://nemopoolservice.com/
**Language:** English
**Research date:** December 7, 2026

---

## 1. Brand Snapshot

| Field | Found value |
|---|---|
| Business name | Nemo Pool Service |
| Tagline / position | Family owned and operated; "Golden Rule" based company; Customer Satisfaction Guaranteed |
| Phone | (772) 579-1188 — `tel:+17725791188` / `https://wa.me/17725791188` |
| Address | 977 SW Aviation Ave, Port St. Lucie, FL 34953, United States |
| Email | **None published** — no `mailto:` or email address in page HTML, metadata, links or footer. Contact is via phone and the GoDaddy contact form. |
| Social profiles | No social links on the website. A Google Business Profile listing exists ("Nemo Pool Service, 977 SW Aviation Ave"). No Facebook link published. |
| Site platform | GoDaddy Website Builder 8.0 (GoCentral), copyright 2018 |
| Hours (website) | Mon–Fri 9:00 AM–6:00 PM · Sat by appointment · Sun closed |
| Hours (Google listing) | Daily 8:00 AM–6:00 PM |
| Service area | Port St. Lucie and surrounding St. Lucie County |

**Email handling:** Because no direct address was discoverable, the Gmail webhook step is intentionally skipped and the outreach copy is saved in `OUTREACH_MESSAGE.md` for the website contact form.

---

## 2. Brand Colors & Typography

Colors sampled from the real logo (`nemo-logo.jpg`):

| Role | Hex | Notes |
|---|---|---|
| Primary teal | `#0B8FA8` | Logo banner, primary brand color |
| Deep teal / ink | `#08343E` / `#04333E` | Dark sections, headings |
| Clownfish orange | `#F4791F` | Logo mark accent; used for primary CTAs |
| Aqua tint | `#E7F4F7` | Soft icon backgrounds and highlights |
| Sand / off-white | `#F3F9FA` | Alternate section background |
| Text soft | `#395B64` | Body copy |

**Typography:** Original site used *Special Elite* (typewriter) + *Open Sans* — a dated, low-legibility combination. The prototype upgrades to **Plus Jakarta Sans** (400–800) for a clean, trustworthy, modern feel while keeping the friendly personality of the brand.

---

## 3. Extracted Copy Summary

Authentic wording reused (lightly edited for clarity) from the live site:

- "Dependable Pool Cleaning Experts" — about heading.
- "We are a family owned and operated business who takes pride in offering exceptional service in every way. Our ethical and dependable approach brings you the most value for all your pool service needs."
- "…keep your pool crystal clear and chemically balanced for your family to enjoy year round."
- "We will go above and beyond to earn your ongoing business and complete satisfaction. Any concerns will be addressed with prompt and thorough attention to make it right. We are a 'Golden Rule' based company…"
- "Each pool we service is a reflection on us and referrals are appreciated."
- Full service checklist (chemical analysis; pH/alkalinity/calcium hardness/stabilizer/salt/chlorine; filter, pump basket, skimmer basket; net; brush; waterline tiles; vacuum; check equipment; acid wash salt cells; lubricate O-rings; adjust pump timers; algaecides).

All copy is stored in `public/data/content.json`.

---

## 4. Asset Table

Every image used by the prototype is listed below and tagged.

| File | Tag | What it is | Source URL |
|---|---|---|---|
| `public/images/client/nemo-logo.jpg` | **[REAL]** | Authentic Nemo Pool Service logo (clownfish + teal banner + phone) | `https://img1.wsimg.com/isteam/ip/40fd9453-5865-4131-b8db-714948077ec3/logo/6bb3a05b-d2b9-4b59-85f3-bb5cd89bc7c2.jpg/:/rs=h:300/qt=q:95` |
| `public/images/client/nemo-logo-mark.jpg` | **[REAL]** | Crop of the authentic logo mark (clownfish) for the site header | Derived from the logo above |
| `public/images/stock/pool-hero.jpg` | **[GENERIC_STOCK]** | Sparkling resort pool with palms — hero image | `https://img1.wsimg.com/isteam/stock/100657` (GoDaddy stock photo used on the client's own site) |
| `public/images/stock/pool-1.jpg` | **[GENERIC_STOCK]** | Technician vacuuming a tiled pool | `https://img1.wsimg.com/isteam/stock/18145` (GoDaddy stock photo used on the client's site) |
| `public/images/stock/pool-2.jpg` | **[GENERIC_STOCK]** | Pool vacuum head on blue mosaic tile | `https://img1.wsimg.com/isteam/stock/8qJAoae` (GoDaddy stock photo used on the client's site) |
| `public/images/stock/pool-3.jpg` | **[GENERIC_STOCK]** | Hand testing pool water chemistry | `https://img1.wsimg.com/isteam/stock/Q3Kdgrb` (GoDaddy stock photo used on the client's site) |

**Notes on authenticity:**
- The site does not contain the `image26` / `image27` / `image28` assets referenced in the brief, nor any genuine crew, facility or project photography. Its only real brand asset is the logo.
- All photographic assets on the live site are GoDaddy stock library images; they are therefore tagged `[GENERIC_STOCK]` rather than `[REAL]`, even though they are served from the client's domain.
- No stock imagery from third parties was added; the prototype reuses the pool photography already published on the client's site, with an on-page caption disclosing that photos illustrate the standard of care.
- The real logo is never replaced by a stock mark; both header and footer use the authentic logo files.

---

## 5. Design & Conversion Improvements

1. **2018 → 2026:** replaced the typewriter font and text wall with a modern type system, generous spacing and scannable cards.
2. **Mobile-first:** sticky tap-to-call/WhatsApp bar, stacked layout, large touch targets.
3. **Trust first:** family-owned, Golden Rule and Satisfaction Guarantee surfaced in the hero, trust strip and about section.
4. **11-point checklist** reorganized into 4 visual categories (Chemistry, Cleaning, Filtration, Salt & Algae).
5. **Frictionless request flow:** service picker + name/phone/neighborhood/notes → one-tap pre-filled WhatsApp message, with call fallback.
6. **Local SEO:** LocalBusiness JSON-LD with address, phone, hours and area served; descriptive meta/OG tags; `robots.txt` + `sitemap.xml`.
7. **No admin panel** created — deferred to the `/add-admin` step per the workflow.
