# Kenya Energy & Data Self-Determination: Country Baseline and Pilot-Design Workplan

**Programme:** Energy & Data Self-Determination Programme  
**Document status:** Phase 1 research and implementation workplan; proposed, not ratified  
**Version:** 0.1 · 30 December 2026  
**Parent authority:** [Energy & Data Self-Determination Programme](../../ENERGY-DATA-SELF-DETERMINATION-PROGRAMME.md)  
**Geographic scope:** Republic of Kenya, with regional interfaces documented separately  
**Evidence rule:** A published plan is evidence of an institution's stated plan, not proof of financing, construction, commissioning, operational performance or public consent.

---

## 1. Purpose and decision sought

Translate the programme charter into a country-specific evidence base and a set of bounded, independently reviewable pilot options. This document does **not** select a technology vendor, site, nuclear pathway, battery size, network operator, project financier or deployment partner.

The immediate decision is to authorise research and stakeholder discovery—not construction or procurement.

### Phase 1 outcomes

1. A versioned Kenya country baseline with source dates, definitions, gaps and confidence levels.
2. A legal and institutional map identifying competent authorities and approval pathways.
3. Demand and service profiles for candidate critical loads, including household, health, education, productive and industrial use cases.
4. Comparative reference architectures for grid strengthening, distributed generation, storage, cooperative communications and local-first data/compute.
5. Lifecycle cost models with transparent assumptions, sensitivity analysis and affordability analysis.
6. A shortlist of pilot concepts with explicit inclusion, safety, rights, procurement and exit criteria.
7. A go / revise / stop decision record for each proposed pilot.

## 2. Initial Kenya evidence baseline

The following are sourced starting points, not a complete national assessment. All quantitative figures must be rechecked against the latest primary dataset before use in a business case.

### 2.1 Electricity system

