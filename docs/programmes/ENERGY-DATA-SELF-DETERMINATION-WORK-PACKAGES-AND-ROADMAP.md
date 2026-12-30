# Work-Package Register and Implementation Roadmap

**Status:** Proposed planning baseline; no procurement or deployment authorisation.  
**Version:** 1.0 · 30 December 2026

## 1. Work-package register

| WP | Work package | Lead | Required outputs | Dependencies / gate |
|---|---|---|---|---|
| WP00 | Programme mobilisation | Black-Afrika | Charter map, owners, evidence protocol, decision register, repository links | Governance approval |
| WP01 | Country and regional baselines | Black-Afrika | Energy, communications, data, industrial, legal, environmental and skills baselines | Source access and quality review |
| WP02 | Critical-load and resilience assessment | WARENA | Household/institutional/industrial load profiles; 48-hour model; reliability metrics | WP01; licensed engineering review |
| WP03 | Grid and generation options | WARENA + Black-Afrika | Grid reinforcement, renewables, storage, demand response and interconnection comparisons | WP01–02 |
| WP04 | Storage lifecycle and circularity | WARENA | Battery chemistry options, safety, degradation, recycling, materials and replacement model | WP02–03 |
| WP05 | Civilian nuclear readiness research | Black-Afrika | Independent regulatory, safety, safeguards, waste, grid, finance and public-consent assessment | Country-specific primary sources; no deployment authority |
| WP06 | Connectivity and cooperative networks | WARENA | Fibre/backhaul, wireless, community network, local service and affordability models | Legal/spectrum review |
| WP07 | Data governance and jurisdiction | Black-Afrika + IKAI | Data inventory, lawful basis, rights map, transfer assessment, retention and incident templates | Legal review |
| WP08 | Local compute and reproducibility | WARENA | Hardware/software profiles, Guix-first build, Nix interoperability, backup and recovery tests | WP01; power and facility baseline |
| WP09 | Federated learning / Flower evaluation | IKAI | Controlled public/synthetic-data experiment, centralised baseline, threat model and energy/network metrics | WP07–08 |
| WP10 | Territorial integrity and regional cooperation | Black-Afrika | Primary-law analysis, regional agreement map, jurisdiction and infrastructure governance | Legal peer review |
| WP11 | Manufacturing and supply chains | WARENA + Black-Afrika | Value-chain map, local supplier/repair capacity, standards, skills and import dependencies | WP01; industry consultation |
| WP12 | Productive-use applications | Black-Afrika + WARENA | Agriculture, water, health, education and SME use-case economics | WP02–06; stakeholder demand |
| WP13 | Finance and cooperative models | Black-Afrika | Capex/opex, lifecycle cost, affordability, governance, tariffs, reserves and procurement model | WP02–12 |
| WP14 | Skills and research institutions | Black-Afrika + specialist leads | Competency map, training pathways, apprenticeships and operator succession | WP01, WP11 |
| WP15 | Environmental and social safeguards | Black-Afrika | E&S screening, climate/water/materials, land, labour, consent and grievance plan | Before site/pilot decision |
| WP16 | Public engagement and creative translation | GENJE + Gallery | Accessible explainers, consented assets, provenance and publication approvals | Reviewed source material |
| WP17 | Independent assurance and evaluation | Black-Afrika with independent reviewers | Gate reviews, evaluation protocol, findings and corrective actions | Evidence from all relevant WPs |

## 2. Staged roadmap

Time bands below are planning estimates, not commitments. They start only when a named owner, resources and access to required evidence exist.

| Stage | Indicative window | Main work | Exit test |
|---|---|---|---|
| S0 Mobilise | Weeks 0–2 | Confirm governance, scope, repository authority, owners, evidence and conflicts | Approved research mandate and register |
| S1 Baseline | Weeks 2–8 | Country data, source register, legal map, demand and gap analysis | Reconciled baseline; unknowns visible |
| S2 Discover | Weeks 4–10 | Community, utility, regulator, county, worker, research and industry discovery | Documented needs and participation record |
| S3 Compare | Weeks 8–14 | Reference architectures, alternatives, lifecycle cost, risks and safeguards | Comparable options with assumptions |
| S4 Qualify | Weeks 12–20 | Engineering, legal, safety, privacy, procurement, funding and operator review | Readiness dossier and independent review |
| S5 Decide | After S4 | Go / revise / stop decision for each pilot | Signed decision record; approvals and funding |
| S6 Demonstrate | Only after separate approval | Bounded implementation and monitoring | Commissioning and operating evidence |
| S7 Evaluate | After sufficient operation | Independent technical, economic, social and environmental evaluation | Published results and limitations |
| S8 Replicate or stop | After S7 | Adapt, scale, redesign or close | Explicit scale/stop decision |

## 3. Pilot portfolio (options only)

1. **Critical-load resilience:** a facility with measured load and clear operator, such as a health, water, education or productive-use site. Assess grid support, generation, storage and safe transfer/islanding where permitted.
2. **Productive-use cooperative energy:** a member-governed service for a defined group, compared against grid improvements, demand response, shared storage and mini-grid alternatives.
3. **Cooperative communications:** a lawful local network with documented backhaul, power, spectrum, operator, service limits and continuity.
4. **Local-first data and compute:** a low-risk use case using public or synthetic data first, with custody, access, retention, backup and exit defined.
5. **Federated-learning experiment:** controlled comparison of Flower and alternatives using public/synthetic data; no assumption of privacy or production readiness.
6. **Civilian nuclear readiness study:** desk-based policy and institutional research only; no reactor design, site selection, procurement or construction under this programme.

No candidate site, technology, vendor, battery capacity, nuclear technology, operator or financing partner is selected by this register.

## 4. Gate criteria

Before any pilot procurement:
- demonstrated need and measured baseline;
- accountable operator and asset owner;
- community participation and rights/consent record;
- lawful site access, licences, permits and utility interfaces;
- engineering design and competent professional sign-off;
- safety, environmental and social assessment;
- data protection and cybersecurity assessment where relevant;
- transparent procurement, conflict declarations and value-for-money review;
- lifecycle budget, financing and replacement reserve;
- maintenance, spares, skills and service-level plan;
- interoperability, portability and vendor-exit plan;
- incident response, grievance and stop-work mechanism;
- evaluation design and independently reviewable acceptance criteria.

A pilot may scale only after the operating evidence meets predeclared criteria and an independent review recommends scale.

## 5. Lifecycle costing

All options use common boundaries and disclose:
- capital expenditure, financing, taxes, duties and foreign exchange;
- operating expenditure, staffing, utilities, connectivity and consumables;
- maintenance, insurance, spares, downtime and service interruptions;
- battery, inverter, electronics and infrastructure replacement;
- land, wayleave, permits and safeguards;
- materials, recycling, waste and decommissioning;
- residual value, project life, discount rate and inflation assumptions;
- affordability and distributional effects;
- cost per reliable service-hour, delivered kWh or user served, as appropriate.

Show base, downside and upside sensitivities. Separate grants/subsidies from underlying resource cost. Do not compare technologies with different reliability, lifetimes or cost boundaries without explicit adjustment.

## 6. Stop / pause conditions

Pause or stop if legal authority is absent, safety controls fail, community rights are breached, material data is unlawfully processed, funding or cost assumptions become untenable, procurement integrity is compromised, operator capacity is absent, or the claimed benefit cannot be evidenced.

## 7. Reporting cadence

Maintain a monthly work-package status snapshot while active, a quarterly programme assurance review, and an annual public report where publication is lawful and safe. Every report identifies owner, reporting period, evidence, changes, risks, decisions and next gate.
