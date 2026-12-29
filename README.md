# PhoneID Workbench

Offline-ready Progressive Web App (PWA) for mobile service technicians — identify phones fast, compare 6-side port & button layouts for pouches/cases, and find compatible screen guards.

## Included Coverage
- **218 Hand-Verified 6-Side Blueprint Phones (2018–2026)** across Redmi, POCO, Xiaomi, Samsung, Vivo, Oppo, Realme & Apple (with exact port positions: 3.5mm jack, IR blaster, USB/Lightning, SIM tray, Power/Volume sides & 26 verified shared-glass twin pairs)
- **4,502 Deduplicated Offline Open DB Phones (43 Global Brands, ~2,455 with exact H×W mm dimensions)** bundled in `data/catalog.json` (~710 KB, cached offline by `sw.js`)
- **Live World DB Tab (`267 Brands / 97,881 Variants`)**: query any obscure brand directly in the browser from TechAPI and tap **+ Save to Shop** to keep it permanently offline in IndexedDB
- **100% Free Visual ID & Photo Comparator** (no API key): take/upload a photo to compare side-by-side and filter by rear camera layout, front cutout, fingerprint location, display curve, USB port, 3.5mm jack, IR blaster, and processor
- **Screen Guard Compatibility Finder**: matches by exact `H × W mm` dimensions, tolerance slider, display curve, and cutout type across all exact-mm models from every brand
- **6-Side Camera/Photo Upload Slots**, **Shop Notes**, **Add / Edit Custom Phones**, and **JSON Backup / Restore**

## Install on Phone (PWA)
Open https://freemind008.github.io/phone-id-workbench/ in Chrome (Android) or Safari (iOS) and tap **Add to Home Screen**.

## Data Attribution & License
- Additional smartphone specifications in `data/catalog.json` and the live World DB tab come from [TechAPI](https://github.com/GetTechAPI/TechAPI) under **CC-BY-SA 4.0**.
- GSMArena is not scraped; each phone card includes an outbound search link to GSMArena for full manual reference.
