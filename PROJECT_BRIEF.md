PROJECT_NAME: nemo-pool-service
REPO_NAME: nemo-pool-service-site
CLIENT_NAME: Nemo Pool Services
CLIENT_TYPE: Residential & Commercial Pool Cleaning, Chemical Balancing & Maintenance
CLIENT_CITY: Bradenton & Fort Myers, FL (Manatee, Sarasota, Lee & Collier Counties)
CLIENT_URL: https://nemopoolservices.com/
LEGACY_URL: https://nemopoolservice.com/
CLIENT_EMAIL: sales@nemopoolservices.com
SECONDARY_EMAIL: swfl@nemopoolservices.com
LANGUAGE: English

BUSINESS_DETAILS:
- Experience & Trust: 7+ years of experience, Licensed and Insured, family-owned values, constant customer communication, competitive pricing.
- Two Regional Branches:
  1. Manatee & Sarasota County Branch: 5632 25th Street Circle East, Bradenton, FL 34203 | Phone/WhatsApp: (941) 324-1491 | Email: sales@nemopoolservices.com
  2. Lee & Collier County Branch: 18291 Useppa Rd, Fort Myers, FL 33967 | Phone/WhatsApp: (239) 910-1818 | Email: swfl@nemopoolservices.com
- Service Areas: Bradenton, Sarasota, Palmetto, Fort Myers, San Carlos Park, Bonita Springs, Cape Coral, Estero, Lehigh Acres, Naples, FL.
- Hours: Daily 6:00 AM – 9:00 PM.
- Core Services: Weekly Pool Cleaning & Maintenance, Complete Chemical Analysis & Balancing, Filter & Basket Cleaning, Pool Brushing/Netting/Vacuuming & Tile Cleaning, Salt Cell Acid Washing, Equipment Inspections & Timer Adjustments.

GOALS:
- Update the existing prototype in-place using real brand assets/logo from https://nemopoolservices.com/ and updated branch details (Bradenton/Sarasota & Fort Myers/Naples).
- Keep the existing modern layout/CSS intact to save tokens; update `public/data/content.json` and the WhatsApp/Contact form in `public/index.html` so visitors select their branch (Manatee/Sarasota -> `19413241491` or Lee/Collier -> `12399101818`).
- Redeploy strictly to Cloudflare Pages (`https://nemo-pool-service.pages.dev`), create Gmail draft for `sales@nemopoolservices.com`, log in `clients-outreach.csv`, and notify via Telegram + launch bridge.
