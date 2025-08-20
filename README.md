# TriggerBy Shopify OS (Lead Magnet + Canvas OS)

A mobile‑first, iOS‑quality “operating system” for Shopify brands that doubles as a **lead magnet** and a **living demo** of TriggerBy’s automation chops. Visitors play with real mini‑apps (chat, workflows, iPod vibes, budgets, etc.), then unlock deeper functionality by sharing their store details. Cursor/Claude/AI agents can use this README to scaffold the repo end‑to‑end.

---

## 0) TL;DR

* **Goal:** Convert Shopify visitors into qualified leads by letting them *use* TriggerBy automations inside a playful OS‑style UI.
* **Mobile-first:** Feels like a futuristic iPhone (2030 vibe). Desktop adapts gracefully.
* **Zero‑friction demo:** Public features work instantly; advanced features prompt lead capture or Shopify connect.
* **Stack (suggested):** Next.js 14 (App Router) + React + Tailwind + shadcn/ui + Framer Motion + Zustand + Vercel + Airtable (leads) + PostHog (analytics). Optional: Clerk/Auth.js for auth; Upstash/Redis for rate limiting.

---

## 1) Objectives & Non‑Goals

**Objectives**

1. Showcase 10 beginner‑friendly, AI‑native Shopify automations.
2. Provide a canvas “OS” with tappable icons → floating, draggable windows.
3. Capture leads (email + store URL + GMV band + tech stack + WhatsApp opt‑in) without breaking the vibe.
4. Offer a few bespoke solution flows to qualify enterprise prospects.
5. Ship fast: MVP in days, then iterate like a product.

**Non‑Goals**

* Not replacing merchant’s real admin. This is a guided demo and a lead magnet.
* No sensitive scope without auth. Use mocks/safe read‑only examples for public demo.

---

## 2) Visual/UX Language

* **Vibe:** Calm, premium, *Shopify‑fresh greens* and *clean whites*. Depth via soft shadows & glass.
* **Dock:** Right‑edge vertical dock with 3D-ish icons (grow + slight rotate on hover/tap).
* **Windows:** Rounded, glassy, draggable, with subtle haptics/sounds.
* **Gestures:** Pull‑to‑open drawer, swipe to dismiss, long‑press to pin.
* **Typography:** Inter/SF system. Sizes: 12/14/16/18/24/32/48.
* **Color tokens:**

  * `--brand-50..900` (greens), `--ink` (text), `--glass` (translucent white), `--bg` (paper white).
* **Sound design:** tiny click for icon tap; soft whoosh for window spawn; subtle snaps during drag.

**Asset structure**

```
/public
  /icons    # dock icons (png/svg, transparent)
  /wall     # wallpapers (default + seasonal)
  /audio    # ui sounds + iPod tracks (royalty‑free)
  /og       # social preview
```

---

## 3) Information Architecture (OS Modules)

### A) Always‑on Lead Magnet Apps (no login)

1. **Automation Concierge (Chat)**

   * A guided chat that explains Shopify automations, answers ROI questions, and routes to the right mini‑apps.
   * CTA injection: “Unlock tailored plan → enter store URL + email”.

2. **Workflows Gallery (10 Machines)**

   * Scrollable cards. Each opens a window with: value, how it works, mock data, ROI calculator, and a “Run a sandbox” demo.

3. **Trigger Tunes (iPod Vibes)**

   * Minimal retro player with motivational playlists for builders; volume + next/prev.

4. **To‑Do (Founder Pad)**

   * Sticky-note style personal checklist synced to localStorage (anon) and to Airtable after lead capture.

5. **Agent Monitor (Live Ops Demo)**

   * Animated status of agents (e.g., “Cart Recovery watching 1,248 carts”). Uses mocked streams until connected.

6. **Budget Architect (Monthly/Quarterly)**

   * Simple budget creator with presets for ad spend, CAC/LTV, and breakeven; exports PNG/PDF; saves after capture.

### B) The “10 Machines” (Beginner‑friendly AI Automations)

1. **A1 Inventory‑Aware Ad Kill‑Switch** – Pause ads for OOS SKUs to stop waste.
2. **A2 Omnichannel Cart Recovery** – Email/SMS/WhatsApp/Push with AI copy.
3. **A3 WISMO Auto‑Deflection** – “Where’s my order?” deflected via tracking.
4. **A4 Back‑in‑Stock Notifier** – Capture demand; notify on restock.
5. **A5 UTM & Pixel Sanity Checker** – Catch broken pixels/UTMs before spend.
6. **A6 VIP/LTV Segments & Offers** – Auto‑segment and trigger perks.
7. **A7 Creative Fatigue Monitor** – Detect dip; rotate ad creatives.
8. **A8 Price/Test Scheduler** – Safe, time‑boxed price tests (policy‑aware).
9. **A9 Returns Rescue Flows** – Self‑serve portal, exchanges, and credits.
10. **A10 SEO Autopilot for PDPs** – AI enriches titles, meta, alt text.

