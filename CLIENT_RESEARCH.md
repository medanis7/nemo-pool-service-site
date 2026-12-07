# CLIENT_RESEARCH.md — Nemo Pool Services

**Project:** nemo-pool-service
**Client:** Nemo Pool Services
**Type:** Residential & commercial pool cleaning, chemical balancing & maintenance
**City:** Bradenton & Fort Myers, FL (Manatee, Sarasota, Lee & Collier Counties)
**Website:** https://nemopoolservices.com/
**Legacy site:** https://nemopoolservice.com/ (Port St. Lucie, FL)
**Language:** English
**Research date:** December 7, 2026

---

## 1. Brand Snapshot

| Field | Found value |
|---|---|
| Business name | Nemo Pool Services |
| Tagline / position | Expert pool care; family-owned, 7+ years of experience, Licensed & Insured, competitive pricing, constant customer communication |
| Phone — Manatee & Sarasota | (941) 324-1491 — `tel:+19413241491` / `https://wa.me/19413241491` |
| Phone — Lee & Collier | (239) 910-1818 — `tel:+12399101818` / `https://wa.me/12399101818` |
| Address — Bradenton | 5632 25th Street Circle East, Bradenton, FL 34203 |
| Address — Fort Myers | 18291 Useppa Rd, Fort Myers, FL 33967 |
| Email — Manatee & Sarasota | `sales@nemopoolservices.com` |
| Email — Lee & Collier | `swfl@nemopoolservices.com` |
| Social profiles | No social links published on the site. "Message us on WhatsApp" links point to both branch numbers. |
| Site platform | GoDaddy Website Builder 8.0 (Starfield Technologies); copyright 2025 |
| Hours | Open daily 6:00 AM – 9:00 PM |
| Service area | Bradenton, Sarasota, Palmetto, Fort Myers, San Carlos Park, Bonita Springs, Cape Coral, Estero, Lehigh Acres, Naples, FL |
| Trust markers | "Licensed and Insured", "7+ years of experience", Customer Satisfaction Guaranteed |

**Email handling:** Two real addresses were discovered in the site footer, so the Gmail draft is addressed to `sales@nemopoolservices.com` (primary branch).

**Legacy domain:** `nemopoolservice.com` is the older Port St. Lucie / Treasure Coast site (977 SW Aviation Ave, (772) 579-1188) — still live. The prototype unifies both SWFL branches under the current brand `nemopoolservices.com`.

---

## 2. Brand Colors & Typography

Colors sampled from the real fish logo and current site:

| Role | Hex | Notes |
|---|---|---|
| Clownfish orange | `#F4791F` / `#F26522` | Logo body; used for primary CTAs |
| Deep ink / charcoal | `#08343E` / `#0B2B33` | Logo outline, dark sections, headings |
| Primary teal | `#0B8FA8` | Site accents, links |
| Deep teal | `#04333E` | Dark panels, header/footer |
| Aqua tint | `#E7F4F7` | Soft icon backgrounds and highlights |
| Sand / off-white | `#F3F9FA` | Alternate section background |
| Text soft | `#395B64` | Body copy |

**Typography:** The live site uses *Fjalla One* (headings) + *Source Sans Pro* (body). The prototype keeps **Plus Jakarta Sans** (400–800) for a clean, trustworthy, modern feel while retaining the friendly, family-owned personality of the brand.

---

## 3. Extracted Copy Summary

Authentic wording reused (lightly edited for clarity) from the live site:

