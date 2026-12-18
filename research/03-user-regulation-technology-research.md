# User behaviour, parking regulations and technical feasibility

**Research date:** 17 December 2026  
**Scope:** Desk research for a possible Nagpur pilot. This is not legal advice, a lane-level permission list, or a product design.

## Executive summary

Drivers may remain on a congested main road because it is visible, familiar, close to the shop, and perceived as lower effort than searching a narrow lane with uncertain rules, availability, security or return route. These are plausible behavioral explanations, not yet measured Nagpur findings. Nagpur reporting confirms parking/footpath enforcement concerns and rapidly changing curb designations, making a current authoritative record and understandable signage important.

Rules establish that parking is not simply a visual inference. The Motor Vehicles Act gives the State/authorized authority the role of determining parking places, in consultation with the local authority, with safety and traffic flow given primacy; the Maharashtra Municipal Corporations Act separately provides that the Commissioner may earmark parking/halting places on public streets/places in consultation with the Police Commissioner. Road Rules forbid stopping/parking in specified unsafe or prohibited locations. Nagpur’s August 2025 parking notification was reported to designate 80 parking stretches and 148 no-parking locations, including 32 no-parking locations in Sitabuldi and 14 in Sadar; a September 2025 report said the sweeping plan was under review after objections. The exact signed orders, subsequent revisions and current signs must be obtained before any location is represented as legal.

For a small pilot, GPS/map navigation can route users but cannot validate curb legality or parking occupancy. QR, crowdsourcing, attendants and messaging can support operational reporting but require process controls. Sensors/cameras can improve occupancy observation in defined spaces, with higher installation, maintenance, privacy and integration requirements. A practical feasibility study should compare manual/attendant observation and map-based routing against instrumented options using current authorized spaces. No reliable public local cost quote was found for a Nagpur lane pilot; cost ratings below are relative planning estimates, not vendor quotations.

## A. Stakeholder analysis and user pain points

| Stakeholder | Likely goals and pain points | Evidence status / research implication |
|---|---|---|
| Car drivers | Close parking, confidence it is allowed and available, safe vehicle, easy turn-in/out, avoid fines/towing, minimal search/walk | Local reporting documents shoppers directed toward designated parking in Sitabuldi. Awareness, trust, walking tolerance and willingness to enter lanes need direct interviews/observation. |
| Two-wheeler riders | Quick stop, visible/secure location, convenient access, fair rules distinct from cars; protect helmet/vehicle | Nagpur's Sitabuldi order described separate allocation by vehicle type; actual rider preference and theft/security concerns unmeasured. |
| Shopkeepers | Customer access/footfall, clear loading arrangements, avoid frontage obstruction, predictable enforcement | Sitabuldi shopkeepers reported access concerns; conflicting claims between parking, vending, loading and pedestrian use require block-level engagement. |
| Residents | Keep gates/driveways clear, avoid noise/blockage, maintain emergency access, prevent spillover and overnight storage | No site-specific lane resident survey located. Obtain resident consent/input before treating neighborhood curb as visitor supply. |
| Parking attendants | Simple occupancy/count process, low conflict, clear authority, payment/receipt process, reliable communications and escalation | Operational requirements inferred; interview attendants at MLCP/parking stands. |
| Traffic police | Safety, flow, enforceable orders, clear markings, reduced illegal parking, manageable complaints | Official legal role intersects with Sections 117/127 and local notifications; staffing/enforcement capacity for a pilot needs confirmation. |
| NMC/municipal administrators | Protect public right-of-way, manage public streets/parking, avoid encroachment, coordinate signage and service delivery, measure outcomes | Maharashtra Municipal Corporations Act §243A provides public parking earmarking role to Commissioner in consultation with Police Commissioner; division of duties for a particular road must be verified. |

### Why main-road parking may persist: hypotheses to test