Each card includes: **Why it matters → How it works → Demo → ROI**.

### C) Bespoke Solutions (3)

* **B1 Custom Data Stitch:** Bring ESP/helpdesk/ad data to a single view.
* **B2 AI Support Engineer:** Brand‑safe LLM with guardrails, macros, and tone.
* **B3 Headless/PWA Boost:** Performance blueprint + actionable checklist.

### D) Growth Add‑Ons (Pick 6 more “apps”)

* **G1 KPI Command Center:** Realtime revenue, AOV, CVR, ROAS mock dashboard.
* **G2 Offer & Bundle Lab:** Build tiered offers, gifts, bundles; preview copy.
* **G3 Creative Studio:** Generate hooks/angles, thumbnails, ad variants.
* **G4 Review & UGC Booster:** Nudge engine; UGC brief templates.
* **G5 Shipping ETA Drawer:** Live ETA widget; reduces WISMO (demo).
* **G6 SEO Brief Generator:** For blogs/collections; export to Notion/MD.

---

## 4) Lead Magnet Mechanics

* **Soft gates:** Advanced actions (export, save, sandbox run) prompt a 2‑step form.
* **Capture fields:** Email, Store URL, GMV band (select), Tech stack (checklist), WhatsApp opt‑in (toggle).
* **Routing:** Post to Airtable → Slack/Zapier notification → Calendly prompt.
* **Modes:**

  * **Visitor:** Everything works with mock data.
  * **Lead:** Unlock saves/exports + personalized plan PDF.
  * **Connected (optional):** OAuth with Shopify to pull read‑only samples for deeper demos.

---

## 5) Technical Blueprint

**Recommended Stack**

* **Frontend:** Next.js 14 (App Router), React 18, TypeScript, Tailwind, shadcn/ui, Framer Motion, Zustand (state), Zod (validation).
* **Server:** Next.js API routes / Edge functions; Vercel deploy.
* **Data:** Airtable (Leads table), PostHog (analytics), optional SQLite (Turso) for saved artifacts.
* **Auth (optional):** Clerk/Auth.js for later.
* **Rate‑limit:** Upstash Redis.

**Directory Layout**

```
src/
  app/               # routes (app router)
    (marketing)/     # hero, feature, faq
    os/              # canvas OS route
      page.tsx      
      components/   # Window, Dock, Icon, iPhoneChat, iPod, Sticky, Budget, etc.
    api/
      lead/route.ts # POST lead → Airtable
      calc/route.ts # ROI/Budget helpers
  lib/
    airtable.ts     # SDK wrapper
    posthog.ts
    sound.ts
    store.ts        # Zustand slices
  styles/
  assets/
```

**State Model (Zustand slices)**

* `ui`: wallpaper, dock pins, theme.
* `windows`: registry `{ id, app, x, y, w, h, pinned }`.
* `lead`: capture state, mode (`visitor|lead|connected`).
* `playlist`: current track, playing.
* `todo`: items, sync flags.

**Env Vars** (`.env.local`)

```
NEXT_PUBLIC_POSTHOG_KEY=...
AIRTABLE_API_KEY=...
AIRTABLE_BASE_ID=...
AIRTABLE_LEADS_TABLE=Leads
CALENDLY_URL=https://calendly.com/triggerby/intro
WHATSAPP_LINK=https://wa.me/91XXXXXXXXXX
SHOPIFY_CLIENT_ID= # optional for connect demo
SHOPIFY_CLIENT_SECRET= # optional
NEXT_PUBLIC_BRAND_NAME=TriggerBy
```

**Airtable: Leads Table Schema**

* `Email` (Email), `Store URL` (URL), `GMV Band` (Single select), `Tech Stack` (Multi), `WhatsApp Opt‑in` (Checkbox), `Source` (Single select), `Notes` (Long text), `Created At` (Created time).

**API Contracts**

* `POST /api/lead` → `{ email, storeUrl, gmvBand, techStack[], whatsappOptIn }` → `200 { ok: true }`.
* `POST /api/calc/roi` → `{ workflowId, params }` → `{ uplifts, breakEvenDays }`.

**Analytics**

* PostHog events: `os_open`, `dock_icon_click`, `window_open`, `lead_started`, `lead_submitted`, `workflow_demo_run`, `export_clicked`.

**Performance**

* Preload dock icons; dynamic import for heavy windows (image gen, charts).
* Use Edge API routes for snappy lead capture.

---

## 6) Module Specs & Acceptance Criteria

> Each app opens as a resizable, draggable window. All windows respect mobile constraints (full‑screen modal feel) and have **Close**, **Pin**, **Share**.

### 6.1 Automation Concierge (Chat)

* **UI:** iPhone‑like chat shell; quick chips for common questions (“Cart recovery ROI?”).
* **Behavior:** On certain intents, auto‑opens the relevant app window and logs an event.
* **AC:** Sends messages, shows typing animation, suggests next steps, triggers lead prompt on “Personalized plan”.

### 6.2 Workflows Gallery (10 Machines)

