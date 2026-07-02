# Claude Design Prompt — "MyDasma" City Guide Mobile App

> Paste everything inside the **PROMPT** block below into Claude (Design / Artifact mode).
> It is written as a single, self-contained brief that will produce a fully-working,
> multi-screen mobile app UI/UX prototype for the City of Dasmariñas, Cavite —
> modeled on the *MyNaga* super-app but with its own butterfly identity and
> green + yellow/gold color scheme.

---

## PROMPT

You are a senior product designer + front-end engineer. Design and build a **fully working, interactive high-fidelity prototype** of a mobile application called **"MyDasma"** — the official city guide and e-government super-app for the **City of Dasmariñas, Cavite, Philippines**.

Model the product on the **MyNaga** app (Naga City's official super-app by EasyBus PH), but give it its own **butterfly-inspired brand identity** and a **green + yellow/gold** color scheme. Dasmariñas is known as the "University Capital of Cavite" and the butterfly (paru-paró) represents transformation, community, and civic pride — make the butterfly the heart of the visual language.

Build this as a **single-page React app** (or an HTML/CSS/JS artifact) that renders inside a **mobile phone frame (390×844, iPhone-style safe areas)**, with working navigation between all screens, tappable buttons, a bottom tab bar, and realistic Dasmariñas placeholder content. Everything must be clickable and navigable — not static mockups. Use Tailwind (or equivalent) and lucide/feather-style icons.

### 1. Brand & Visual System

**Concept:** "A city in transformation." A stylized **butterfly** is the primary logo/mascot — its wings formed from two overlapping leaf/wing shapes (green + gold). Use it in the splash, app icon, empty states, and as a subtle watermark.

**Color palette (define as CSS variables and use consistently):**
- `--primary` Dasma Green `#1E8449` (deep, civic, trustworthy)
- `--primary-dark` `#14532D`
- `--primary-light` `#4CAF50` / mint tint `#E8F5E9`
- `--accent` Gold/Yellow `#F1C40F` (butterfly wing highlight, CTAs, active states)
- `--accent-deep` `#D4A017`
- `--surface` `#FFFFFF`, `--bg` `#F6F8F6`, `--ink` `#1B2A20`, `--muted` `#6B7C70`
- Semantic: success green, warning amber, danger red `#E53935` (for SOS/emergency)
- Butterfly gradient: green→gold diagonal, used sparingly on hero cards and the splash.

**Typography:** Clean, friendly, highly legible sans-serif (e.g. Inter / Plus Jakarta Sans). Large tap targets (min 44px), rounded cards (16–20px radius), soft shadows, generous spacing. Support a light theme primarily; make it feel modern, warm, and trustworthy — a government app people actually enjoy using.

**Motifs:** rounded "butterfly wing" curves on headers, gold micro-accents on active tab/badge, leaf-vein line patterns as subtle backgrounds.

### 2. Screens to design (all must be built and navigable)

**A. Onboarding / Auth**
1. **Splash screen** — butterfly logo animating open, green→gold gradient, "MyDasma — Ang Lungsod sa Iyong Palad" (The City in Your Palm).
2. **Onboarding carousel** (3 slides) — Services, Reports, Emergency — each with butterfly illustration.
3. **Login / Sign-up** — mobile number + OTP flow, "Continue as Guest", social/one-tap option. Show an OTP entry screen.

**B. Home (main dashboard)** — the super-app hub, like MyNaga:
- Top bar: greeting ("Magandang umaga, Juan 👋"), Dasma city seal, notification bell, profile avatar.
- **Emergency / SOS** prominent red button (911 / City Rescue).
- **Quick service grid** (icon tiles): Government Services, Report a Problem, Assistance, Hotlines, News, Tourism, Transport, Business Directory, Health, Jobs, Events, Weather.
- **City announcements carousel** (from the "PIO").
- **Weather + air quality** mini-card for Dasmariñas.
- Horizontal "Nearby" strip (barangay halls, hospitals, malls like SM Dasmariñas / Robinsons).
- Butterfly-branded promo/hero card.

**C. Government Services (e-Gov)** — mirror MyNaga's "Naga Online Services":
- Categories: **Pay Taxes** (RPT, business tax), **Permits & Licenses** (business permit, building permit), **Civil Registry** (birth/marriage/death cert requests), **Barangay Clearance**, **Community Tax (Cedula)**.
- A sample service detail flow: select service → fill form → review → pay → **digital receipt / QR claim stub**.

**D. Assistance Requests** — request **Medical**, **Financial/Livelihood**, **Educational (scholarship)**, **Transportation/Ambulance**, **Burial** aid. Show a request form + status tracker (Submitted → Under Review → Approved).

**E. Report a Problem (311-style)** — report **potholes, flooding, garbage, streetlights, stray animals, illegal parking**. Flow: category → photo upload placeholder → pin location on map → describe → submit → **tracking ticket** with status timeline.

**F. Emergency Hotlines** — searchable list: City Rescue/DRRMO, Police (PNP Dasmariñas), Fire, Hospitals (De La Salle Medical, Dasmariñas General), Red Cross, barangay emergency, electric (MERALCO), water. Tap-to-call cards. A big **SOS** screen with hold-to-activate.

**G. News & Announcements** — feed of city news (curated by City PIO): cards with image, category chip, date; article detail screen; ordinances, advisories (flood/typhoon), events.

**H. City Guide / Tourism** — "Discover Dasmariñas": places (Museo De La Salle, parks, churches — Immaculate Concepcion Parish, historical Battle of Dasmariñas markers), things to do, food spots, hotels. Card grid + detail page with map, photos, hours.

**I. Business / Establishment Directory** — searchable, category-filtered list of local businesses (malls, restaurants, clinics, shops) with ratings, hours, call/directions.

**J. Public Transport** — jeepney/tricycle routes, terminals, fare guide, and a simple route finder (From → To). Dasmariñas landmarks as options.

**K. More / Profile** — profile & digital ID card (with butterfly + QR), settings, language toggle (English / Filipino / Tagalog-Bisaya optional), notifications, help/FAQ, feedback, about the city (mayor's message, city seal, vision).

### 3. Navigation

- **Bottom tab bar (5 tabs):** Home · Services · **SOS (center, elevated gold/red butterfly FAB)** · News · More.
- Working stack navigation: tapping any tile/card pushes a detail screen with a back arrow. Include at least one complete end-to-end flow (e.g. Report a Problem from home → submit → success screen with ticket #).
- Include a **notifications screen** and a **search screen**.

### 4. Content & realism

Populate with believable **Dasmariñas, Cavite** placeholder data: real barangay names (Zone I–IV, Salitran, Paliparan, Sampaloc, Burol, San Agustin, Langkaan, etc.), landmarks (SM City Dasmariñas, De La Salle University–Dasmariñas, Robinsons Pala-Pala, Waltermart), and the City Government of Dasmariñas branding tone. Use Filipino + English microcopy naturally.

### 5. Deliverable & quality bar

- One interactive artifact, phone-framed, **all screens reachable** via working nav.
- Cohesive design system (spacing, type scale, components: cards, chips, buttons, list rows, form inputs, status badges, bottom sheets, toasts).
- Accessible contrast, clear hierarchy, delightful micro-interactions (butterfly wing animation on splash/loading, gold active states, pull-to-refresh hint).
- Include a short **design-system panel / style guide** screen showing the color tokens, typography, and butterfly logo usage.
- Ship polished, production-looking UI — this should look like a real, launch-ready civic super-app.

**Start by building the design system + splash + home, then the bottom-tab screens, then the detail flows.** Make it beautiful, warm, and unmistakably Dasmariñas.

---

## Notes / customization tips

- **Swap colors easily:** all colors are defined as tokens at the top — tweak `--primary` / `--accent` to adjust the exact green and gold.
- **Trim scope if needed:** if the tool hits size limits, tell it to prioritize *Splash → Home → Services → Report a Problem → Emergency Hotlines → News*, then add the rest.
- **Butterfly logo:** ask it to render the butterfly as inline SVG so it scales crisply across splash, tab FAB, and empty states.
- **Feature parity with MyNaga:** the four MyNaga pillars are (1) Government online services, (2) Assistance requests, (3) City news/updates by the PIO, (4) Emergency hotlines + community issue reporting — all four are covered above, plus city-guide extras (tourism, directory, transport).

### Sources on the reference app (MyNaga)
- [City of Naga — MyNaga App announcement](https://www2.naga.gov.ph/available-mynaga-app/)
- [MyNaga on Google Play](https://play.google.com/store/apps/details?id=com.easybusph.myNaga)
- [Philstar — Robredo launches MyNaga app](https://www.philstar.com/nation/2025/08/24/2467710/leni-robredo-launches-mynaga-app-faster-city-response)