1. **Visibility and habit:** main-road curb spaces are obvious; a side lane may be unknown.
2. **Vacancy uncertainty:** the driver may not know if a lane has a free place or if the spot will still be free on arrival.
3. **Legal uncertainty:** risk of ticket/tow if signs are absent, unclear, temporary or inconsistent with a digital listing.
4. **Search cost:** entering a narrow or one-way lane can mean difficult reversing/turning or a longer return trip.
5. **Perceived security:** a side lane may feel less visible, staffed or lit. This is a user hypothesis requiring local interviews, not a claim about these neighborhoods.
6. **Walking distance and accessibility:** perceived or actual extra walking, unsafe crossings, broken/blocked footpaths, heat/rain, mobility limitations.
7. **Signage and language:** drivers may miss small signs, be unfamiliar with local lane names, or prefer Marathi/Hindi instructions.
8. **Trust and liability:** people may distrust stale app status, user reports, unclear pricing or the source of permission.
9. **Free curb vs managed lot:** price, entry queue, height/vehicle restrictions and opening hours can make a nearby lot less attractive.
10. **Arrival behavior:** passengers, quick pickups, deliveries, auto stands and shop loading may lead to stopping at the frontage even when parking exists elsewhere.

Nagpur-specific validation should use intercept interviews at destinations, short follow-up surveys, parking search observations and paired counts of main-road occupancy and candidate-location use. Ask users why they rejected a named alternative, not just whether they “would use an app.”

## User experience requirements (research-derived, not design specifications)

- State **legal status, vehicle type, time/day conditions and evidence source** distinctly from vacancy; never show an uncertain candidate as guaranteed legal parking.
- Show last confirmation time and a clear way to report “full,” “blocked,” “sign changed,” “unsafe” or “not for public use.” Retire stale reports quickly.
- Give simple landmark-based approach directions and a pedestrian route to a destination; indicate one-way/no-entry and avoid routing cars into lanes that cannot accommodate them.
- Support Marathi, Hindi and English, large readable text, audio/phone assistance and a no-smartphone path (signboard, attendant, SMS/IVR, or visible official map). Test language preference locally rather than assume.
- Keep interaction short while driving: provide information before arrival and prevent interaction that distracts the driver. A passenger/attendant may use the service; do not require scanning while moving.
- Include vehicle class, accessible parking needs and any height/width restrictions for managed facilities. Keep a safe pedestrian path; do not direct parking that blocks a footpath, ramp, gate, hydrant or emergency route.
- Provide an escalation route for disputes and incorrect status, with named authority/parking operator and a timestamped record.