* **UI:** Card grid; each card → detail window with timeline explaining steps.
* **Demo:** Simulated run using mock shop (e.g., “Acme Tees”).
* **AC:** `Run sandbox` animates steps, then shows projected uplift; `Export plan` gates lead capture.

### 6.3 Trigger Tunes (iPod)

* **UI:** Retro iPod with track name; play/pause/next/prev; volume.
* **AC:** Works offline; remembers last track.

### 6.4 Founder Pad (To‑Do)

* **UI:** Sticky notes; add, check, reorder.
* **AC:** Persists locally; after lead capture, POST to Airtable `Notes`.

### 6.5 Agent Monitor

* **UI:** Minimal dashboard: “Agents watching X carts / Y SKUs” with animated pulses.
* **AC:** Streams mocked stats; switches to real data only after connect (optional).

### 6.6 Budget Architect

* **UI:** Sliders/inputs: AOV, CVR, ROAS, Spend; shows CAC/LTV and monthly plan.
* **AC:** Export image/PDF; export gates capture.

### 6.7 Bespoke Solutions (3)

* **UI:** Wizard (3–5 steps) ending in Calendly.
* **AC:** On finish → creates Airtable lead with solution intent + opens Calendly.

### 6.8 Growth Add‑Ons (6)

* Each has a simple interactive mock (e.g., upload image → generate alt text; pick offer → preview copy).
* **AC:** Each can save a small artifact (png/txt) after capture.

---

## 7) Marketing Pages

* **Hero:** Badge “TriggerBy — AI automation for Shopify” → Headline “While You Sleep, Your Store Bleeds Money” → Sub “Smart stores wake up richer—their AI never sleeps.” → Primary CTA opens OS; Secondary CTA `Book Intro`.
* **Trust:** Mini caselets & logos (placeholder).
* **FAQ:** “Is this a real OS? What happens after I share details?”

---

## 8) Security & Privacy

* Public demo uses mock data.
* Do not log PII beyond captured fields.
* API keys only server‑side.
* Optional Shopify OAuth uses read‑only scopes for demos.

---

## 9) Development Notes (Cursor/Claude Friendly)

**One‑shot scaffolding prompt (paste into Cursor):**

```
Create a Next.js 14 (TypeScript) app named "triggerby-os" with Tailwind, shadcn/ui, Framer Motion, Zustand, Zod.
Add a /os route with a vertical dock and draggable glass windows (components: Window, Dock, Icon, Wallpaper).
Implement 6 starter apps: ConciergeChat, WorkflowsGallery, iPod, StickyNotes, AgentMonitor, BudgetArchitect.
Wire /api/lead (Airtable), /api/calc/roi (stub), PostHog events.
Seed wallpapers, sounds, and placeholder icons from /public.
Mobile-first: windows open full-screen modals; desktop are floating.
Style: Shopify greens & whites; subtle sounds on tap/drag.
Ship to Vercel.
```

**Tasks (phased)**

* **MVP (Day 1–2):** OS shell (dock + windows), 3 apps (Chat, Workflows, iPod), lead capture, Airtable wiring, Vercel deploy.
* **Beta (Day 3–5):** Add To‑Do, Budget, Agent Monitor, analytics, SEO pages.
* **Delight (Day 6+):** Sound polish, export to PNG/PDF, growth add‑ons, Shopify connect (optional).

**Scripts**

```
pnpm dlx create-next-app@latest
pnpm add tailwindcss postcss autoprefixer @radix-ui/react-popover class-variance-authority tailwind-merge lucide-react framer-motion zustand zod airtable posthog-js
```

---

## 10) ROI Calculators (Example)

* **Cart Recovery:** `Recovered = Abandoned * contactable_rate * reach * conv_rate * AOV`.
* **Ad Kill-Switch:** `Saved = OOS_clicks * CPC` ; `Reallocated_ROAS = Saved * avg_roas`.
* **WISMO:** `Deflected = Inbound_WISMO * deflection_rate` → `Hours_Saved = Deflected * avg_handle_time`.

Provide helper in `/api/calc/roi` with mocked inputs and sane defaults.

---

## 11) QA Checklist

* ☐ Lighthouse perf > 90 mobile
* ☐ Window controls accessible (keyboard + aria)
* ☐ No PII in client logs
* ☐ Rate‑limit lead POST
* ☐ 404/500 pages on brand
* ☐ OG image for social preview

---

## 12) License & Attribution

* Code MIT (tweak if needed).
* Ensure all audio is royalty‑free for redistribution.

---

## 13) What to Customize for TriggerBy

* Brand tokens (greens, logo mark), copy tone, WhatsApp number, Calendly link, Airtable base, wallpapers, and playlist.
* Replace mock caselets with real outcomes as they arrive.

---

## 14) Future Ideas

* PWA install + offline playlist.
* Multi‑brand theming (dark/amoled).
* In‑OS tutorial coach marks.
* “Build your automation” mini‑IDE (Blockly‑like) as a hero feature.
# Cursor-Website
