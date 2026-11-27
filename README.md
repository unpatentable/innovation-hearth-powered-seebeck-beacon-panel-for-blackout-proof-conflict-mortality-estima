# Hearth-Powered Seebeck Beacon Panel for Blackout-Proof Conflict Mortality Estimation

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Social & Organizational Systems](https://unpatentable.org/innovation/?domain=social-organizational-systems)
**Subdomain:** [Intelligence Analysis](https://unpatentable.org/innovation/?domain=social-organizational-systems&subdomain=intelligence-analysis)

---

### Why We Invented This Technology
People dying in access-denied wars are mostly never counted: a London School of Hygiene & Tropical Medicine study in The Lancet Global Health estimated about 61,000 wartime deaths in Khartoum State alone (April 2023 to June 2024), with over 90% unrecorded, against an official tally of about 5,565, and no estimate was possible for Darfur or Kordofan because telecom blackouts and offline morgues left too little data. Tens of millions of people live in such blind zones across several current conflicts (my estimate, not a sourced figure), and when their deaths, largely from hunger and disease, stay invisible, aid allocation, famine declarations, diplomatic pressure and later accountability all rest on counts that can be more than ten times too low. The problem is newly tractable because multiple-systems estimation has now been shown to work in a live war, while multilingual language models can pull named decedents out of social media obituaries and diaspora reports, and high-revisit satellite imagery can track burial-site growth; nobody yet fuses these into a routine, uncertainty-quantified estimate. Sources: [LSHTM](https://www.lshtm.ac.uk/newsevents/news/2024/invisible-and-severe-death-toll-sudan-conflict-revealed), [Lancet Global Health](https://www.thelancet.com/journals/langlo/article/PIIS2214-109X(25)00228-1/fulltext), [Health Policy Watch](https://healthpolicy-watch.news/disease-hunger-drive-invisible-death-toll-in-sudan-war/), [VOA](https://www.voanews.com/a/death-toll-from-sudan-s-brutal-civil-war-far-exceeds-previous-estimates-study-suggests/7877242.html), [EUAA](https://euaa.europa.eu/coi/sudan/2025/security-situation/21-khartoum/214-Civilian-casualties), [Altaghyeer](https://www.altaghyeer.info/en/2024/11/15/report-reveals-invisible-whooping-death-toll-of-sudan-conflict/).

### The Innovation
## Abstract
A probability sample of household hearths is pre-positioned with battery-free blocks whose thermoelectric module is at once power supply, cooking sensor and transmission gate. Each cooking fire charges a supercapacitor and triggers transmit-only bursts to low-Earth-orbit IoT satellites. Bursts carry cumulative, pictogram-keyed death tallies (age band × cause class) and a "Seebeck dose" describing the fire. The device holds no names, GNSS, receiver or local-network radio. Analysts decode both messages and silences with a hearth-state model anchored by control hearths and tag-return tokens. This yields design-based weekly death rates with explicit bounds. Linkage-free completeness factors then extend biased remote sources to uninstrumented areas.

## Background & Prior Work
Wartime mortality is currently estimated in four ways:
- **Capture–recapture:** Dahab et al. (LSHTM, 2024) estimated over 61,000 all-cause deaths in Khartoum State, with more than 90% unrecorded. This needs named lists, and it arrived after 14 months.
- **Retrospective surveys:** SMART-type surveys need physical access.
- **Satellite grave counting:** Koum Besson et al. (Aden, 2021; from recall) counted cemetery graves. Dahab notes this fails in Sudan because many burials occur outside cemeteries.
- **Small-area predictive models:** Checchi and colleagues (from recall) rely on proxies and old survey data.

Two engineering precedents exist. Wilson et al. (2016) logged stove use with sensors in a Darfur displacement camp to measure adoption, with manual retrieval. Thermoelectric harvesters whose packet timing doubles as an appliance-usage log are published; I believe this is Campbell, Ghena and Dutta's "Thermes" (2014), surfaced through an energy-harvesting IoT survey. Neither reports demographic events, reaches orbit, or treats silence as an inferential signal.

## Competitive Landscape & Strategic Edge
Academic estimators (LSHTM, HRDAG), event trackers (ACLED), imagery laboratories, famine classifiers (IPC, FEWS NET) and phone-panel systems (WFP mVAM) all depend on telecoms, access, or cemeteries. Phone panels die with networks and with the electricity needed to charge handsets. Stove-monitor vendors (Geocene, Nexleaf, Climate Solutions' Exact) serve carbon-credit verification, not demography. Satellite IoT operators (Argos/Kinéis-class) serve logistics and wildlife.

The blind spot is that prospective household surveillance, the epidemiological gold standard, is assumed to need phones or enumerators. The hearth is the one energy source that persists through blackout, and no one has used it as a reporting channel. The second blind spot is treating panel silence as missing data, when it can be physically calibrated.

## Core Concept
**Hearth block.** The device replaces one stone of a three-stone fire or clips to an improved stove. Its parts are:
- **Collector:** a steel plate facing the fire.
- **Standoff:** a stainless bar, about 30 mm long and 2 cm² in cross-section, giving roughly 9 K/W. This limits heat flow so the module stays within rating.
- **Module:** one 40 × 40 mm, 127-couple Bi₂Te₃ module with high-temperature solder (about 0.05 V/K open-circuit, 2–4 Ω, 1.8 K/W).
- **Heat sink:** a finned aluminium sink of about 1 K/W under natural convection.
- **Electronics pod:** on a 0.5 m cable, away from heat. It holds a boost converter (cold start ≤0.4 V), two 10 F supercapacitors in series (5 F, about 40 J usable between 5.0 and 3.0 V), a microcontroller and a transmit-only UHF modem.

The modem is Argos/Kinéis-class: about 400 MHz, ≤0.5 W RF, bursts under 1 s, payload ≤24 bytes. These figures must be confirmed against the operator's specification. Surplus power drives an LED lamp and USB trickle port, which is the household's reason to keep the block in use.

**Thermoelectric gating and measurement.** The device is fully off when cold; there is no battery and no clock. Fire raises open-circuit voltage above 1 V within minutes. Every 10 s the load is opened for 5 ms and V_oc is sampled. The Seebeck dose is S = Σ V_oc·Δt (V·s) over the session, and duration is the time with V_oc > 0.3 V. During each session the block sends six blind bursts at pseudo-random 3–10 minute spacing. The satellite's reception time is the timestamp. A sun-heated collector (module ΔT about 15 K, tens of milliwatts, estimated) can fund a burst within minutes if no fuel exists.

**Payload (about 155 bits).** All fields are cumulative, so any received burst restores the full state and lost messages self-heal:

| Field | Bits |
|---|---|
| Pseudonymous device ID | 28 |
| Cooking-session counter | 14 |
| Last three Seebeck doses, log-quantised | 18 |
| Last session duration | 5 |
| "People eating today" dial (0–15) | 4 |
| Death counters: 2 age bands (under 5, 5+) × 4 causes, 4 bits each, modulo 16 | 32 |
| Births, departures, arrivals | 14 |
| Under-fives present | 3 |
| Status flags | 5 |
| Truncated HMAC, with the session counter preventing replay | 32 |

The four cause classes are violence or injury, illness or hunger, pregnancy or childbirth, and unknown. Entry uses recessed pictogram keys held for 3 s, with LED confirmation and a correction key valid for two sessions.

**Panel design.** Blocks are distributed before access is lost, through existing stove programmes in at-risk regions. The sample is stratified and two-stage: settlements or camp blocks drawn with probability proportional to size from gridded population frames, then systematic selection of hearths. Enrolment records only stratum, inclusion probability π_h and household composition counts. Three calibration elements complete the design:
- **Control hearths:** identical blocks in accessible, unaffected areas. They measure hardware failure hazard and per-burst reception probability q.
- **Tag-return tokens:** each block carries a detachable numbered metal token, an idea borrowed from fisheries impact assessment. Displaced households present it at accessible reception points, closing their record as "alive, displaced, n members, deaths en route".
- **Sample size:** relative standard error ≈ √(DEFF / expected deaths). About 5,000 hearths per stratum, at 5.5 persons each, gives about 16% monthly at 1 death/10,000/day with DEFF 2 (calculation).

**Silence-state decoding.** Each hearth follows a daily hidden semi-Markov model over six states: active; present with reduced cooking; moved with device; departed without device; device failed; extinct. Evidence comprises:
- reception gaps, where P(session heard) = 1 − (1 − q)⁶;
- dose trajectory relative to the hearth's own baseline;
- operator-side Doppler cell, coarsened to ≥10 km;
- preceding tallies;
- co-silence of cluster neighbours;
- public satellite fire detections.

Failure and reception parameters come from control hearths. The displaced-versus-extinct split is calibrated by token returns through inverse-probability weighting.

The estimator is D̂(s,t,c) = Σ_h w_h [d_h + Σ_z P(z_h | data)·m_z,h], with w_h = 1/π_h. Here d_h is reported deaths and m_z,h the expected unreported deaths in state z. The rate is 10,000·D̂ / Σ_h w_h·n_h·days. Uncertainty combines a cluster bootstrap with posterior state draws. Two partial-identification bounds are always published. The lower bound gives unresolved silent hearths their cluster's reporting-hearth mortality. The upper bound assigns the extinct-state posterior mass full household loss.

**Linkage-free completeness transfer.** For each biased remote source j (obituary lists, facility records, event databases, grave counts) and panel stratum s, κ_js = C_js / D̂_s. A hierarchical model, log κ_js = α_j + β_j·x_s + u_js, predicts completeness for uninstrumented cells. Covariates x_s are connectivity, urbanicity, front-line distance and displacement share. Cell deaths are estimated as the precision-weighted Σ_j ω_j·C_j / κ̂_j, with posterior draws propagated. No individual records are matched.

Excess mortality follows the before-after-control-impact design of environmental assessment: (after − before) in impact strata minus (after − before) in control strata.

**Fabrication check.** A report cannot leave without a real fire. Blocks farmed on one fire show coincident dose traces and a common Doppler cell, and are flagged.

## Physics & Logical Feasibility
The series thermal chain is about 12 K/W (9 + 1.8 + 1.0). The table gives the resulting operating points at 40 °C ambient.

| Collector face | Heat flow | Module ΔT | Hot junction | V_oc | Matched-load ideal |
|---|---|---|---|---|---|
| 300 °C | ≈21 W | ≈38 K | ≈100 °C | ≈1.9 V | ≈0.26 W |
| 600 °C | ≈46 W | ≈83 K | ≈170 °C | ≈4.1 V | ≈1.2 W |
| 900 °C | ≈70 W | — | ≈236 °C | — | — |

All three cases stay below a 250 °C module limit. A realistic working figure is 0.3–0.6 W (estimate). This is consistent in order of magnitude with a stove-generator abstract found by search reporting about 0.5 W near 47 K, though attribution on that page is uncertain.

One burst costs about 2 J DC, assuming 0.5 W RF at about 25% chain efficiency for 1 s. A 30-minute fire at 0.3 W yields about 540 J, against 12 J for six bursts. Cumulative counters make the link loss-tolerant without a receiver.

Critical assumptions are satellite revisit of tens of minutes or better, supercapacitor survival at 45–50 °C ambient, and households continuing to cook on the instrumented hearth.

## Implementation Readiness & Key Constraints
All components are commercial. The roadmap is:
1. **Months 0–12:** build prototypes and validate standoff temperatures on three-stone and improved stoves. Measure reception statistics. Co-design pictograms.
2. **Months 12–24:** run a pilot of about 2,000 hearths in an accessible camp alongside conventional prospective surveillance and verbal autopsy. This quantifies tally accuracy and cause misclassification.
3. **Months 24–48:** pre-position about 100,000 blocks across roughly 20 at-risk strata with control strata. Publish open firmware and estimator code.

Bill of materials is estimated at US$40–70 at volume, and the programme at US$40–80 million including airtime. Both are estimates, far below the ceiling.

Key constraints:
- Deployment must precede loss of access.
- Operators must agree by contract to location coarsening.
- Import and radio licensing are needed for 400 MHz transmitters.
- Heat-sink touch temperatures of about 85 °C require guarding.

## Utility & Purpose
The system delivers weekly, stratum-level crude and under-five death rates, split into violent and non-violent causes, during total telecom and power blackout, with confidence intervals and worst-case bounds. Dose trajectories give simultaneous early warning of meal-skipping and household disappearance. Beneficiaries are famine review committees, humanitarian coordinators allocating food and health resources, and accountability bodies needing defensible tolls. Households gain light and phone charging. Because reports carry no names, local reporters hold nothing incriminating and analysts never handle identifiable lists.

## Potential Applications & Impact
Direct uses include famine declaration evidence, triggering anticipatory finance, and prioritising access negotiations. A further use is calibrating existing event databases and obituary lists so their coverage biases become measured quantities instead of unknowns.

The same block can serve epidemic surveillance by reassigning cause keys. It can also carry civil-registration tallies in remote peaceful regions, and stove-usage verification for clean-cooking finance. That last use provides a peacetime business model that funds pre-positioning.

Methodologically, energy-gated reporting with calibrated silence offers a general template for surveillance where infrastructure is absent. Published completeness factors would make legacy conflict datasets retrospectively correctable. Open publication prevents proprietary lock-in of a humanitarian measurement standard.

## Market/Adoption Feasibility (If Applicable)
Hardware cost per instrumented person is about US$10 (estimate, 5.5 persons per hearth). Adoption rides on existing stove-distribution logistics and carbon-finance monitoring demand. Enabling factors are operational nanosatellite IoT constellations, falling module prices, and donor demand for timely mortality evidence after Sudan and Gaza. Barriers are regulatory approval of transmitters, satellite-operator dependence, and institutional acceptance of a new estimator. The last is addressable by running it beside standard surveys in accessible pilots and publishing validation openly.

## Risk & Counterarguments
- **Detection and suspicion:** UHF bursts are detectable by capable belligerents, and possession could be construed as espionage. Mitigations are few sub-second bursts, visible stove-accessory function, community consent, and a store-only variant.
- **Reporting bias:** tallies are self-reported. Under-reporting, aid-seeking inflation and lay cause misclassification are expected and must be measured in pilots.
- **Massacres and flight:** these produce ambiguous cluster-wide silence. Bounds will be wide exactly when violence is worst.
- **Attrition:** blocks may be sold, abandoned or jammed.
- **Residual privacy risk:** household-level telemetry remains sensitive despite coarsening.
- **Coverage:** populations never reached by pre-positioning are covered only through completeness transfer, which assumes covariate-explained bias.

## Open Questions & Future Research Directions
- How accurately does Seebeck dose track persons fed across fuels, stove types and pot sizes?
- What token-return rates are achievable, and are returners representative of the displaced?
- Can cluster co-silence combined with fire detections separate massacre from evacuation with useful specificity?
- What is the minimal pictogram set that preserves the violent/non-violent split with acceptable misclassification?
- Can completeness factors transfer across conflicts, or only within one?
- Could a two-way variant allow acknowledged delivery without creating a remotely commandable tracker?

Future work also includes formal privacy accounting for released cells.

## Novelty Threshold Justification
**Medium Novelty.** The search found the device-level trick already published: a thermoelectric harvester whose transmissions log appliance use ([survey](https://arxiv.org/pdf/1905.03949)), and a single generator used as both supply and sensor ([Scientific Reports 2023](https://www.nature.com/articles/s41598-023-28378-6)). Stove sensors have been used in Darfur for adoption measurement ([Wilson et al.](https://pubs.acs.org/esthag/article-abstract/50/15/8393/831324/)). The claim is therefore narrowed to the system:
- hearth-gated, transmit-only orbital bursts carrying cumulative demographic tallies from a probability panel;
- silence decoded through control-hearth and token-return calibration, with published bounds;
- completeness-factor transfer without record linkage.

Neither search nor recall found this combination, though three searches cannot establish absence.

## References & Prior Art Checks
- Dahab et al., "War-time mortality in Sudan: a capture–recapture analysis" (2024), via the [LSHTM release](https://www.lshtm.ac.uk/newsevents/news/2024/invisible-and-severe-death-toll-sudan-conflict-revealed).
- Wilson et al., Environ. Sci. Technol. 2016, [stove sensors in Darfur](https://pubs.acs.org/esthag/article-abstract/50/15/8393/831324/Measuring-and-Increasing-Adoption-Rates-of?redirectedFrom=fulltext).
- [Energy-harvesting IoT survey](https://arxiv.org/pdf/1905.03949).
- [Single-generator sensor node](https://www.nature.com/articles/s41598-023-28378-6).
- [Stove thermoelectric generator abstract](https://www.researchgate.net/publication/303917623_The_development_of_a_thermoelectric_power_generator_dedicated_to_stove-fireplaces_with_heat_accumulation_systems).
- [MECS monitoring-device report](https://mecs.org.uk/wp-content/uploads/2024/11/DM-SDG-Impacts-Beyond-Carbon-Report.pdf).
- From recall: Koum Besson et al. 2021 (Aden); Checchi et al. small-area models; SMART methodology; Argos/Kinéis; Thermes (2014).

**Prior art searched:**
1. "thermoelectric generator self-powered cookstove stove use monitor wireless telemetry sensor". Used: the arXiv survey, the Scientific Reports paper and the ResearchGate abstract.
2. "cookstove usage sensors proxy household presence displacement mortality surveillance humanitarian conflict satellite IoT". Used: Wilson et al. and the MECS report. Nothing bridged stove sensing and mortality.
3. "Sudan Khartoum capture-recapture war mortality 90% deaths unrecorded; satellite cemetery grave counting excess mortality Aden". Used: the LSHTM release. The Aden study was not returned.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/hearth-powered-seebeck-beacon-panel-for-blackout-proof-conflict-mortality-estimation)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-hearth-powered-seebeck-beacon-panel-for-blackout-proof-conflict-mortality-estimation)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-hearth-powered-seebeck-beacon-panel-for-blackout-proof-conflict-mortality-estimation)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Hearth-Powered-Seebeck-Beacon-Panel-for-Blackout-Proof-Conflict-Mortality-Estimation.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Implementation-Guide-Hearth-Powered-Seebeck-Beacon-Panel-for-Blackout-Proof-Conflict-Mortal.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/11/Industry-Impact-Report-Hearth-Powered-Seebeck-Beacon-Panel-for-Blackout-Proof-Conflict-Mort.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/YcmCxjVuBPU9bF7aYGGmcgxg3bQwndafvA1_X6quGBE)
- [View Implementation Guide on Arweave](https://arweave.net/fvrNflba4arw7B5UItLUEiXQazkQsj0ekRr8X31tCwQ)

**Suggested Citation:**
> Unpatentable.org (2026). *Hearth-Powered Seebeck Beacon Panel for Blackout-Proof Conflict Mortality Estimation.* Defensive Publication Series.
> https://unpatentable.org/innovation/hearth-powered-seebeck-beacon-panel-for-blackout-proof-conflict-mortality-estimation

---

```json
{
  "domain": "Social & Organizational Systems",
  "subdomain": "Intelligence Analysis",
  "published": "2026-11-27",
  "arweave_main_tx": "YcmCxjVuBPU9bF7aYGGmcgxg3bQwndafvA1_X6quGBE",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "fvrNflba4arw7B5UItLUEiXQazkQsj0ekRr8X31tCwQ",
  "value_unlocked": "$29B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
