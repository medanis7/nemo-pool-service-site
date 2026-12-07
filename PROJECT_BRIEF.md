PROJECT_NAME: nemo-pool-service
REPO_NAME: nemo-pool-service-site
CLIENT_NAME: Nemo Pool Service
CLIENT_TYPE: Residential Swimming Pool Cleaning & Maintenance
CLIENT_CITY: Port St. Lucie, FL
CLIENT_URL: https://nemopoolservice.com/
SOCIAL_URLS: Google Maps ("Nemo Pool Service 977 SW Aviation Ave Port St. Lucie FL") and any links found on https://nemopoolservice.com/
CLIENT_EMAIL: None published on nemopoolservice.com (no mailto/email in HTML, metadata or footer). Outreach copy saved in OUTREACH_MESSAGE.md for their website contact form.
LANGUAGE: English

BUSINESS_DETAILS:
- Tagline / Values: Family owned and operated "Golden Rule" pool cleaning experts — dependable, ethical service with Customer Satisfaction Guaranteed.
- Current Site Weakness: Built in 2018 on GoDaddy GoCentral Website Builder; dated single-column text-heavy layout, weak mobile conversion flow, and basic contact form.
- Core Checklist Services:
  1. Complete Chemical Analysis & Water Balancing (pH, alkalinity, calcium hardness, stabilizer, salt & chlorine)
  2. Filter, Pump Basket & Skimmer Basket Cleaning
  3. Pool Netting, Interior Brushing, Vacuuming & Waterline Tile Cleaning
  4. Equipment Inspection, O-Ring Lubrication & Pump Timer Adjustment
  5. Salt Cell Acid Washing & Algaecide Treatment
- Address: 977 SW Aviation Ave, Port St. Lucie, FL 34953, United States
- Phone / WhatsApp: +1 772-579-1188 (tel:+17725791188 / https://wa.me/17725791188)
- Hours:
  - Google Maps listing: Daily 8:00 AM – 6:00 PM
  - Website listing: Monday – Friday 9:00 AM – 6:00 PM, Saturday By Appointment, Sunday Closed (present cleanly with note on flexible 7-day / appointment scheduling)

GOALS:
- Modernize https://nemopoolservice.com/ from its dated 2018 GoDaddy template into a crisp, trustworthy, mobile-first website tailored for Port St. Lucie homeowners.
- Extract genuine images/assets from https://nemopoolservice.com/ into `public/images/client/` (`[REAL]`), and supplement only empty visual slots with `[GENERIC_STOCK]` documented in `CLIENT_RESEARCH.md`.
- Organize their detailed 11-point pool service checklist into clean, scannable visual cards/tabs so homeowners immediately see the thoroughness of their weekly care.
- Include an interactive Service & Appointment Request Form where visitors pick their service need (Weekly Full-Service Maintenance, Chemical & Salt Cell Care, Green Pool / Algaecide Treatment, or Equipment Check), enter their address/pool details, and send directly via WhatsApp (`https://wa.me/17725791188?text=...`) alongside one-tap Call (`772-579-1188`).
- STRICTLY deploy to Cloudflare Pages (`*.pages.dev`) — NEVER `*.workers.dev`.
- Do NOT create `public/admin.html` in this initial launch (defer to `/add-admin`).