Accessibility duties in the Rights of Persons with Disabilities Act include accessibility standards for physical environment, transportation, information and communications, and accessible roads (Sections 40–42). The National Building Code / Harmonised Guidelines may add design requirements depending on site; confirm with the competent authority. [RPwD Act, 2016](https://www.indiacode.nic.in/bitstream/123456789/19015/1/rpwd_act_2016.pdf), accessed 17 Dec 2026.

## B. Legal and regulatory findings

This section summarizes statutory text and reported local orders for issue spotting. Applicability to a particular lane, sign, fine, or towing action must be confirmed by Nagpur Traffic Police/NMC and, where needed, qualified legal counsel.

### Parking places and public-road authority

- **Motor Vehicles Act, 1988, §117:** State Government or an authority authorized by it may, in consultation with the local authority, determine places where motor vehicles may stand, including duration; the proviso gives primacy to road-user safety and free flow of traffic. The provision does not allow a private app or student team to designate public parking. [India Code, official Act](https://upload.indiacode.nic.in/showfile?actid=AC_CEN_30_42_00009_198859_1517807326286&filename=a1988-59.pdf&type=actfile), §117.
- **Maharashtra Municipal Corporations Act, 1949, §243A:** Commissioner may, in consultation with Commissioner of Police (or senior police officer), earmark parking/halting places on public streets or places; charges may be set subject to terms and Corporation approval. This is a statutory municipal mechanism; confirm current amended text and Nagpur delegation/procedure. [India Code Maharashtra Act PDF](https://www.indiacode.nic.in/bitstream/123456789/16071/1/the_maharashtra_municipal_corporations_act.pdf), §243A; official DMA acts listing updated 9 Jul 2025: [Maharashtra DMA](https://mahadma.maharashtra.gov.in/en/services-type/acts-policies-en/municipal-acts-regulations/?dma_tab=regional).
- Public vs private space: public-road parking authority does not authorize parking inside private premises. Private parking requires permission from its owner/operator and compliance with building approvals, access, fees and safety rules. A visible empty plot/lane may be private, reserved, access-only or controlled by another agency.

### Prohibited/unsafe parking, towing and enforcement

- **Rules of the Road Regulations, 2017, Regulation 22:** bars stopping at narrow roads/obstructed views, sharp bends, acceleration/deceleration lanes, pedestrian crossings and specified distances from signals/signs, bus stands (for non-buses), yellow boxes, or where a no-stopping sign applies. It bars parking where stopping is prohibited and in additional listed circumstances, including where parking is prohibited by a No Parking sign. Review the complete regulation for all conditions. [Official Gazette PDF, 23 Jun 2017](https://upload.indiacode.nic.in/showfile?actid=AC_CEN_30_42_00009_198859_1517807326286&filename=g.s.r.634%28e%29_23.06.2017_rules_of_road_regulation_2017.pdf).
- **Motor Vehicles Act, §122:** prohibits leaving a vehicle in a position/condition that causes or is likely to cause danger, obstruction or undue inconvenience. **§127** addresses removal of abandoned/unattended vehicles and vehicles parked where parking is legally prohibited, following statutory conditions. Avoid promising that a user is immune from towing solely because a map showed a space. [India Code Act, §§122, 127](https://www.indiacode.nic.in/bitstream/123456789/9461/1/the_motor_vehicle_act_1988.pdf).
- **Traffic signs:** Motor Vehicles Act §116 governs traffic signs. Section 117 and municipal provisions govern designation; a pilot must not independently place official signs/markings without approval. Seek the signed order and written approval for temporary/permanent signs, pavement markings, display boards and any physical works.
- **Footpaths/accessibility:** parking must not obstruct pedestrian space or accessible routes. Traffic Police's “Footpath Freedom” drive in January 2025 explicitly targeted vehicles on footpaths and stated towing/enforcement would be used; local operational practice can change. [Nagpur report, 17 Jan 2025](https://timesofindia.indiatimes.com/city/nagpur/traffic-cops-launch-footpath-freedom-drive-to-tackle-illegal-parking-encroachments/articleshow/117310711.cms).

### Nagpur restrictions and changing local curb status

- August 2025 reports said a Nagpur Traffic Police notification designated 80 parking stretches and 148 no-parking spots across ten zones, including 32 no-parking areas in Sitabuldi and 14 in Sadar; restrictions were stated to remain until further orders. [TOI, 22 Aug 2025](https://timesofindia.indiatimes.com/city/nagpur/148-no-parking-spots-marked-across-10-traffic-zones/articleshow/123440298.cms).
- September 2025 reporting said portions of the sweeping notification were under review after objections and joint resurvey, citing disputes about locations and a reported city total of 51 on-street parking spots. [TOI, 20 Sep 2025](https://timesofindia.indiatimes.com/city/nagpur/traffic-polices-hasty-no-parking-notifications-now-under-review/articleshow/124003727.cms).
- Sitabuldi Main Road had a location-specific 2025 arrangement reported to permit marked parking on both sides after hawker removal. This does not establish permission in adjacent lanes, and its continued validity must be confirmed. [TOI, 19 May 2025](https://timesofindia.indiatimes.com/city/nagpur/hawkers-removed-traffic-department-allows-parking-on-both-sides-of-sitabuldi-main-road/articleshow/121253186.cms).
- The source review did not establish the current signed parking schedule for all roads in Sitabuldi, Dharampeth and Sadar, a definitive one-way map, or any authorized candidate side-lane list. Obtain the complete signed notifications/annexures and confirm later amendments, time windows and event orders.

### Permissions and responsibilities to clarify before a pilot

At minimum, obtain written direction from NMC and Nagpur Traffic Police identifying: (1) road ownership/controlling agency for every segment; (2) authority and procedure to designate parking and set duration/fees; (3) current restrictions and traffic order; (4) approval for signs/markings/temporary equipment; (5) operator, enforcement and complaint responsibilities; (6) any permissions for data collection/camera installation, electrical/network connections, public-space occupation, procurement or insurance. Consult residents/businesses; their agreement does not replace statutory authority. If a private lot participates, obtain owner/operator permission and confirm public access, capacity, price, hours and liability.

The exact mix of Police Act powers, municipal permissions, road agency consent and procurement steps for a specific Nagpur pilot was not resolved from publicly available orders. Request a written NMC/Police joint process rather than assuming one office alone can authorize every component.

### Personal data and camera/privacy considerations

The Digital Personal Data Protection Act, 2023 establishes consent and notice requirements for processing where consent is the basis, including clear/plain language and access to the notice in English or an Eighth Schedule language. The Act provides for commencement by government notification of provisions; verify operative sections/rules and commencement status at the time of a pilot. Minimize collection of vehicle identifiers, faces, phone numbers and location histories; specify purpose, retention, access and deletion. [MeitY/India Gazette, DPDP Act 2023](https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf), 11 Aug 2023; [MeitY DPDP Rules 2025 page](https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa), accessed 17 Dec 2026.

## C. Technical feasibility comparison

Cost labels mean **relative pilot cost**: low = mostly staff/configuration and existing devices; medium = modest service integration/equipment; high = civil works, multiple devices and ongoing service contract. They are not rupee estimates. Exact procurement, telecom, staff, data and maintenance prices for Nagpur were not publicly available in reviewed sources.

| Technology | Cost / accuracy | Hardware & maintenance | Connectivity / accessibility | Narrow-lane reliability & scale | Small Nagpur pilot suitability |
|---|---|---|---|---|---|
| GPS / geolocation | Low cost; useful for approach, typically not curb-space precision. Urban canyons, tall buildings and parallel lanes can produce errors. | Smartphone GPS; no street hardware. Need location-permission/device testing. | GPS may work offline, map tiles/network may not; can be used on common smartphones. | Lane-level accuracy can be poor on close parallel streets; scales easily as a locator. | Good for directions after the legal segment is verified; never use GPS as proof of a specific vacant bay. |
| Google Maps | Low incremental cost; strong familiarity/navigation, facility data varies. | App and map data; no local sensor required. Listings need correction/maintenance. | Internet generally needed for current listings/traffic; broad smartphone reach. | Great for approach, may route through inappropriate lanes and may not represent curb rules. | Useful base map and destination routing, with local route/permission validation. |
| OpenStreetMap | Low licensing cost; quality depends on local mapping and updates. | Open data/map tooling; local contributors maintain map. | Offline extracts possible; app/tiles commonly need data. | Can map one-way/access/parking attributes if verified and maintained; tags are not legal orders. | Useful map layer candidate; community edits should not stand in for official designation. |
| Progressive Web App (PWA) | Low–medium (build/hosting/maintenance; not quoted). | No new hardware; browser, hosting, monitoring and updates. | Internet needed for updates/live data; caching may help; no install requirement but smartphone literacy remains. | Easily scales digitally; position precision still GPS/map-limited. | Plausible interface category for varied devices, but not an availability sensor or legal source. |
| WhatsApp interface | Low software cost; ongoing staff/provider/API cost can rise. | Smartphone, messaging account, operator workflow; human moderation. | Mobile data required; familiar to many but not universal. Language/voice notes can help. | Location pin may be imprecise; reports become stale quickly; moderate at scale. | Useful for help/issues or dispatcher-confirmed status, not guaranteed live supply by itself. |
| QR verification | Low cost; QR print/signage and modest management; scanning does not itself detect a car. | Printed code, phone camera, optional operator; codes can be moved, copied or obscured. | Smartphone/data or a fallback needed. | Works at known entry/lot/segment; less robust if access is informal or signage changes. | Best for checking in at a managed/authorized facility and gathering timestamped user reports, with checks. |
| Community availability reporting | Low hardware; medium/high engagement and moderation cost. | User phones; moderation and data quality process. | Internet/messaging; language/low literacy barriers. | Sparse participation and false/stale reports; lower density in short side lanes. | Possible supplementary signal; require expiry, corroboration and no legal claims from user reports. |
| Attendants/manual reporting | Low–medium (staff hours, training, supervision); can be high-quality when location is visible and count process is simple. | Staff phone/radio/tally board; shift coverage and safety equipment. | Can operate with limited connectivity; inclusive for non-smartphone users. | Reliable within staffed hours, weak at unstaffed times; replicates with staffing cost. | Strong low-tech baseline for a bounded pilot, subject to authorized role and safety. |
| IoT bay sensors | High per-space installed and lifecycle cost; direct occupancy can be high accuracy if calibrated, maintained and well sited. | Sensor per bay or zone gateways, batteries/power, network, backend and replacement. | Radio/cellular/gateway dependency; downtime and battery checks. | Problematic when no marked bay, mixed two-wheelers, curb turnover or signal interference; costly to scale. | Consider only for a few formally designated, clearly bounded spaces after quotes and maintenance plan. |
| Camera occupancy / ANPR | Medium–high; accuracy depends on view, lighting, algorithm, vehicle mix and human validation. | Camera, mounting, power/backhaul, storage/compute, maintenance and privacy controls. | Network for central processing unless edge; camera outage risk. | Narrow streets can produce occlusion, moving-traffic confusion, privacy concerns and neighboring-lane ambiguity. | Poor first choice for informal candidate lanes; possibly viable at a controlled lot entrance with authority approval. |
| SMS / IVR | Low–medium operating/telephony cost; accuracy depends on source behind the channel. | Phone/SMS gateway or call service; service number and staffed/automated workflow. | Works on basic phones and lower bandwidth; language/voice navigation needed. | No precise visual routing; handles queries/status if source data is maintained. | Useful inclusion/fallback channel, not a substitute for verified status. |
| Administrative dashboard | Low–medium software/configuration; ongoing training and data governance. | Existing computers/network; account/security/support. | Staff internet and digital skills; accessible reports required. | Scales across segments if authority/data workflow exists; human bottleneck persists. | Useful for authorizations, audit trail, user reports, issue resolution and monitoring. |
| Hybrid (manual + official rules + digital map/reporting) | Low–medium for very small scope; recurring staff and verification costs dominate. | Existing phones/signs plus limited manual occupancy checks; sensors optional. | Can combine signage, web, phone and attendant paths. | More robust to any one data source failing, but requires clear source/freshness labels and SOP. | Strong candidate class for a controlled feasibility comparison; not a final solution choice. |

### Cost evidence and limits

An NDMC 2016 RFP specified service uptime commitments and penalties (e.g., 99% for parking sensors, 98% for CCTV) for its contracted smart parking scope, showing that procurement includes uptime/O&M obligations, not just equipment. It is too old and scope-specific to price a 2026 Nagpur deployment. [NDMC Smart Parking RFP, 8 Nov 2016](https://www.ndmc.gov.in/smart-city-ltd-website/pdf/RFP%20Smart%20parking_FINAL_08112016.pdf).

Do not use vendor-blog “per sensor” estimates as a Nagpur budget. To estimate cost, solicit comparable quotations and include survey/permissions, device and civil installation, power/connectivity, software/API, staffing, signage, training, support, repairs/replacement, privacy/security, insurance, taxes and end-of-pilot removal. A no-hardware pilot can still incur meaningful staff and enforcement costs.

## D. Operational feasibility and failure controls

### Availability becoming outdated

Status can stale when a vehicle exits, a new vehicle arrives, someone stops temporarily, a bay is blocked, a time restriction starts, an event order changes, or enforcement closes access. Every status needs a source and timestamp; define a conservative expiry interval; downgrade to “unknown” on missing updates; and avoid routing several vehicles to a single last-known space. Compare reported vacancy with manual spot checks at several times/days. Occupancy and authorization should be separate fields.

### Fraudulent/mistaken reports

Potential problems include duplicate reports, prank “vacant” reports, intentional reservation of public curb, mistaken GPS lane, spoofed arrival/departure, QR sticker replacement and attendant count errors. Controls to evaluate: limited report choices, timestamps, automatic expiry, two independent confirmations for claims that affect other users, operator/audit sampling, rate limits, signed official rule records, QR identifiers tied to fixed locations and a human escalation path. Avoid exposing reporter identities publicly; collect only necessary data.

### Permission and curb verification

Use the actual signed order and annexed segment boundaries, authority confirmation, current signs/markings, road ownership, time/day/vehicle restrictions and a physical inventory. Reconcile GIS segment IDs to street landmarks and photographs. Ask NMC/Police about revision cadence and event closures. A visual vacancy or owner/merchant assertion alone does not establish public legal permission.

### Entry/exit and dispute handling

For a managed lot, use operator gate count, ticket/check-in/out or attendant logs; reconcile occupancy at shift change and handle over-capacity. For open curb, do not claim guaranteed reservations unless the responsible authority/operator has an enforceable reservation mechanism. Establish how to handle a full bay on arrival, obstruction, tow/challan, accessibility issue, resident gate blocked, property damage, harassment, payment/refund or wrong directions. A clear contact route should identify whether NMC, Police or private operator owns the issue.

### Resident protection and acceptance

Confirm whether curb is needed for resident access, emergency/fire movement, deliveries, waste collection or local pedestrian movement. Consult residents and businesses by frontage; measure spillover and night-time impacts; set operating hours or vehicle classes only under authorized rules; preserve entrances/footpaths; provide opt-out/complaint and rapid response. Monitor whether diverted parking merely relocates blockage to the next lane.

### Driver adoption and trust

Trust is more likely if a driver sees clear approved signs on arrival, understandable lane directions, current vacancy provenance, transparent fees/hours, safe pedestrian access and reliable fallback when full. Trial with actual destination-bound users; assess route completion, rejection reasons, occupancy, repeat use and legal incidents. Awareness campaigns alone cannot fix poor space quality or inaccurate data.

## Major risks

- A wrongly labeled lane exposes drivers to fines/towing and creates liability/reputational harm.
- Occupancy data is stale or ambiguous, causing extra circulation and congestion.
- Parking blocks pedestrians, accessible routes, homes, loading, emergency access or visibility at junctions.
- A smartphone-first service excludes people with feature phones, limited literacy, disability, low data or different language preference.
- Unauthorized signage, sensors, cameras or public-space occupation creates legal/procurement/privacy problems.
- Reports or location traces collect personal data without clear necessity, notice, retention and safeguards.
- Residents/shopkeepers resist spillover; enforcement is inconsistent; unauthorized parking returns.
- Cameras/sensors fail or exceed student-team maintenance capacity; operational staff costs are overlooked.
- Drivers interpret “available” as guaranteed reserved space; no attendant/control exists to uphold that expectation.
- Measurement confuses app use or lot occupancy with reduced main-road parking/traffic.

## Open research questions

1. What is the current signed Nagpur Traffic Police schedule of authorized parking, no-parking locations, one-way streets, time windows and vehicle classes for Sitabuldi, Dharampeth and Sadar? What amended/replacement orders followed 2025 reviews?
2. Which authority owns/manages each candidate lane and can authorize curb parking, signs, markings and a trial? What is the joint NMC/Police process and lead officer?
3. What portion of peak main-road parking is long-stay, short-stop, loading, two-wheeler, auto/rickshaw, customer or resident use?
4. Do drivers know about nearby approved parking, and what are their actual reasons for rejecting it? What walking distance and crossing conditions are acceptable to each user group?
5. What languages/channels do drivers prefer, including low-smartphone users, older people and people with disabilities?
6. How many candidate spaces are genuinely usable at different times after access gates, footpaths, vendors, waste collection, deliveries, resident needs and emergency access are protected?
7. What are current MLCP opening hours, charges, occupancy, queue time, access signage, attendant staffing and user satisfaction?
8. What is the expected error/refresh rate of manual, attendant, QR, camera and sensor approaches in mixed two-wheeler/car conditions? Can a small blind audit establish comparative accuracy?
9. What are local costs for staff, telecom, signs, device installation, maintenance, insurance and repair, based on written quotes?
10. What privacy assessment, public notice, data retention and complaint handling will the responsible authority require?
11. How will the pilot detect displacement to adjoining lanes and distinguish causal change from festivals, enforcement drives, road works and seasonal demand?

## Sources (official / primary first)

1. Government of India, Motor Vehicles Act, 1988, §§116–117, 122, 127 (India Code; consolidated PDF): https://upload.indiacode.nic.in/showfile?actid=AC_CEN_30_42_00009_198859_1517807326286&filename=a1988-59.pdf&type=actfile
2. Government of India, Rules of the Road Regulations, 2017, Gazette notification G.S.R. 634(E), 23 Jun 2017, Regulation 22: https://upload.indiacode.nic.in/showfile?actid=AC_CEN_30_42_00009_198859_1517807326286&filename=g.s.r.634%28e%29_23.06.2017_rules_of_road_regulation_2017.pdf
3. Government of Maharashtra, Maharashtra Municipal Corporations Act, 1949, §243A (official India Code PDF; amended text should be checked): https://www.indiacode.nic.in/bitstream/123456789/16071/1/the_maharashtra_municipal_corporations_act.pdf
4. Maharashtra Directorate of Municipal Administration, Acts & Policies listing (Maharashtra Municipal Corporation Act listing dated 9 Jul 2025): https://mahadma.maharashtra.gov.in/en/services-type/acts-policies-en/municipal-acts-regulations/?dma_tab=regional
5. Government of India, Rights of Persons with Disabilities Act, 2016, §§40–42: https://www.indiacode.nic.in/bitstream/123456789/19015/1/rpwd_act_2016.pdf
6. Government of India, Digital Personal Data Protection Act, 2023, 11 Aug 2023: https://www.meity.gov.in/static/uploads/2024/06/2bf1f0e9f04e6fb4f8fef35e82c42aa5.pdf
7. MeitY, Digital Personal Data Protection Rules 2025 page (accessed 17 Dec 2026): https://www.meity.gov.in/documents/act-and-policies/digital-personal-data-protection-rules-2025-gDOxUjMtQWa
8. Times of India, “148 no-parking spots marked across 10 traffic zones,” 22 Aug 2025: https://timesofindia.indiatimes.com/city/nagpur/148-no-parking-spots-marked-across-10-traffic-zones/articleshow/123440298.cms
9. Times of India, “Traffic police’s hasty no-parking notifications now under review,” 20 Sep 2025: https://timesofindia.indiatimes.com/city/nagpur/traffic-polices-hasty-no-parking-notifications-now-under-review/articleshow/124003727.cms
10. Times of India, Sitabuldi Main Road parking arrangement report, 19 May 2025: https://timesofindia.indiatimes.com/city/nagpur/hawkers-removed-traffic-department-allows-parking-on-both-sides-of-sitabuldi-main-road/articleshow/121253186.cms
11. Times of India, Nagpur Footpath Freedom report, 17 Jan 2025: https://timesofindia.indiatimes.com/city/nagpur/traffic-cops-launch-footpath-freedom-drive-to-tackle-illegal-parking-encroachments/articleshow/117310711.cms
12. NDMC, Smart Parking RFP, 8 Nov 2016 (historic procurement / uptime specification; not a current quote): https://www.ndmc.gov.in/smart-city-ltd-website/pdf/RFP%20Smart%20parking_FINAL_08112016.pdf

**Evidence limitations:** No directly measured Nagpur survey of side-lane user behavior, current lane-level legal inventory, comparable local technology accuracy, or current cost quotations was found in public sources reviewed. These are field/authority research needs, not assumptions to fill with generic product claims.