- EPRA's Biannual Energy & Petroleum Statistics Report for the first half of FY 2024/25 reports **3,811.6 MW total installed capacity** at 31 December 2024, including grid-interconnected, captive and off-grid capacity. Its table reports 3,192 MW interconnected capacity and 574.6 MW captive capacity. These categories must not be conflated with effective capacity or dependable output. Source: [EPRA Biannual Energy & Petroleum Statistics Report FY 2024/25](https://epra.go.ke/sites/default/files/2025-03/Bi-Annual%20Energy%20%26%20Petroleum%20Statistics%20Report%202024_2025.pdf).
- KETRACO's **Transmission Master Plan 2026–2045** reports a record peak demand of 2,444 MW in January 2026, more than 10 million connected households and electricity access above 76%. It also describes grid-interconnected capacity of 3,192 MW and identifies voltage instability, technical losses, overloaded corridors (especially in the west) and variable-renewable integration as challenges. These are KETRACO's published planning-baseline statements and should be reconciled with EPRA, system-operator and utility data. Source: [KETRACO Transmission Master Plan 2026–2045](https://www.ketraco.co.ke/sites/default/files/downloads/Transmission_Masterplan_2026-2045.pdf).
- The same KETRACO plan describes 24 active and 116 planned transmission projects, a stated total investment requirement of USD 5.3 billion, USD 350 million secured and a USD 4.95 billion financing gap. These are plan figures, not a verified funding or delivery schedule. They require project-by-project validation.
- KETRACO's mandate includes planning, constructing, operating and maintaining high-voltage transmission infrastructure and regional interconnectors. Distribution, retail supply, generation, regulation and transmission are distinct functions and must be mapped to their respective institutions. Source: [KETRACO — Our Organisation](https://www.ketraco.co.ke/about-us/our-organization).

**Required data extraction:** hourly and seasonal demand; peak and minimum demand; generation availability and curtailment; reserve margins; transmission constraints; outage frequency and duration by region/customer class; SAIDI, SAIFI and CAIDI; technical and commercial losses; tariff components; connection costs; captive generation; mini-grid and off-grid performance; industrial load profiles; and planned project status.

### 2.2 Transmission and regional interconnection

The KETRACO 2026–2045 plan is the current strategic transmission reference identified in this initial scan. Its own disclaimer states that the plan is dynamic, that cost estimates are indicative and that future investments remain subject to feasibility studies and the public capital-investment and procurement processes. The programme must therefore avoid treating map lines, project lists or forecast demand as completed infrastructure.

Research must distinguish:
- national transmission from distribution and customer-side systems;
- technical transfer capacity from actual scheduled and delivered power;
- interconnector capacity from dependable imports;
- planned route from secured wayleave, environmental approval and commissioned asset;
- grid reinforcement from generation additions and storage.

### 2.3 Communications and digital access

The Communications Authority of Kenya publishes quarterly sector statistics, including Q1 FY 2026/27 and earlier quarters. These should be extracted as a time series rather than using one headline internet-penetration figure. Source: [Communications Authority — Sector Statistics](https://www.ca.go.ke/statistics).

**Required data extraction:** coverage by technology and county; active subscriptions versus unique users; fixed broadband availability and price; mobile data affordability; quality and uptime; spectrum and licensing conditions; fibre backhaul; rural/remote coverage; device access; power availability at network sites; public access points; and outage/degradation reporting.

Do not equate SIM subscriptions, registered connections, internet subscriptions, coverage, unique people and meaningful connectivity.

### 2.4 Data protection and cross-border processing

The Office of the Data Protection Commissioner published 2026 Guidance Notes for Cross-border Data Transfers. The guidance describes the Data Protection Act 2019 and the 2021 General Regulations as the governing framework and addresses lawful transfer conditions, safeguards, adequacy, necessity, consent, onward transfers, localisation, data-subject rights, impact assessments and transfer documentation. Source: [ODPC — Guidance Notes for Cross-border Data Transfers (2026)](https://odpc.go.ke/wp-content/uploads/2026/09/ODPC-%E2%80%93-Guidance-Notes-for-Cross-border-Data-Transfers.pdf).

The programme must not reduce data sovereignty to a blanket requirement that every dataset be hosted inside Kenya. Each use case needs a documented lawful basis, purpose, data minimisation, roles, security controls, transfer analysis, retention and rights process. Critical-infrastructure classification and sector-specific obligations require separate legal review.

### 2.5 Civilian nuclear energy

NuPEA's published mandate under the Energy Act 2019 includes promoting and implementing Kenya's nuclear power programme, energy research, public education, roadmap development, human-resource capacity, site identification and collaboration on the legal and regulatory framework. Source: [NuPEA — Our Mandate](https://www.nuclear.co.ke/about-us/our-business/).

KETRACO's transmission master plan includes a planned nuclear plant in its generation-planning assumptions. This is evidence of a planning assumption in that document—not evidence that a site, technology, financing, licence, construction contract or commissioning date has been approved. Nuclear research must separately identify the promoter, independent regulator, operator, safeguards obligations, emergency-management institutions and public-participation process. No nuclear pilot or deployment is authorised by this programme.

## 3. Evidence protocol

Every material statement in the country baseline must carry one of these labels:

| Label | Meaning | Minimum evidence |
|---|---|---|
| FACT | Directly established and bounded statement | Primary record or independently corroborated evidence |
| SOURCED CLAIM | Statement made by an identifiable source | Citation, date, source type and attribution |
| PROPOSAL | Suggested course of action | Rationale, alternatives and assumptions |
| EXPERIMENT | Bounded test not yet validated | Protocol, consent, risks and stop conditions |
| IMPLEMENTED | Work has been carried out | Commit, build, installation or operating record |
| VALIDATED | Tested against defined criteria | Test method, results, reviewer and limitations |
| DEPLOYED | In operational use | Responsible operator, scope, date and service evidence |
| UNKNOWN | Evidence unavailable or unresolved | Explicit gap owner and closure method |

For quantitative claims record: unit; geography; period; denominator; collection method; revision date; uncertainty; source URL; access date; and whether values are measured, estimated, modelled or forecast. Preserve source snapshots and hashes where lawful.

No secondary article should override an available primary regulator, utility, statutory or official statistical source without a documented reason. Conflicting sources must be retained in a discrepancy log, not silently averaged.

## 4. Work packages and repository responsibilities

| ID | Work package | Lead repository | Required output |
|---|---|---|---|
| K01 | National energy, demand and grid baseline | Black-Afrika | Source-backed country baseline and gap register |
| K02 | Critical-load and 48-hour autonomy modelling | WARENA-Digital | Load survey protocol, sizing workbook/model and safety requirements |
| K03 | Grid, microgrid and storage architectures | WARENA-Digital | Alternatives analysis, single-line concepts and protection/interface requirements |
| K04 | Cooperative connectivity and local services | WARENA-Digital | Connectivity baseline, network architecture and lawful operating model |
| K05 | Data governance and jurisdiction | Black-Afrika + IKAI | Legal map, data-flow register, privacy impact template |
| K06 | Federated learning and local compute evaluation | IKAI-Reflective-Computing | Reproducible experiment protocol and Flower evaluation |
| K07 | Civilian nuclear governance and readiness | Black-Afrika | Independent legal, safety, institutional and economic assessment |
| K08 | Territorial integrity and regional systems | Black-Afrika | Primary-law and regional-agreement research note |
| K09 | Skills, maintenance and productive capacity | WARENA-Digital + Black-Afrika | Skills, supply-chain and local-maintenance gap analysis |
| K10 | Public explanation and creative outputs | GENJE-Digital-Natives | Accessible explainers grounded in reviewed findings |
| K11 | Asset provenance and consent | Gallery | Rights, provenance, consent and publication records |

NAKEBUSEN is not a programme procurement channel or project operator. Any future commercial relationship requires a separate, explicit decision and must preserve the canonical boundary that ONLY NAKEBUSEN TRANSACTS commercially.

## 5. Pilot concept portfolio — options to assess, not approvals

### P-A: Critical-load resilience

Assess a facility-scale system combining the existing grid, rooftop or nearby generation where suitable, storage, protection, monitoring and a safe transfer/islanding design where permitted. Candidate use cases may include a clinic, water pumping site, school, community facility or small productive enterprise. Selection must follow measured load and stakeholder discovery, not assumptions about a named site.

### P-B: Productive-use energy cooperative

Assess whether a member-governed energy service could improve reliability and productive use for a defined group of small businesses or agricultural processors. Compare grid service improvements, demand management, shared storage, captive generation and mini-grid options. Define tariff, consumer protection, ownership, maintenance and dispute-resolution models before recommending a cooperative structure.

### P-C: Local-first cooperative communications

Assess resilient connectivity for a defined campus, settlement or cooperative: lawful backhaul, Wi-Fi distribution, local DNS and caching, local service availability, backup power, security operations and an accountable operator. Mesh networking is an option only where a measured topology and spectrum/regulatory analysis justify it.

### P-D: Community-controlled data and compute

Assess a small, non-sensitive, opt-in use case for local data custody, reproducible compute, backup and service continuity. Prefer synthetic or public data for initial experiments. Document data controller/processor roles, lawful basis, access, retention, transfer, incident response and exit/portability.

### P-E: Federated learning research

Run a controlled, non-production comparison of centralised and federated training using public or synthetic datasets. Flower is an evaluation candidate, not a predetermined platform choice. Compare model utility, communication volume, energy, compute, failure recovery and attack surfaces. No personal or sensitive participant data is required for the first experiment.

### P-F: Civilian nuclear readiness research

Conduct a desk-based national readiness and options assessment only. Do not design, site, procure or construct a reactor under this workplan. Examine independent regulation, safeguards, safety, emergency preparedness, waste, decommissioning, grid suitability, financing, workforce, public consent, alternatives and opportunity cost.

## 6. Common pilot selection and acceptance gates

Score candidate pilots transparently against:
- demonstrated local need and measurable service deficit;
- community request, participation and governance legitimacy;
- technical suitability and compatibility with existing systems;
- lifecycle affordability and distributional impact;
- safety, environmental and climate risks;
- lawful approvals, land/wayleave and rights;
- local skills, spares, repairability and operator capacity;
- open standards, interoperability and exit from vendors;
- privacy, security and data minimisation;
- credible baseline, monitoring and independent evaluation.

A pilot cannot proceed to procurement until the responsible entity, site rights, approvals, funding, total cost of ownership, safety case, maintenance plan, data governance, procurement integrity, community agreement and exit plan are documented. A pilot cannot scale until performance is independently evaluated against predeclared acceptance criteria.

## 7. Technical modelling requirements

### 7.1 48-hour critical-load model

Do not size from a single nameplate wattage. Collect interval load data and classify loads as critical, deferrable or non-essential. Report:

- energy delivered to loads over the autonomy window;
- battery usable capacity at beginning and end of life;
- depth-of-discharge and reserve policy;
- inverter efficiency, surge rating and conversion losses;
- temperature and degradation assumptions;
- charge power, solar yield by season and backup sources;
- protection, earthing, fire safety and ventilation;
- islanding, anti-islanding, synchronisation and reconnection;
- replacement, recycling and end-of-life cost.

For a constant 1 kW load, 48 hours represents 48 kWh delivered to the load before losses and reserves. This arithmetic is not a battery procurement specification.

### 7.2 Grid and storage comparison

Compare central-grid reinforcement, distributed PV plus storage, hybrid systems, demand response, microgrids and other credible alternatives on a common basis: reliability contribution, lifecycle cost, grid services, land, materials, import dependence, local skills, emissions, safety, resilience and end-of-life.

### 7.3 Cooperative communications

Model real throughput, latency, coverage, interference, backhaul dependency, power draw, battery backup, equipment lifecycle, spectrum permissions, cybersecurity, local service continuity and operator economics. Do not promise internet service during an upstream outage unless the service is genuinely local and its limits are explicit.

### 7.4 Local compute and federated AI

Record hardware, operating system, package set, code revision, model/dataset version, configuration, random seeds where applicable, training schedule, network traffic, energy, metrics and test environment. Evaluate centralised, local-only and federated designs against the same task and baseline. Document coordinator trust, poisoning, inference leakage, update privacy, secure aggregation and participant withdrawal. Flower does not itself guarantee privacy or decentralisation.

## 8. Cost model requirements

Every candidate must publish a reproducible model with:
- capital expenditure and financing assumptions;
- operating expenditure, staffing and connectivity;
- fuel, electricity and demand charges where relevant;
- battery/inverter replacement and degradation;
- maintenance, spares, insurance and downtime;
- land, wayleave, permits and environmental/social safeguards;
- taxes, duties, foreign exchange and inflation assumptions;
- end-of-life, recycling and decommissioning;
- cost per delivered kWh, critical service-hour or user served, as applicable;
- sensitivity cases for exchange rate, utilisation, demand growth, component price and financing cost.

Show nominal and real values, currency/date, discount rate, project life and residual value. Do not compare technologies using different lifetimes, boundaries or reliability assumptions. Separate public subsidy from underlying resource cost.

## 9. Research sequence and decision gates

| Gate | Indicative sequence | Exit condition |
|---|---|---|
| G0 — Scope | Weeks 0–2 | Named research lead, scope, conflicts and evidence plan |
| G1 — Baseline | Weeks 2–6 | Source register, national and county data, gap/discrepancy log |
| G2 — Discovery | Weeks 4–8 | Documented stakeholder interviews and candidate use cases |
| G3 — Feasibility | Weeks 7–12 | Alternatives, technical models, legal review and cost model |
| G4 — Pilot readiness | Weeks 10–16 | Site, owner, approvals, funding, safety and evaluation plan |
| G5 — Decision | Weeks 16–18 | Independent review and go / revise / stop record |
| G6 — Evaluation | Only after separate approval | Published results, limitations and scale decision |

These are planning intervals, not delivery commitments. Actual dates depend on access to source data, stakeholders, expertise, funding and approvals.

## 10. Governance, safety and stop conditions

- No work on live electrical infrastructure without the asset owner's written authority and competent licensed professionals.
- No battery, inverter, protection, earthing or islanding installation without engineering design, applicable approvals and commissioning tests.
- No spectrum use, public telecommunications service or interconnection without required licences and permissions.
- No collection of personal data without documented lawful basis, transparency, minimisation, security and rights processes.
- No real-person federated-learning experiment without ethics review where applicable, consent/authority, security analysis and withdrawal arrangements.
- No nuclear engineering, site selection or deployment decision by this programme; defer to statutory institutions and independent competent regulators.
- No land access, wayleave, construction or resettlement without lawful process, environmental/social assessment and affected-community participation.
- Stop work if safety controls fail, consent is withdrawn where required, unlawful processing is identified, funding assumptions become materially false, or evidence cannot support the stated benefit.

## 11. Immediate research backlog

1. Download and reconcile the latest EPRA annual and quarterly electricity statistics against KETRACO's 2026–2045 plan.
2. Extract county-level reliability and outage data, and identify where public data is unavailable.
3. Retrieve the latest CA sector-statistics report and build a connectivity/affordability time series.
4. Build a legal register covering Energy Act, electricity licensing, mini-grid rules, electrical safety, environmental assessment, land/wayleave, telecom licensing, data protection, cybersecurity and public procurement.
5. Obtain public versions of the current generation expansion / least-cost planning documents and reconcile demand assumptions.
6. Review NuPEA's current nuclear programme progress reports and the independent nuclear regulatory framework; distinguish programme promotion from independent regulation.
7. Identify candidate critical-load categories and create a field-survey instrument before naming sites.
8. Build a common lifecycle-cost model and a version-controlled assumptions register.
9. Draft a stakeholder map and engagement protocol that includes affected communities, utilities, regulators, county governments, technical institutions, workers and civil society.
10. Produce an initial pilot shortlist only after the above evidence gates.

## 12. Source register

| Source | Use | Limitation |
|---|---|---|
| [EPRA Biannual Energy & Petroleum Statistics Report FY 2024/25](https://epra.go.ke/sites/default/files/2025-03/Bi-Annual%20Energy%20%26%20Petroleum%20Statistics%20Report%202024_2025.pdf) | Electricity capacity, generation, reliability, tariffs and energy statistics | First-half FY 2024/25 snapshot; update required |
| [KETRACO Transmission Master Plan 2026–2045](https://www.ketraco.co.ke/sites/default/files/downloads/Transmission_Masterplan_2026-2045.pdf) | Transmission planning, demand projections, grid constraints and investment programme | Strategic plan; forecasts and costs are subject to revision and implementation approvals |
| [KETRACO — Our Organisation](https://www.ketraco.co.ke/about-us/our-organization) | Transmission mandate and institutional boundary | Does not describe every electricity-sector actor |
| [Communications Authority — Sector Statistics](https://www.ca.go.ke/statistics) | Quarterly telecom market and service statistics | Provider returns; interpret definitions and reporting caveats |
| [ODPC — Guidance Notes for Cross-border Data Transfers (2026)](https://odpc.go.ke/wp-content/uploads/2026/09/ODPC-%E2%80%93-Guidance-Notes-for-Cross-border-Data-Transfers.pdf) | Personal-data transfer safeguards and compliance framework | Guidance complements, does not replace, legislation or legal advice |
| [NuPEA — Our Mandate](https://www.nuclear.co.ke/about-us/our-business/) | Statutory programme responsibilities | Agency mandate is not independent evidence of project readiness or safety approval |

**Source access date:** 30 December 2026. Recheck source availability, revisions and latest releases before formal publication.

---

## 13. Status and next review

**Current status:** Workplan drafted. No country baseline has yet been fully reconciled; no pilot has been selected; no cost estimate is approved; no procurement or deployment is authorised.

**Next review:** After G1 evidence extraction and stakeholder discovery. Update version, source register, evidence grades, unresolved gaps, reviewer and decision record.

**Programme boundary:** Research and pilot design build sovereign capability only when they remain lawful, safe, transparent, interoperable, locally maintainable and accountable to the people affected.
