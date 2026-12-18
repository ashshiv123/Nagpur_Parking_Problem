# Final solution conceptual design: ParkSetu Nagpur

**Design date:** 18 December 2026  
**Source foundation:** Synthesised from [01-nagpur-ground-research.md](file:///C:/Users/peepr/.t3/projects/nagpur-parking-problem/research/01-nagpur-ground-research.md), [02-existing-solutions-and-competitors.md](file:///C:/Users/peepr/.t3/projects/nagpur-parking-problem/research/02-existing-solutions-and-competitors.md), [03-user-regulation-technology-research.md](file:///C:/Users/peepr/.t3/projects/nagpur-parking-problem/research/03-user-regulation-technology-research.md), [04-problem-validation-and-opportunity.md](file:///C:/Users/peepr/.t3/projects/nagpur-parking-problem/research/04-problem-validation-and-opportunity.md), and [05-solution-comparison.md](file:///C:/Users/peepr/.t3/projects/nagpur-parking-problem/research/05-solution-comparison.md).  
**Phase boundary:** Complete conceptual product, operations, pilot, and measurement design. **No source code, API/database implementation, or product build is included.**

---

## 1. Final concept

### Product name
**ParkSetu Nagpur** *(“ParkSetu” = Parking Bridge — connecting main-road drivers to verified nearby supply, and bridging citizens with NMC and Nagpur Traffic Police rules)*

### One-line explanation
A legality-verified, multilingual street-and-digital guidance network that connects drivers approaching Nagpur’s congested market spines to authority-approved off-road lots, municipal MLCPs, and cleared side-lane micro-hubs with honest, freshness-stamped availability.

### Core problem solved
Drivers crowd Nagpur’s main commercial roads because nearby alternatives—existing public assets like Sitabuldi’s ₹5 crore automated MLCP, vetted private compounds, and any authority-approved side lanes—lack **verified legal certainty**, **unobstructed physical visibility**, **trustworthy current availability**, and **low-friction guidance** before the driver enters the choke point.

### Unique value proposition
Unlike parking apps that treat any pin as usable supply, **ParkSetu Nagpur enforces a strict two-layer truth model**:
1. **Legal & Physical Gatekeeping First:** No side lane or lot appears unless backed by a current written NMC/Traffic Police authorization (or vetted private-owner MoU) and a physical width, footpath, and resident-gate safety audit.
2. **Honest, Accessible Live Trust:** Combines choke-point multilingual physical signage with lightweight QR/PWA, WhatsApp, and basic-phone IVR guidance—backed by peak-hour marshals, MLCP/partner staff check-ins, explicit timestamps, and automatic expiry to `"Status Unknown"` so drivers are never misled by stale data.

### Why this solution is better than existing alternatives

| Alternative | Critical gap in Nagpur | How ParkSetu Nagpur outperforms it |
|---|---|---|
| **Google Maps / Navigation Apps** | Shows historical ML difficulty and broad pins; does not verify MV Act/Traffic Police curb rules, 2W vs. 4W lane width, or live open-curb vacancy. | Publishes authority-stamped curb/lot rules, vehicle-class suitability, safe last-100m walking routes, and freshness-stamped status. |
| **Park+ / MyParkings** | Built for gated commercial garages or concessionaire lots; requires app downloads/RFID/booking and ignores public side-lane rules and non-app users. | Zero-install access via physical street boards, QR/PWA, WhatsApp, and IVR; coordinates public MLCP + private partner compounds + verified street connectors together. |
| **In-ground IoT Sensors / Street ANPR** | Expensive (₹4.8L–₹8.5L+ even for small pilots), breaks under irregular 2W clustering, faces end-of-life/maintenance failure (as in SFpark), and raises DPDP privacy hurdles. | Achieves ground truth via peak-hour marshals, partner watchmen, and existing MLCP gate counts (adding simple gate counters only where warranted later), keeping hardware risk near zero. |
| **Crowdsourced / WhatsApp-Only Groups** | Unmoderated reports quickly go stale, can be spoofed, and cannot verify whether a street is legal to park on. | Treats citizen/shopkeeper messages strictly as *exception/blockage alerts* requiring corroboration, separate from official legal status. |

### Why it is suitable for Nagpur
- **Matches local asset reality:** Immediately leverages Sitabuldi’s existing 240-two-wheeler / 22-car Smart City MLCP and May 2025 main-road curb rules rather than waiting for costly new construction.
- **Respects shifting local regulations:** Built to absorb updates quickly when Nagpur Traffic Police revise parking/no-parking orders (such as the Aug–Sep 2025 review cycle).
- **Inclusive across Nagpur’s mixed users:** Works in **Marathi, Hindi, and English**, distinguishes **two-wheelers from four-wheelers**, protects pedestrian footpaths (aligned with Traffic Police’s *Footpath Freedom* drive), and works without a smartphone via street boards and IVR.
- **Student-team realistic:** Can be piloted in one Sitabuldi corridor for ~₹1.10L–₹2.05L without custom sensor manufacturing or multi-year municipal IT procurement.

---

## 2. Complete operating mechanism

### End-to-end lifecycle (Steps 1–9)

1. **A parking location is identified:**
   - Candidate locations are sourced from three pools: (a) existing municipal facilities (e.g., Sitabuldi MLCP), (b) Traffic Police-notified main-road/feeder bays, and (c) adjacent side lanes or underused private/commercial compounds within a 150–300 m safe walk of the market spine.
   - A field team records GPS endpoints, street landmarks, carriageway width, footpath continuity, residential gates, drains/poles, lighting, and one-way direction.
2. **Its legality is checked:**
   - For public roads/lots: team verifies written NMC/Traffic Police orders (MV Act §§116–117, MMC Act §243A), ensures compliance with Rules of the Road Regulation 22 (no junction/bend/crossing/hydrant obstruction) and RPwD Act accessible path clearance, and secures written pilot sign-off.
   - For private/shopkeeper lots: team obtains signed owner consent, verifies hours, capacity, fees, and checks for municipal/building-parking conflicts (especially critical in areas like Dharampeth).
   - **Hard Rule:** Any candidate failing written clearance or physical safety/width minimums is rejected and never shown to drivers.
3. **It is onboarded into the system:**
   - The verified location receives a unique Location ID with two separate profiles: (a) **Static Legal Profile** (authority order ref, 2W/4W eligibility, dimensions/height limit, hours, fee, exact entry landmark, safe pedestrian path to market) and (b) **Live Operations Profile** (reporting mode: MLCP gate/attendant, peak-hour marshal, or partner watchman; capacity bands; expiry timer).
   - Physical onboarding happens *before* digital go-live: official Marathi/Hindi/English rule/arrow signs are mounted and partner/marshal roles are briefed.
4. **Availability information is collected:**
   - **At MLCP:** Existing attendant/gate system logs active occupancy or capacity band (`Open`, `Filling`, `Full`), optionally supported later by a simple optical entry/exit beam.
   - **At Peak-Hour Marshaled Feeder Connectors:** Uniformed hub marshals use a 2-button (`+1` / `-1`) offline-tolerant counter (separate for 2W and 4W) and reconcile counts against visual bays every 30–60 minutes.
   - **At Partner Private Lots:** Gate watchmen send 1-tap capacity updates via WhatsApp/PWA (`Plenty >5`, `Few 1–5`, `Full`) and receive lightweight confirmation prompts every 20–30 minutes during peak hours.
   - **Off-Peak / Unstaffed Hours:** System does not fabricate live counts; availability automatically switches to `"Unmonitored — Check Official Signs On-Site"`.
5. **A driver searches for parking:**
   - **Pre-arrival / Passenger:** Driver or passenger opens the ParkSetu Nagpur PWA (via bookmark, map link, or QR code), messages the WhatsApp bot, or calls the IVR number, choosing **Vehicle Type (2W / 4W)** and **Destination Zone** (e.g., *Variety Square / Sitabuldi Main Road*).
   - **On-street (No Phone Needed):** Approaching drivers read high-contrast choke-point boards 100–200 m ahead of the jam displaying live colour-coded availability, distance, and arrows for 2W and 4W separately.
6. **The driver is directed to a side lane (or nearby MLCP / partner lot):**
   - Only **authority-verified, dimension-suitable** options are offered (4Ws are never routed into 2W-only alleys or against one-ways).
   - Guidance uses clear **landmark-based turn instructions** (e.g., *"Turn left after Super Market Arch — 90 m"*), displays the exact legal rule badge (`"Verified NMC/Traffic Police Zone — Valid until 21:00"`), warns of entry rules, and includes a **1-tap fallback option** if conditions change.
   - *Safety guard:* Voice/audio summary or static screen is prioritized so drivers are not reading or scrolling while moving.
7. **The parking space becomes occupied:**
   - At a marshaled connector or MLCP: the attendant/marshal guides the driver into a marked/non-obstructing bay (protecting resident gates and footpaths), taps `+1` occupied (or gate counter increments), and hands/shows a landmark walking card or points toward the pedestrian path back to the main road.
   - At a partner compound: watchman logs entry via 1-tap check-in; driver receives optional shop validation/walk cue.
8. **The vehicle leaves:**
   - Driver exits via the verified egress route (one-way compliant).
   - Marshal/watchman taps `-1` freed (or gate exit counter decrements). If the driver used a QR/WhatsApp check-in, an optional quick `"Leaving now"` tap serves as a secondary hint, never sole ground truth.
9. **Availability is updated:**
   - Central state engine recalculates remaining capacity band, resets the freshness timestamp (`"Updated 2 min ago by Hub Marshal"`), and pushes updates within seconds to the PWA, WhatsApp/IVR responses, and roadside junction status boards (or triggers a marshal board flip).

### How ParkSetu Nagpur minimises incorrect availability information

1. **Capacity bands instead of fragile single-bay promises:** Displays `OPEN (10+ spaces)`, `LIMITED (3–9 spaces)`, `NEARLY FULL (1–2 — fallback ready)`, `FULL`, or `STATUS UNKNOWN`—preventing multiple drivers from racing toward "1 last spot."
2. **Strict Provenance + Time-to-Live (TTL) Auto-Decay:** Every status displays *who* verified it and *when*. If an active marshal or watchman misses the configured heartbeat/update window (e.g., 15–20 min for marshaled curb, 30 min for partner lots), the state **automatically downgrades to `"Unknown / Confirm on Arrival"`**—never holding stale green status.
3. **Reserve Buffer ("Anti-Stampede Cushion"):** Once an open curb segment reaches ~85–90% occupancy (e.g., only 2–3 spaces left), public routing shifts from recommending it as primary to showing it as `LIMITED` while prioritizing the nearest alternative with larger capacity (such as the MLCP).
4. **Instant Exception & Blockage Override:** Drivers, shopkeepers, residents, or marshals can tap `"Blocked / Encroached / Full / Sign Changed"` in one step. Two corroborated reports—or one verified marshal/authority flag—immediately pauses routing to that segment until cleared.
5. **Shift-Change & Visual Reconciliation:** Marshals perform mandatory physical visual headcounts at shift start, peak transition, and shift end to eliminate drift from missed `+1/-1` taps.
6. **Blind Field Audits:** During the pilot, the coordinator conducts unannounced spot checks comparing displayed status against actual open bays to measure and tune decay intervals.

---

## 3. Stakeholder journeys

### Car drivers
- **Pain today:** Circles Sitabuldi Main Road fearing towing/challans, avoids narrow lanes for fear of getting trapped or scolded by residents, and doesn't know if the MLCP is open or full.
- **With ParkSetu:** Sees a large Marathi/Hindi/English signboard (or checks PWA/WhatsApp before leaving home) showing *"Sitabuldi MLCP: 4W Open (8 spots) — 120m Left — ₹X/hr, 2-min walk to Main Road"*. Turns into a clear, legal entrance without entering the main-road jam, parks safely under supervision, and walks cleanly via a verified footpath.

### Two-wheeler riders
- **Pain today:** Needs a quick 10–30 minute stop, worries about helmet/vehicle theft in dark alleys, and squeezes onto footpaths or main kerbs (risking Footpath Freedom towing).
- **With ParkSetu:** Gets dedicated **2W-only** options (e.g., MLCP 240-scooter deck or wide marshaled feeder bay near shop clusters), sees clear security/staffing status (`"Marshal on duty until 21:00"`), and avoids paying/circling unnecessarily.

### Shopkeepers
- **Pain today:** Complains that parked cars and hawkers block storefronts and deter customers, yet worries strict no-parking drives hurt walk-in sales.
- **With ParkSetu:** Receives storefront decals/WhatsApp location cards to guide customers directly to verified parking 80–150 m away; commercial compounds can join as partner lots to share footfall; gains predictable loading/unloading windows and clearer shopfronts for browsing pedestrians.

### Residents (side-lane & mixed-use buildings)
- **Pain today:** Fear commercial overflow blocking house gates, driveways, garbage collection, or emergency access.
- **With ParkSetu:** Side lanes are **excluded by default** unless audited; where a commercial feeder lane is approved, painted gate-clearance buffers and peak-hour marshals physically keep residential gates clear. Residents have a direct 1-tap/phone complaint channel to report gate blockage or spillover for rapid marshal/police action.

### Parking operators / marshals / watchmen
- **Pain today:** Manual counting chaos, arguments with drivers over rules/fees, and underused off-street lots because approaches aren't visible.
- **With ParkSetu:** Uses a zero-training 2-button tally web tool (or 1-tap WhatsApp update) plus official laminated rule cards to point to when drivers question legality or fees; MLCP/partner lots gain steady directed demand without spending on marketing.

### NMC administrators
- **Pain today:** ₹5 crore infrastructure (MLCP) underperforms when approaches get encroached; citizen/High Court pressure over footpath obstruction and lack of verifiable data on what works.
- **With ParkSetu:** Gains a central civic registry and operations dashboard showing live blockage reports (e.g., hawker encroachments at MLCP entry), partner/MLCP utilization trends, resident grievance resolution times, and evidence-backed pre/post data under MMC Act §243A.

### Nagpur Traffic Police
- **Pain today:** High enforcement burden across repeated drives (*Footpath Freedom*, *Operation U-Turn*), public pushback over unclear no-parking notifications (Sep 2025 review), and drivers claiming "nowhere else to park."
- **With ParkSetu:** Every digital/street recommendation explicitly cites Traffic Police orders, eliminating "I didn't know" excuses; police can flag temporary event closures/diversions in minutes; enforcement teams can focus main-road towing/challans specifically where verified nearby alternatives are visibly open.

---

## 4. Product experience

### Channel evaluation

| Channel | Strengths in Nagpur | Limitations | Role in ParkSetu Nagpur |
|---|---|---|---|
| **Native Mobile App** | Rich offline caching, push alerts, background GPS. | High download friction for occasional shoppers; excludes feature-phone/low-storage users; distracting in traffic. | **Reject for MVP/Pilot.** Unnecessary barrier to first-time adoption. |
| **Progressive Web App (PWA)** | Zero install, instant load via QR/link, multilingual UI, works on budget Androids, low data. | Requires browser + mobile data; poor usability while actively steering. | **Core Digital Interface** (pre-trip search, passenger lookup, marshal counter tool, admin view). |
| **WhatsApp Bot** | Already installed on most Nagpur smartphones; supports Marathi/Hindi/English, voice notes, location pins, and partner watchman 1-tap updates. | Needs WhatsApp Business API governance; slightly slower than a visual map for comparing multiple options. | **Primary Messaging & Watchman Interface** (driver lookup, shopkeeper sharing, partner updates, blockage reporting). |
| **QR Codes** | Zero hardware cost; bridges physical street signs/shop stickers straight to exact PWA/WhatsApp parking card. | Cannot be scanned safely while driving; risk of sticker tampering. | **Physical-to-Digital Bridge** on parked-zone signs, shop desks, and junction boards (for passengers/pedestrians/arriving riders). |
| **Physical Signage & Junction Boards** | 100% phone-free, glanceable at speed, establishes authoritative police/NMC trust, zero battery/data needed for drivers. | Fixed capacity/message unless paired with flip/LED status module; requires NMC/Police sign permit. | **Mandatory Street-Level Backbone** (100–200 m pre-choke-point directional boards + lane rule boards). |
| **SMS / IVR (Missed-Call / Voice Menu)** | Works on basic feature phones, accessible to older citizens and low-literacy users in Marathi/Hindi. | No visual map; telephony cost per call/SMS. | **Essential Inclusion Fallback** (toll-free/local number on street signs reading out nearest open 2W/4W lot + landmark directions). |

### Recommended experience design
**ParkSetu Nagpur uses a "Physical-First, Multi-Channel Hybrid" experience** — combining:
1. **Street-level Physical Signs & Status Boards** (primary discovery for moving drivers—zero phone interaction needed),
2. **QR-linked Multilingual PWA** (pre-trip planning, passenger guidance, safe walking map, marshal tally tool, authority dashboard),
3. **WhatsApp Workflow** (driver queries, shopkeeper customer pins, watchman status updates, citizen blockage alerts), and
4. **Simple Marathi/Hindi IVR Voice Fallback** (inclusion for feature-phone and non-reader users).

**Simplicity & accessibility rules:**
- Maximum 3 taps / 15 seconds to answer *"Where can I legally park my 2W/4W near [Landmark] right now?"*
- Large high-contrast typography, universal 2W/4W icons, audio readout option, and zero driving-mode typing prompts.

---

## 5. Conceptual technical design

*(Conceptual architecture only—no source code, API specifications, or database code.)*

### Main system components

```mermaid
flowchart TB
    subgraph Field["Field & Street Layer"]
        Signs["Physical Signs & Status Boards"]
        Marshal["Marshal / MLCP Counter PWA"]
        Partner["Partner Watchman WhatsApp"]
        Gate["Optional MLCP Optical Counter (Phase 2)"]
    end

    subgraph Core["ParkSetu Core Services"]
        Registry["Verified Legal Curb & Lot Registry"]
        StateEngine["Availability & Freshness Engine (TTL Decay)"]
        Router["Vehicle-Aware Guidance & Walk Calculator"]
        Incident["Blockage & Grievance Queue"]
    end

    subgraph Channels["Citizen & Authority Channels"]
        PWA["Multilingual Driver PWA (MR / HI / EN)"]
        WA["WhatsApp Bot Interface"]
        IVR["Voice IVR / SMS Gateway"]
        Admin["NMC & Traffic Police Audit Dashboard"]
    end

    Marshal --> StateEngine
    Partner --> StateEngine
    Gate --> StateEngine
    Registry --> Router
    StateEngine --> Router
    StateEngine --> Signs
    Router --> PWA
    Router --> WA
    Router --> IVR
    PWA --> Incident
    WA --> Incident
    Marshal --> Incident
    Admin <--> Registry
    Admin <--> Incident
    StateEngine --> Admin
```

### How components communicate
1. **Authority Governance Flow:** NMC/Traffic Police approvals enter the **Verified Legal Registry** via the **Admin Dashboard**, locking segment geometry, vehicle eligibility, operating hours, and order references. Only `Verified-Active` segments are exposed to routing channels.
2. **Availability Telemetry Flow:** Marshals (offline-capable PWA), MLCP attendants, and partner watchmen (WhatsApp webhook) push incremental counts or capacity-band updates to the **Availability & Freshness Engine**. If no heartbeat arrives before a segment's TTL expires, the engine automatically transitions status to `Unknown` and notifies the junction coordinator.
3. **Driver Query Flow:** Any driver request (PWA, WhatsApp, or IVR) passes `Vehicle Class (2W/4W) + Target Landmark` to the **Guidance Engine**, which filters `Verified-Active` nodes matching vehicle size/hours, prioritizes `Open` over `Limited`, suppresses near-full locations in favour of fallback hubs, and returns turn-by-turn landmark entry + safe walking path.
4. **Exception & Governance Flow:** Blockage/grievance reports flow into the **Incident Queue**, immediately flagging affected segments for review and surfacing live alerts to NMC/Traffic Police coordinators.

### Availability update process (Truth & Decay Rules)
- **State taxonomy:** `OPEN` | `LIMITED` | `FULL` | `CLOSED_BY_RULE` (outside legal hours/event order) | `TEMPORARILY_BLOCKED` (encroachment/roadwork) | `UNMONITORED / UNKNOWN` (TTL expired or unstaffed hours).
- **Separated fields:** Legal permission state and live occupancy state are never merged into one boolean; a location can be `Legally Active` while its occupancy is `Unknown`.
- **Conflict resolution:** Official authority overrides (`CLOSED_BY_RULE` / `TEMPORARILY_BLOCKED`) take absolute precedence over marshal, watchman, or citizen inputs.

### Location and map integration
- **Verified geometry over raw GPS:** Because smartphone GPS drifts across parallel narrow lanes, parking entries are anchored to **verified landmark waypoints and road-graph entry/exit nodes** (OpenStreetMap road network checked in the field for one-way direction and clear width, overlaid with Google Maps approach links for familiar arterial navigation).
- **Dual-leg routing:** Computes (a) **Driving Leg** strictly along legal, vehicle-width-safe roads to the parking entry point, and (b) **Pedestrian Leg** along audited footpaths/crossings from the parking bay to the shopper's destination.

### Administrative operations
- Role-based web portal for pilot leads, NMC officials, and Traffic Police:
  - Approve/suspend parking zones with uploaded order reference and expiry date.
  - Toggle instant emergency/festival closures (e.g., temporary processions or roadworks).
  - Monitor marshal shift check-ins, stale-data alerts, and average incident resolution time.
  - Export aggregated utilization and main-road audit metrics (no individual driver histories).

### Data security and privacy (DPDP Act 2023 alignment)
- **Zero-PII-by-Default for Drivers:** Drivers browsing the PWA or scanning a QR code do **not** create accounts, log phone numbers, or share continuous background GPS traces; location queries are processed ephemerally.
- **No Street Surveillance:** Avoids facial or ANPR camera capture on public lanes, minimizing Digital Personal Data Protection (DPDP) Act 2023 consent/retention risk.
- **Minimal Operator & Grievance Data:** Only authorized marshals/watchmen authenticate (via minimal role tokens); citizen blockage/resident complaints display a clear plain-language Marathi/Hindi/English notice explaining purpose and auto-delete personal contact identifiers after issue closure.
- **Transport & Integrity Controls:** Encrypted HTTPS connections, rate-limited reporting endpoints, and signed/tamper-checked QR location IDs so stickers cannot easily redirect users to phishing URLs.

### Technology choices and justification
- **PWA + Static/Edge-Cached Tiles:** Instant load on low-end phones and weak market cellular networks without app-store barriers.
- **WhatsApp Business API + Basic IVR:** Meets Nagpur drivers, shopkeepers, and watchmen on channels they already understand while guaranteeing feature-phone inclusion.
- **Offline-First Marshal Web Counter:** Keeps working if mobile data drops inside dense Sitabuldi alleys, syncing deltas when signal returns.
- **Deferring Embedded Sensors / Street Cameras:** Avoids high capex, civil road-cutting permits, 2W-clustering inaccuracy, and SFpark-style hardware end-of-life failure until core demand diversion is proved.

---

## 6. Nagpur pilot strategy

### Strongest pilot location: Sitabuldi Market Core
**Specific boundary:** **Sitabuldi MLCP (Super Market) + Sitabuldi Main Road designated curb + 2–3 verified feeder connectors / partner compounds** radiating around Variety Square and Munje Square, with a matched non-intervened control segment nearby (e.g., an adjacent un-signposted stretch along the LIC–Variety/Jhansi Rani perimeter).

**Why Sitabuldi is the strongest evidence-backed choice (`01`, `04`):**
- Highest concentration of documented congestion reports (Mar 2024 auto/parking turmoil; 2026 LIC–Variety daily choke).
- Features Nagpur’s clearest existing public off-street asset (**Sitabuldi Smart City MLCP**: 240 2W + 22 cars, which suffered approach encroachment until May 2025).
- Already has a documented police curb precedent (May 2025 Sitabuldi Main Road two-side parking notification) and active enforcement presence (*Footpath Freedom* / home guards).
- Compact, walkable commercial spine suited for student-team manual counts and rapid field audits. *(Dharampeth has unresolved High Court building-compliance PILs, and Sadar lacks lane-level intervention baselines).*

### Initial pilot scale
- **4 to 6 bounded parking nodes total:**
  1. **Node 1 (Anchor Off-Street Hub):** Sitabuldi Smart City MLCP (240 2W + 22 cars).
  2. **Nodes 2–3 (Approved On-Street Zones):** Marked Sitabuldi Main Road segments (post-May 2025 order confirmation) plus **1–2** adjacent side-lane connectors *only if* audited and approved in writing by NMC/Traffic Police.
  3. **Nodes 4–5 (Partner Micro-Supply):** 2 vetted nearby commercial/institutional compounds willing to share peak-hour spaces via MoU.
  4. **Control Segment:** 1 comparable nearby main-road block observed without ParkSetu signage/redirection to isolate external trends.

### How spaces are onboarded
1. Desktop + physical reconnaissance (widths, gates, lighting, footpaths, encroachments).
2. Written NMC + Traffic Police verification (or private-owner MoU).
3. Physical signage + bay marking + resident/shopkeeper briefing along that exact frontage.
4. Dry-run shadow week (testing marshal counts & decay timers before public launch).
5. Public pilot launch (90 days).

### Required permissions
- **Nagpur Traffic Police (DCP Traffic):** Written confirmation of current Sitabuldi parking/no-parking/one-way orders, permission for pilot directional boards (MV Act §§116–117), marshal street presence, and coordinated main-road no-parking enforcement.
- **Nagpur Municipal Corporation (NMC) & Smart City / NSSCDCL:** Written approval under MMC Act §243A for curb/signage pilot, MLCP operational coordination (hours, tariffs, attendant feed), and fast-track clearance of hawker encroachments blocking MLCP/lane mouths.
- **Private Owners / Market Association:** Signed pilot MoUs for any private/commercial partner compounds.

### Stakeholder coordination
- Form a weekly **Sitabuldi Pilot Working Desk** (student project lead + Traffic Police beat inspector + NMC zone representative + Sitabuldi Vyapari association rep + MLCP operator) using the Incident Queue to resolve blocked approaches, gate complaints, or sign tampering within 24 hours.

### Physical infrastructure & human resources
- **Physical infrastructure:** 12–15 weatherproof multilingual directional & rule boards (with QR + IVR number), 2–3 simple junction status displays (manual flip-boards or low-cost modular LED strips), authorized white/yellow bay & gate-clearance paint, 2–4 marshal safety vests/torches, partner entrance banners.
- **Human resources:**
  - **2 Peak-Hour Hub Marshals** covering high-pressure market hours (e.g., 15:00–21:00, 6 days/week) at the highest-friction MLCP approach / feeder mouth.
  - **MLCP Attendant + 2 Partner Watchmen** (existing site staff onboarded with a 15-minute WhatsApp/tally briefing + small coordination stipend).
  - **Student Hackathon Team (2–3 rotating members)** managing registry QA, weekly field audits, baseline/post counts, and NMC/Police reporting.

### Estimated initial & recurring costs (INR — Indicative Planning Assumptions)
*(Disclaimer: No formal Nagpur vendor or municipal rate card was available in desk research; figures use 2026 Indian market & Maharashtra Zone I semi-skilled wage benchmarks [₹14,990/mo full-time] as planning assumptions requiring local vendor quotes.)*

| Cost item | Indicative initial setup (INR) | Monthly recurring ops (INR) | Key assumptions (require field/vendor verification) |
|---|---|---|---|
| **Multilingual signs, poles & junction boards** | ₹30,000 – ₹65,000 | ₹1,500 – ₹3,000 | 12–15 reflective ACP boards + 2–3 manual/modular status displays + mounting/repair. |
| **Bay/gate paint & marshal safety gear** | ₹8,000 – ₹18,000 | ₹500 – ₹1,000 | Authorized markings, vests, whistles, laminated cards (pending NMC supply). |
| **Peak-hour marshals (2 part-time staff)** | — | ₹20,000 – ₹26,000 | 2 marshals × 6 peak hrs/day (~₹10k–₹13k/mo each, prorated vs. ₹14,990 Zone I min wage). |
| **Partner watchman stipends (2 sites)** | — | ₹2,000 – ₹4,000 | Small data/coordination incentive for existing lot watchmen. |
| **Software hosting, WhatsApp API & IVR** | ₹5,000 – ₹10,000 | ₹3,000 – ₹6,000 | PWA cloud tier, WhatsApp Business messaging, local IVR number + 2 marshal SIMs. |
| **Field audit & printing (decals/cards)** | ₹7,000 – ₹12,000 | ₹1,000 – ₹2,000 | Shopkeeper decals, survey clipboards, consent notices. |
| **Total 90-Day Pilot Estimate** | **₹50,000 – ₹1,05,000** *(One-time setup)* | **₹28,000 – ₹42,000 / mo** *(×3 mos = ₹84,000 – ₹1,26,000)* | **Combined 90-day pilot total: ~₹1,34,000 – ₹2,31,000** *(drops to ~₹50k–₹90k if NMC provides signs/marshals/home guards in-kind).* |

### Pilot expansion strategy
1. **Days 1–14 (Baseline & Gate Checks):** Complete legal sign-off, physical width audits, and pre-launch traffic/occupancy counts (no public app push yet).
2. **Days 15–90 (Sitabuldi Controlled Pilot):** Operate MLCP + 2–4 verified feeder/partner nodes; run bi-weekly accuracy audits and stakeholder check-ins.
3. **Post-Day-90 Expansion (Gated):**
   - *Within Sitabuldi:* Onboard additional vetted partner lots and add a low-cost MLCP optical entry/exit counter *only* if manual counts bottleneck.
   - *To Dharampeth:* Replicate Layer 1 (Verified Registry + Signage) + S3 (Commercial Compound Sharing) only after NMC audits sanctioned building parking per the 2024 High Court context.
   - *To Sadar (Mount Road):* Use CMP baseline (66 ECS peak) to target evening 18:00–20:00 peak redirection into verified off-arterial hubs away from flyover sightline zones.

### Assumptions requiring physical field validation
- Actual current (late 2026) operating status, fee rate, queue delay, and hourly vacancy of the Sitabuldi MLCP.
- Whether any specific side lanes near Sitabuldi Main Road are legally parkable and wide enough after excluding footpaths, gates, vendors, and emergency clearance.
- Current validity of May 2025 Sitabuldi Main Road markings and post-Sep 2025 Nagpur Traffic Police orders.
- Actual proportion of main-road congestion caused by private 2W/4W shoppers vs. stationary autos, hawkers, and delivery vans.
- Willingness of Sitabuldi private lot owners to host public overflow and drivers' acceptable walk distance/fee thresholds.

---

## 7. Impact measurement

*(No target impact percentages are invented here; all targets must be anchored to the measured Pre-Pilot Baseline Week.)*

| Metric | Baseline (Pre-Pilot, 7 days) | Measurement process (During Pilot) | Comparison & evaluation method |
|---|---|---|---|
| **1. Main-road parking reduction** | Manual/video-assisted hourly snapshot counts (peak & off-peak, weekday & weekend) of parked/double-parked 2Ws & 4Ws along target Sitabuldi Main Road stretches and a nearby control stretch. | Repeat identical timed counts at Weeks 2, 4, 8, and 12 across both pilot and control stretches, logging weather/festival/police-drive events. | **Difference-in-Differences:** Compare % change in parked vehicles and illegal/footpath parking on the pilot spine vs. the untreated control stretch. |
| **2. Parking search time** | Timed route observations + brief 2-question intercept interviews with arriving drivers asking minutes spent looking for a spot. | Repeat driver intercept interviews (targeting drivers entering MLCP/feeder hubs vs. main-road parkers) during peak hours. | Compare median and 90th-percentile reported/observed search minutes before vs. during pilot (separately for 2W and 4W). |
| **3. Side-lane & MLCP parking utilisation** | Baseline occupancy & turnover logs at Sitabuldi MLCP and candidate connectors (taken every 60 min across peak hours). | Continuous timestamped marshal tallies, MLCP gate logs, and partner watchman logs, plus adjacent *non-pilot* lane checks for spillover. | Track occupancy curves (peak fill %, daily turnover per bay) and confirm adjacent residential lanes show **zero increase** in illegal spillover. |
| **4. Availability accuracy** | N/A pre-launch (established during Shadow Week). | Unannounced blind spot checks comparing ParkSetu's displayed state (`Open/Limited/Full`) against actual physical bay counts, plus user `"Was full on arrival"` reports. | Calculate **% Agreement Rate** and **False-Open Rate** (how often a driver arrives at a "green" node that is actually full or blocked). |
| **5. Successful driver redirection** | Pre-pilot count of vehicles turning into MLCP / candidate lanes vs. bypassing onto the main road. | Junction turning counts + marshal arrival tags (`"Saw signboard / PWA / WhatsApp / Shopkeeper"`) + QR scan-to-arrival cross-checks. | Ratio of drivers successfully parked in redirected nodes vs. turning away after entering a lane; channel attribution share. |
| **6. User adoption** | Zero pre-pilot digital usage. | Track unique PWA sessions, QR scans, WhatsApp queries, IVR calls, repeat weekly users, and observed driver glances/stops at physical boards. | Disaggregate digital vs. physical/IVR usage to ensure non-smartphone drivers are captured; track 4-week retention trend. |
| **7. Shopkeeper feedback** | Structured 15-shop baseline questionnaire along Sitabuldi Main Road (perceived frontage blockage, customer parking complaints). | Mid-pilot (Week 6) and end-pilot (Week 12) follow-up interviews with the same shopkeepers + tally of active merchant referrals. | Pre/post comparison of Likert scores on customer access, footpath clarity, and willingness to continue/co-fund. |
| **8. Resident complaints** | Baseline log of resident grievances on candidate connectors (blocked gates, noise, turning conflicts). | Track every grievance submitted via phone/WhatsApp/admin log, categorized by type and time-to-resolution. | Monitor absolute complaint count, median resolution time (hours), and pre/post resident survey comfort score. |
| **9. Road obstruction & traffic flow** | Timed floating-vehicle / walking-speed checks along Sitabuldi Main Road (Variety Sq–Munje Sq) + counts of pedestrians forced off footpaths into carriageway. | Repeat travel-time runs and pedestrian footpath-displacement counts on matched weekdays/weekends alongside Traffic Police/NMC observations. | Compare peak-hour corridor traversal time variability and number of carriageway pedestrian obstructions vs. baseline and control day. |

---

## 8. Risks and practical mitigations

| Category | Major risk | Practical mitigation strategy |
|---|---|---|
| **Legal** | **Directing drivers to an unapproved or recently restricted lane** (exposing drivers to §127 towing/challans and project liability). | Mandatory **Legal Gate**: no segment goes live without signed NMC/Traffic Police permission ref, physical rule signs installed, and a 24-hour suspension toggle if police issue new orders. |
| **Legal / Privacy** | **DPDP Act 2023 non-compliance** or unauthorized public signage/structures. | Zero driver PII/plate/face collection; ephemeral query processing; public Marathi/Hindi/English notice on grievance channels; formal NMC permission before mounting any sign. |
| **Operational** | **Availability staleness & "herd congestion"** (marshals/watchmen miss updates, sending drivers to a full lane). | Display capacity bands rather than single bays; enforce strict 15–30 min **TTL auto-decay to `"Status Unknown"`**; apply an 85% buffer redirecting new traffic to fallback hubs; run blind audits. |
| **Operational** | **Hawkers or autos immediately backfill freed main-road kerb**, erasing traffic flow gains. | Treat ParkSetu as a **joint package** with Nagpur Traffic Police & NMC: pair redirection directly with targeted main-road no-parking enforcement and fast-track blockage reporting when encroachments block MLCP/lane entries. |
| **Operational** | **Marshal absenteeism or informal overcharging/tipping.** | Keep shifts bounded to 6 peak hours; display bold `"FREE / OFFICIAL RATE ₹X — NO EXTRA TIP"` signs; require visual shift-change count logs and spot checks. |
| **Adoption** | **Drivers ignore side lanes / MLCP due to habit, walking heat, or security fear.** | Put unmistakable choke-point signs *before* the main-road jam; prioritize 2W/4W-tailored hubs with staffed security during shopping peaks; engage shopkeepers to validate/recommend partner parking. |
| **Adoption** | **Resident backlash over commercial spillover into home lanes.** | Exclude residential alleys unless formally approved; paint explicit gate-clearance buffers; station marshals to guard driveways; give residents a priority 1-call blockage escalation line. |
| **Technical** | **Poor cellular signal or GPS drift in dense markets** breaks live counters or routes cars wrongly. | Build marshal counter PWA with offline queueing; anchor map routes to **verified street landmarks & audited one-way graph nodes** rather than raw GPS pins; fall back cleanly to physical signs and IVR. |
| **Financial** | **Student team cannot sustain marshal payroll or signage costs post-hackathon.** | Keep Phase 1 ultra-lean (2 peak marshals + low-cost boards); seek NMC/Smart City CSR, Traffic Police home-guard integration, or Sitabuldi merchant-association co-sponsorship for Phase 2 continuity. |