- "Expert Pool Care Services" — document title / hero.
- "At Nemo Pool Services, we have more than 7 years of experience in the pool cleaning industry. Our team of experts has the knowledge and skills to handle any pool cleaning job, no matter how big or small."
- "We also offer flexible scheduling to fit your needs."
- "We believe that high-quality pool cleaning services should be affordable for everyone. That's why we offer competitive pricing and will work with you to find a plan that fits your budget."
- "We stay in constant communication with our customers until the job is done."
- "Making a Splash: Our Stunning Pool Cleaning Results" — video section.
- Contact block: both branch addresses, both phones ("(941) 324 1491 – Manatee and Sarasota County", "(239) 910 1818 – Lee and Collier County"), both emails, "Hours: Open today 06:00 am – 09:00 pm", "Licensed and Insured".
- Full service list: chemical balancing; pH/alkalinity/calcium hardness/stabilizer/salt/chlorine; filter, pump basket, skimmer basket; net; brush; waterline tiles; vacuum; equipment check; acid wash salt cells; lubricate O-rings; adjust pump timers; algaecides.

All copy is stored in `public/data/content.json`.

---

## 4. Asset Table

Every image used by the prototype is listed below and tagged.

| File | Tag | What it is | Source URL |
|---|---|---|---|
| `public/images/client/nemo-logo-mark.png` | **[REAL]** | Authentic Nemo Pool Services clownfish logo, cropped to remove the clipped banner text and served transparent | `https://img1.wsimg.com/isteam/ip/884ff2b2-3d1f-431c-a122-04c17547132b/image.png` |
| `public/images/stock/hero-2025.jpg` | **[GENERIC_STOCK]** | Technician vacuuming a clear pool — hero image | `https://img1.wsimg.com/isteam/stock/71150` (GoDaddy stock photo used on the client's current site) |
| `public/images/stock/service-2025.jpg` | **[GENERIC_STOCK]** | Sparkling resort-style pool with clean decking — about section | `https://img1.wsimg.com/isteam/stock/113347` (GoDaddy stock photo used on the client's site) |
| `public/images/stock/pool-2025-a.jpg` | **[GENERIC_STOCK]** | Pool vacuum hose and brush beside clear water — gallery | `https://img1.wsimg.com/isteam/stock/4977` (GoDaddy stock photo used on the client's site) |
| `public/images/stock/pool-2025-b.jpg` | **[GENERIC_STOCK]** | Swimmer relaxing in an infinity pool — gallery | `https://img1.wsimg.com/isteam/stock/zpW79b0` (GoDaddy stock photo used on the client's site) |

**Notes on authenticity:**
- The only genuine brand asset on the current site is the clownfish logo (`image.png`) plus the favicon. The prototype uses the real fish mark in the header, favicon, footer and JSON-LD logo.
- All photography on the live site is GoDaddy stock imagery, so it is tagged `[GENERIC_STOCK]` even though it is served from the client's domain.
- Legacy Port St. Lucie logo/photos (`nemo-logo.jpg`, `pool-hero.jpg`, `pool-1/2/3.jpg`) were removed from the prototype to avoid mixing the old Treasure Coast brand with the current SWFL identity.
- The real logo is never replaced by a stock mark.
- On-page gallery caption discloses that photos illustrate the standard of care.

---

## 5. Design & Conversion Improvements

1. **2025 brand reset:** current `nemopoolservices.com` identity (fish logo, orange/teal, 7+ years, Licensed & Insured) instead of the 2018 Port St. Lucie site.
2. **Dual-branch architecture:** Bradenton (Manatee/Sarasota) and Fort Myers (Lee/Collier) shown as two distinct locations with their own phone, email, map and WhatsApp.
3. **Region-aware quote form:** visitors choose their region first, then the request is pre-filled and routed to `wa.me/19413241491` or `wa.me/12399101818` automatically.
4. **Mobile-first:** sticky tap-to-call/WhatsApp bar, stacked layout, large touch targets.
5. **Trust first:** 7+ years, Licensed & Insured, family-owned and Satisfaction Guarantee surfaced in the hero and trust strip.
6. **11-point checklist** reorganized into 4 visual categories (Chemistry, Cleaning, Filtration, Salt & Algae).
7. **Local SEO:** LocalBusiness JSON-LD with both departments, addresses, phones, daily 6 AM–9 PM hours and all service cities; descriptive meta/OG tags; `robots.txt` + `sitemap.xml`.
8. **No admin panel** created — deferred per the brief.
