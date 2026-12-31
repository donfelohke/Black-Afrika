# Initial Claim Register — Source-Page Facts

**Status:** INITIAL EXTRACTION / BOUNDED CLAIMS.  
**Reviewed:** 2026-10-26; identifier collision corrected 2026-12-30.  
**Scope:** These records capture a small number of claims visible on official project/standards/statistics landing pages. They do not constitute full-document review or a comprehensive literature review. Re-check the source before using a claim in a public-facing decision.

## CLM-0001 — Definition of a reproducible build

- **Claim:** The Reproducible Builds project defines a reproducible build in terms of the same source code, build environment, and instructions allowing another party to recreate bit-for-bit identical copies of the specified artefacts.
- **Source:** [Reproducible Builds — Definition](https://reproducible-builds.org/docs/definition/)
- **Source type:** Project technical documentation.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** This records the definition, not evidence that any WARENA build is reproducible. A project claim still needs a named artefact, pinned inputs, and independent output comparison.
- **Next check:** Apply the definition to one explicitly scoped build and record source revision, environment, instructions, artefact hash, and independent rebuild result.

## CLM-0002 — WCAG 2.2 publication status

- **Claim:** W3C identifies WCAG 2.2 as a W3C Recommendation dated 12 December 2024.
- **Source:** [W3C — WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- **Source type:** Standards publication.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** Publication status does not establish that the NAKEBUSEN website or any other page conforms to WCAG. Conformance requires criterion-level evaluation of the relevant content and interactions.
- **Next check:** Choose a target conformance level and document keyboard, focus, contrast, responsive, and assistive-technology testing for the deployed site.

## CLM-0003 — NIST SSDF publication metadata

- **Claim:** NIST SP 800-218, Secure Software Development Framework (SSDF) Version 1.1, is a recommendation framework for mitigating software vulnerability risk; the NIST publication page lists its publication date as February 2022.
- **Source:** [NIST SP 800-218 final publication](https://csrc.nist.gov/pubs/sp/800/218/final)
- **Source type:** Government technical publication.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** This does not prove that any repository follows SSDF or is secure. The framework must be mapped to project scope, and current revisions should be checked before formal adoption.
- **Next check:** Select applicable practices and link each to a real workflow, repository control, test, or documented gap.

## CLM-0004 — OWASP ASVS release metadata

- **Claim:** The OWASP ASVS project page lists version 5.0.0 as a stable release published on 30 May 2025.
- **Source:** [OWASP Application Security Verification Standard](https://asvs.owasp.org/)
- **Source type:** Community-maintained security verification standard.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** Version metadata is not an assessment of any application. Requirements must be selected and tested in the relevant threat model.
- **Next check:** Pin the version and map relevant requirements to the public site or any future application before claiming a security review.

## CLM-0005 — Kenya Economic Survey 2026: headline real GDP growth

- **Claim:** The KNBS 2026 Economic Survey landing page reports that Kenya's real GDP grew by 4.6% in 2025, compared with 4.7% in 2024.
- **Source:** [KNBS — 2026 Economic Survey](https://www.knbs.or.ke/reports/2026-economic-survey/)
- **Source type:** Official national statistical publication landing page.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL; TABLE-LEVEL REVIEW PENDING.
- **Scope/limits:** This is a national headline statistic, not a measure of the local beauty-services or small digital-services market in Eldoret or Lodwar. It must not be used as a proxy for local demand or TAM.
- **Next check:** Inspect the relevant report/table for definitions and revisions; seek local, sector-specific data and label any market-size assumptions separately.

## CLM-0006 — Kenya data-protection law exists as a statutory framework

- **Claim:** The Office of the Data Protection Commissioner lists the Data Protection Act, 2019, and related regulations among Kenya's data-protection legal instruments.
- **Source:** [ODPC — Data Protection Laws in Kenya](https://www.odpc.go.ke/data-protection-laws-kenya/)
- **Source type:** Official regulator index.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL.
- **Scope/limits:** The index is not a complete legal analysis. It does not by itself determine which duties apply to a specific operation, nor does it establish compliance.
- **Next check:** Review current legal texts and relevant regulations before making a compliance decision; document the actual data flow and purpose.

## CLM-0007 — IKAI's current documented agenda is a set of research questions

- **Claim:** The current IKAI research agenda labels its questions as candidate questions rather than completed research findings.
- **Source:** [IKAI research agenda](https://github.com/donfelohke/Ikai/blob/main/docs/research-agenda.md)
- **Source type:** First-party project documentation.
- **Editorial status:** VERIFIED AS A STATEMENT IN THE REFERENCED PROJECT DOCUMENT.
- **Scope/limits:** A repository's own statement is evidence of declared project status, not independent validation of its privacy or technical properties.
- **Next check:** Link any future claim about a prototype or experiment to a specific commit, protocol, observed test, and limitation record.

## CLM-0008 — Project documentation is not independent implementation evidence

- **Claim:** A README or proposed runbook establishes what a project documents or intends, but cannot alone establish that a capability has been deployed, tested, or independently reproduced.
- **Sources:** [WARENA architecture](https://github.com/donfelohke/WARENA/blob/main/docs/architecture.md); [Reproducible Builds definition](https://reproducible-builds.org/docs/definition/)
- **Source type:** Methodological rule derived from the corpus's evidence policy and reproducible-build definition.
- **Editorial status:** INTERPRETATION / GOVERNANCE RULE.
- **Rationale:** The first source describes an evidence discipline; the second defines a specific reproducibility test. The conclusion is a rule for how the corpus should evaluate claims, not a quotation from either source.
- **Scope/limits:** Different claims require different evidence. A file existence check, build, deployment, and recovery test establish different things.
- **Next check:** Apply a claim-specific evidence checklist in each specialist repository.

## Editorial rules for this register

- “Verified at source-page level” means the stated metadata or wording was visible on the cited page during this screening pass; it does not mean the full underlying document was read.
- Use the exact source version and date when a source is versioned or legally consequential.
- Keep source claims separate from local observations and recommendations.
- If a source changes, re-check the record and update the review date.
- Do not convert a source-page fact into an unsupported local-market, product-performance, legal-compliance, or implementation claim.


## CLM-0009 — Omarchy v4.5.0 release and project-reported activity
- **Claim:** Omarchy v4.5.0 was published on 2026-11-05. Its release notes report more than 740 merged pull requests from more than 180 contributors in twelve weeks, a traditional desktop mode alongside tiling, Apple Silicon support and 50 interface languages.
- **Source:** [Omarchy v4.5.0 release](https://github.com/omacom/omarchy/releases/tag/v4.5.0)
- **Source type:** Official software release and project-authored notes.
- **Editorial status:** VERIFIED (release metadata and release-note wording); PROJECT-REPORTED (activity metrics).
- **Scope/limits:** These metrics do not establish active users, retention, reliability, financial sustainability or a stable contributor base.
- **Next check:** Review subsequent releases and contributor/maintenance patterns over time; do not treat download or star counts as retained users.

## CLM-0010 — Omarchy Quattro consolidated desktop-shell functions
- **Claim:** Omarchy v4.0.0 describes a Quickshell-based shell consolidating multiple desktop-shell functions that were previously separate components.
- **Source:** [Omarchy v4.0.0 release](https://github.com/omacom/omarchy/releases/tag/v4.0.0)
- **Source type:** Official software release and project-authored architecture description.
- **Editorial status:** VERIFIED AS PROJECT-DOCUMENTED ARCHITECTURE.
- **Scope/limits:** The release description is not an independent benchmark of performance, fault isolation, security or maintainability.
- **Next check:** Inspect source and issue history before drawing implementation-level conclusions.

## CLM-0011 — Omaxian is an X11/XLibre and i3 port of the Omarchy shell
- **Claim:** Omaxian's official repository describes a Debian-family port using X11/XLibre and i3; the latest release endpoint checked returned v1.2.2, published 2026-11-16.
- **Source:** [Omaxian repository](https://github.com/aozora/omaxian); [v1.2.2 release](https://github.com/aozora/omaxian/releases/tag/v1.2.2)
- **Source type:** Official source repository and release metadata.
- **Editorial status:** VERIFIED (repository description and release metadata).
- **Scope/limits:** This establishes the project's declared scope and release, not WARENA compatibility, Guix packaging, hardware validation or equivalence with the original Omarchy implementation.
- **Next check:** Inspect the pinned source and file-level port notes for any implementation comparison.

## CLM-0012 — QML supports JavaScript expressions and methods
- **Claim:** Qt's QML documentation states that property bindings, signal handlers and methods can contain JavaScript expressions, with a JavaScript host environment provided by the QML engine.
- **Source:** [Qt — Integrating QML and JavaScript](https://doc.qt.io/qt-6/qtqml-javascript-topic.html)
- **Source type:** Official language/runtime documentation.
- **Editorial status:** VERIFIED AT DOCUMENTATION LEVEL.
- **Scope/limits:** QML is not equivalent to a browser-hosted web application. The claim is limited to QML's documented JavaScript integration and is used to assess WARENA's existing policy, not to make a general judgement about Qt.
- **Next check:** Evaluate the actual QML and runtime dependency graph of any candidate before proposing a policy exception.

## CLM-0013 — Guix documents system generations and rollback
- **Claim:** GNU Guix documents that system reconfiguration creates generations and that previous generations can be selected or restored; `guix describe` records Guix/channel revision information.
- **Source:** [GNU Guix manual](https://guix.gnu.org/manual/en/); [Using the Configuration System](https://guix.gnu.org/manual/en/html_node/Using-the-Configuration-System.html)
- **Source type:** Official technical manual.
- **Editorial status:** VERIFIED AT DOCUMENTATION LEVEL.
- **Scope/limits:** This does not prove that a WARENA host has been configured, rebuilt, booted or recovered. System generations do not replace backup of mutable user data or external state.
- **Next check:** Run a controlled VM reconfigure, inspect channel provenance, boot a prior generation and separately test user-data restoration before making a WARENA operational claim.


## CLM-0014 — Shared brand platform assigns specialist domain authority

- **Claim:** The canonical FELOH brand platform assigns customer-facing service facts to NAKEBUSEN, technical implementation evidence to WARENA, creative-work provenance to GENJE, reflective-computing and participant safeguards to IKAI, asset-level rights to Gallery, and shared terminology/evidence to FELOH Corpus.
- **Source:** [NAKEBUSEN × WARENA Brand Platform & Narrative Constitution](https://github.com/donfelohke/feloh-corpus/blob/main/docs/NAKEBUSEN-WARENA-BRAND-PLATFORM-2026-11-24.md).
- **Source type:** Founder-approved first-party governance document.
- **Editorial status:** VERIFIED AS AN ADOPTED GOVERNANCE STATEMENT; NOT AN EXTERNAL FACT CLAIM.
- **Scope/limits:** This records the internal authority model. It does not establish legal incorporation, contractual rights or operational compliance.
- **Next check:** Reconcile specialist READMEs and operational records against the stated authority model during future audits.

## CLM-0015 — IKAI name attribution remains unverified

- **Claim:** IKAI's current public repository note labels the proposed Turkana female-name association with “home” as unverified pending language-variety, spelling, pronunciation, morphology and community consultation.
- **Source:** [IKAI ecosystem alignment record](https://github.com/donfelohke/Ikai/blob/main/docs/ECOSYSTEM-ALIGNMENT-2026-11-24.md).
- **Source type:** First-party project documentation.
- **Editorial status:** VERIFIED AS A STATEMENT IN THE REFERENCED PROJECT DOCUMENT.
- **Scope/limits:** This records the project's stated uncertainty; it does not verify the proposed etymology.
- **Next check:** Obtain competent Turkana linguistic review and attributed community testimony before presenting the meaning as established.


## AES bounded claims — 2026-12-12

### CLM-AES-20261212-001 — The AES Confederation Treaty names three member states
- **Claim:** Article 2 of the Treaty adopted on 6 July 2024 creates the Confederation of Sahel States between Burkina Faso, the Republic of Mali and the Republic of Niger.
- **Source:** [Confederation Treaty](https://www.rtb.bf/wp-content/uploads/2024/07/Traite-portant-creation-de-la-Confederation-AES-1.pdf), Article 2; [Presidency of Faso adoption statement](https://www.presidencedufaso.bf/consolidation-de-laes-les-chefs-detat-adoptent-le-traite-portant-creation-de-la-confederation/).
- **Source type:** Primary legal instrument and official government communication.
- **Editorial status:** VERIFIED AT SOURCE-TEXT LEVEL.
- **Scope/limits:** Establishes treaty wording and named parties; it is not evidence of all subsequent implementation or performance.

### CLM-AES-20261212-002 — Treaty principles include sovereignty, solidarity and protection of populations
- **Claim:** Article 3 lists respect for sovereignty and territorial integrity, non-aggression, prohibition of coercive measures, solidarity and protection of populations' interests among the confederation's principles.
- **Source:** [Confederation Treaty](https://www.rtb.bf/wp-content/uploads/2024/07/Traite-portant-creation-de-la-Confederation-AES-1.pdf), Article 3.
- **Source type:** Primary legal instrument.
- **Editorial status:** VERIFIED AT SOURCE-TEXT LEVEL.
- **Scope/limits:** A statement of treaty principles does not demonstrate that member governments or confederal institutions have fulfilled them in practice.

### CLM-AES-20261212-003 — ECOWAS declared the withdrawal effective on 29 January 2025 and set out transitional measures
- **Claim:** ECOWAS's 29 January 2025 statement says the withdrawal of Burkina Faso, Mali and Niger became effective that day and requests continued recognition of ECOWAS-branded national documents, ETLS treatment of goods and services, and visa-free movement, residence and establishment until further notice.
- **Source:** [ECOWAS Press Statement](https://www.ecowas.int/press-statement-2/).
- **Source type:** Official regional institutional statement.
- **Editorial status:** VERIFIED AS ECOWAS'S PUBLISHED POSITION.
- **Scope/limits:** Does not independently verify how every state or border authority applied the measures, or what later changes occurred.

### CLM-AES-20261212-004 — ECOWAS appointed Lansana Kouyaté to lead negotiations with AES states
- **Claim:** ECOWAS reported on 29 March 2026 that it had appointed former Guinean prime minister Lansana Kouyaté as chief negotiator, following an appointment approved on 23 March 2026.
- **Source:** [ECOWAS appointment statement](https://www.ecowas.int/ecowas-appoints-h-e-dr-lansana-kouyate-as-chief-negotiator-to-lead-negotiations-with-the-countries-of-the-sahel-states-alliance-aes/).
- **Source type:** Official regional institutional statement.
- **Editorial status:** VERIFIED AS AN OFFICIAL APPOINTMENT ANNOUNCEMENT.
- **Scope/limits:** Does not establish the conclusion, content or implementation of negotiations.

### CLM-AES-20261212-005 — An ISS analysis described the Unified Force as 6,000-strong in March 2026
- **Claim:** An ISS analysis dated 4 March 2026 described the AES Unified Force as 6,000-strong and headquartered in Niamey.
- **Source:** [ISS, “Will the AES Unified Force succeed where the G5 Sahel failed?”](https://issafrica.org/iss-today/will-the-aes-unified-force-succeed-where-the-g5-sahel-failed).
- **Source type:** Independent policy analysis.
- **Editorial status:** ATTRIBUTED / DATE-BOUNDED REPORT.
- **Scope/limits:** Not an official current personnel return, independently audited force register or evidence of operational effectiveness. Do not repeat the figure as a current total without newer corroboration.

### CLM-AES-20261212-006 — Burkina Faso's 11 December commemoration is distinct from its independence date
- **Claim:** The Republic of Upper Volta was proclaimed on 11 December 1958; independence was attained on 5 August 1960. The 66th anniversary of the republic proclamation fell on 11 December 2024; its 68th fell on 11 December 2026. The 66th anniversary of independence fell on 5 August 2026. Thus, describing 11 December 2026 as the 66th anniversary of independence conflates the date and milestone.
- **Sources:** [APRM Burkina Faso Country Review Report](https://pap.laws.africa/akn/aa-au/doc/report/2008-05-31/aprm-country-review-report-no-9-burkina-faso/eng@2008-05-31/source.pdf); [UN Treaty Series, Upper Volta declaration](https://treaties.un.org/doc/Publication/UNTS/Volume%20375/v375.pdf).
- **Source type:** African Union peer-review report and contemporaneous international record.
- **Editorial status:** CORROBORATED HISTORICAL CHRONOLOGY.
- **Scope/limits:** Distinguishes two milestones; the historical interpretation of the wider decolonisation process requires additional primary and scholarly sources.

### CLM-AES-20261212-007 — IMF's 2026 Burkina Faso assessment is country-specific
- **Claim:** The IMF's 2026 Burkina Faso report discusses the country's macroeconomic outlook, security and humanitarian constraints, public finance and transition-related policy changes.
- **Source:** [IMF Burkina Faso 2026 Article IV / programme review](https://www.elibrary.imf.org/view/journals/002/2026/207/article-A001-en.xml).
- **Source type:** International financial institution country report.
- **Editorial status:** VERIFIED AS REPORT CONTENT; individual figures require table- and passage-level extraction.
- **Scope/limits:** Applies to Burkina Faso and the report's stated review period; must not be generalised to Mali or Niger or treated as an independent political verdict.

The AES claim set is deliberately narrow. It records legal text, institutional announcements and attributed assessments, not a comprehensive judgement of the confederation's success or failure.


## Kenya local–regional–continental geopolitical atlas — 2026-12-14

### CLM-KRCLA-20261214-001 — Kenya's Constitution assigns distinct functions to national and county governments
- Claim: The Constitution assigns foreign affairs, foreign policy, international trade, national economic policy and defence to the national government, while county functions include agriculture, county health services and local trade development. Articles 186–189 provide for allocation, transfer and intergovernmental cooperation.
- Source: Constitution of Kenya, 2010, https://kenyalaw.org/akn/ke/act/2010/constitution
- Editorial status: VERIFIED AT SOURCE-TEXT LEVEL.
- Limits: Legal allocation is not evidence of actual funding, capacity or performance.

### CLM-KRCLA-20261214-002 — Nairobi accounted for 27.4% of national gross value added in 2024
- Claim: KNBS estimates Nairobi City County's contribution at 27.4% of national gross value added in 2024, with nominal GCP of KSh 4,105.6 billion.
- Source: KNBS, Gross County Product 2025, https://www.knbs.or.ke/wp-content/uploads/2025/12/2025-Gross-County-Product.pdf
- Editorial status: VERIFIED AS KNBS PUBLISHED ESTIMATE.
- Limits: GCP is not household welfare, county revenue, poverty or income distribution; series covers 2020–2024.

### CLM-KRCLA-20261214-003 — Kenya's 2025 merchandise trade deficit was KSh 1,653.5 billion
- Claim: KNBS reports 2025 merchandise exports of KSh 967.9 billion and imports of KSh 2,772.9 billion, producing a deficit of KSh 1,653.5 billion and export/import coverage of 40.4%.
- Source: KNBS, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Editorial status: VERIFIED AS KNBS PUBLISHED FIGURES.
- Limits: Merchandise trade only; not the full current account or domestic value-added balance.

### CLM-KRCLA-20261214-004 — China was Kenya's largest listed merchandise import source in the 2025 KNBS partner table
- Claim: KNBS reports imports from China of KSh 671.2 billion in 2025, compared with KSh 324.1 billion from the UAE and KSh 293.0 billion from India.
- Source: KNBS, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Editorial status: VERIFIED AS KNBS PUBLISHED FIGURES.
- Limits: Does not identify beneficial ownership, re-export content or county-level value retention.

### CLM-KRCLA-20261214-005 — The EAC comprises eight Partner States
- Claim: The EAC page lists Burundi, DRC, Kenya, Rwanda, Somalia, South Sudan, Uganda and Tanzania; the EAC states Somalia became a full member on 4 March 2024.
- Source: https://www.eac.int/eac-partner-states/
- Editorial status: VERIFIED AS EAC PUBLISHED MEMBERSHIP LIST AT ACCESS DATE.
- Limits: Use accession instruments for legal disputes.

### CLM-KRCLA-20261214-006 — The EAC reported intra-community trade at approximately 15% of total trade in February 2026
- Claim: The EAC's 19 February 2026 statement says intra-EAC trade remained approximately 15% of total trade for more than a decade and estimates potential at 30–50% or higher.
- Source: https://www.eac.int/press-releases/157-trade/3461-eac-convenes-regional-high-level-dialogue-to-address-trade-barriers-and-advance-regional-growth
- Editorial status: VERIFIED AS ATTRIBUTED EAC STATEMENT.
- Limits: Potential range is an institutional estimate, not an observed share or guaranteed forecast.

### CLM-KRCLA-20261214-007 — Mombasa handled approximately 45.488 million tonnes of cargo in 2025
- Claim: KNBS's Economic Survey 2026, using KPA data, reports provisional 2025 total port throughput of approximately 45.488 million metric tonnes and transit throughput of 15.8799 million tonnes; Uganda accounted for 68.7% of transit traffic.
- Source: KNBS, Economic Survey 2026, https://www.knbs.or.ke/wp-content/uploads/2026/04/2026-Economic-Survey.pdf
- Editorial status: VERIFIED AS KNBS/KPA PUBLISHED PROVISIONAL DATA.
- Limits: Throughput and declared destination do not measure local value capture or household benefit.

### CLM-KRCLA-20261214-008 — Electricity imports supplied 12.19% of Kenya's total energy supplied in FY2025/26
- Claim: EPRA's Chapter 2 reports 1,913.66 GWh of electricity imports in FY2025/26 and gives components of 1,577.66 GWh from Ethiopia Electric Power, 322.06 GWh from Uganda, 6.53 GWh from Tanzania and 7.4 GWh from Ethiopian Electric Utility to Moyale (approximately 1,913.65 GWh combined). Chapter 4 of the same report instead states 1,931.72 GWh. Both passages report 12.19% of total energy supplied. The numerical discrepancy is unresolved; 1,913.66 GWh is consistent with the component breakdown, but neither figure should be treated as definitively reconciled without EPRA clarification.
- Source: EPRA, Energy & Petroleum Statistics Report 2026, https://epra.go.ke/sites/default/files/2026-09/Energy%20%26%20Petroleum%20Statistics%20Report%202026.pdf
- Editorial status: VERIFIED AS EPRA PUBLISHED STATISTICS.
- Limits: Distinguish share of total energy supplied from share of electricity imports. Cross-border supply is interdependence, not automatically vulnerability.

### CLM-KRCLA-20261214-009 — IGAD's 2026 institutional records require membership-status reconciliation
- Claim: An IGAD March 2026 strategy describes eight member states, while the September 2026 74th Extraordinary Council communiqué refers to seven member states, records Sudan's resumption of full membership in February 2026 and states five states had deposited ratifications of the 2023 Treaty, meeting the two-thirds threshold.
- Sources: https://igad.int/wp-content/uploads/2026/03/IGAD-SEP-for-AF-March-2026-Final.pdf ; https://igad.int/communique-of-the-74th-extraordinary-session-of-the-igad-council-of-ministers/ ; https://igad.int/treaty/
- Editorial status: VERIFIED THAT PUBLISHED RECORDS DIFFER; LEGAL RECONCILIATION PENDING.
- Limits: Do not choose a roster or infer effective date without authenticated treaty/depositary notice and subsequent membership instruments.

### CLM-KRCLA-20261214-010 — The African Union publishes a 55-member-state roster
- Claim: The AU's official Member States page lists 55 Member States.
- Source: https://au.int/en/AU_Member_States
- Editorial status: VERIFIED AS AU PUBLISHED MEMBERSHIP LIST AT ACCESS DATE.
- Limits: Membership, suspension, participation and recognition are distinct.

### CLM-KRCLA-20261214-011 — COMESA's 2025 Annual Report lists 21 member states
- Claim: COMESA's 2025 Annual Report describes the organisation as comprising 21 member states.
- Source: https://www.comesa.int/wp-content/uploads/2026/10/annual-report-2025-final_PRINTEC.pdf
- Editorial status: VERIFIED AS COMESA PUBLISHED ROSTER.
- Limits: Membership does not prove implementation or preference utilisation.


## Africa justice, sovereignty and self-determination — 13 December 2026

## Africa: justice, sovereignty and self-determination — claim set (13 December 2026)

### CLM-AFR-20261213-001 — African Charter Articles 19–24 provide a peoples-centred rights framework
- **Claim:** The African Charter addresses equality of peoples, self-determination, free disposal of wealth and natural resources, development, peace/security and a satisfactory environment in Articles 19–24.
- **Sources:** SRC-AFR-20261213-001.
- **Source type:** Primary regional treaty.
- **Editorial status:** VERIFIED AT TREATY-TEXT LEVEL.
- **Scope/limits:** Legal application requires interpretation, state-specific status and relevant jurisprudence; this is not legal advice.

### CLM-AFR-20261213-002 — UNGA adopted A/RES/80/250 by 123–3–52 on 25 March 2026
- **Claim:** The UN Digital Library records adoption of A/RES/80/250 by 123 votes in favour, 3 against and 52 abstentions.
- **Sources:** SRC-AFR-20261213-004.
- **Source type:** Primary UN resolution and vote record.
- **Editorial status:** VERIFIED AT OFFICIAL RECORD LEVEL.
- **Scope/limits:** The resolution is not an international court judgment, treaty or quantified compensation award.

### CLM-AFR-20261213-003 — AU reparations decade and expert machinery are active, but a final common position is still in process
- **Claim:** The AU identifies 2026–2035 as the Decade of Justice for Africans and People of African Descent through Reparations; its December 2026 joint expert meeting was working towards a Common African Position and Programme of Action.
- **Sources:** SRC-AFR-20261213-006.
- **Source type:** Official AU event record.
- **Editorial status:** VERIFIED AS AU-REPORTED INSTITUTIONAL PROCESS.
- **Scope/limits:** Do not claim a completed global fund, compensation settlement or delivered restitution programme without separate evidence.

### CLM-AFR-20261213-004 — African sovereign interest payments absorbed 24.9% of government revenue in 2024
- **Claim:** AUC/OECD reports interest payments on total sovereign debt absorbed 24.9% of African government revenue in 2024, compared with about 9.2% in 2010.
- **Sources:** SRC-AFR-20261213-007.
- **Source type:** Institutional statistical analysis.
- **Editorial status:** VERIFIED AT REPORT-SUMMARY LEVEL.
- **Scope/limits:** Continental aggregate; use country-level debt profiles for country conclusions.

### CLM-AFR-20261213-005 — UNCTAD's US$88.6bn estimate refers to capital flight in 2013–2015
- **Claim:** UNCTAD's 2020 policy brief estimated capital flight from Africa at US$88.6bn per year over 2013–2015, equivalent to 3.7% of continental GDP.
- **Sources:** SRC-AFR-20261213-008.
- **Source type:** Institutional policy brief.
- **Editorial status:** VERIFIED AS A HISTORICAL ESTIMATE.
- **Scope/limits:** It is not a measured 2026 annual illicit-financial-flow total; capital flight and IFF are not interchangeable in every context.

### CLM-AFR-20261213-006 — Africa manufacturing value added rose to US$351bn in 2025 while global shares remained small
- **Claim:** AfDB's Africa Industrialisation Index 2025 reports manufacturing value added of US$351bn in 2025, less than 2% of global manufacturing output and 1.4% of global manufacturing exports.
- **Sources:** SRC-AFR-20261213-010.
- **Source type:** Institutional report.
- **Editorial status:** VERIFIED AT REPORT-SUMMARY LEVEL.
- **Scope/limits:** Inspect underlying methodology and country tables before country-level comparison; value added growth does not establish broad-based industrial transformation.

### CLM-AFR-20261213-007 — AfCFTA entry-into-force metadata contains a date discrepancy; 50 ratification deposits were reported in September 2026
- **Claim:** The AU Assembly's 2019 operational-phase decision and WTO RTA database identify 30 May 2019 as the entry-into-force date; the current AU treaty metadata page displays 22 May 2019. The treaty provides for entry into force 30 days after the twenty-second instrument of ratification. tralac's 7 September 2026 tracker reported 50 deposits as at 4 September 2026.
- **Sources:** SRC-AFR-20261213-013; SRC-AFR-20261213-014; SRC-AFR-20261213-026; SRC-AFR-20261213-027.
- **Source type:** Primary AU treaty and Assembly decision, WTO notification record, and dated secondary tracker.
- **Editorial status:** VERIFIED DATE CONFLICT; 30 MAY 2019 SUPPORTED BY AU ASSEMBLY DECISION AND WTO RECORD.
- **Scope/limits:** Keep the AU metadata discrepancy visible until the depositary record is independently reconciled. Ratification is not implementation, preference utilisation or demonstrated impact.

### CLM-AFR-20261213-008 — World Bank's 60–64% services-trade figure is a modelled scenario
- **Claim:** The World Bank report estimates deeper services liberalisation could raise intra-AfCFTA services trade by approximately 60–64% by 2035.
- **Sources:** SRC-AFR-20261213-015.
- **Source type:** Institutional modelling and policy report.
- **Editorial status:** VERIFIED AS A MODELLED ESTIMATE.
- **Scope/limits:** Not an observed increase or guaranteed forecast; retain assumptions and model limits.

### CLM-AFR-20261213-009 — FAO estimates 309 million undernourished people in Africa in 2025
- **Claim:** FAO's SOFI 2026 statistics report 309 million undernourished people in Africa in 2025, approximately 20.0% of the population.
- **Sources:** SRC-AFR-20261213-016.
- **Source type:** Official statistical reporting.
- **Editorial status:** VERIFIED AT OFFICIAL STATISTICS SUMMARY LEVEL.
- **Scope/limits:** Undernourishment is distinct from moderate/severe food insecurity; retain the relevant indicator definition.

### CLM-AFR-20261213-010 — More than 560 million people in sub-Saharan Africa lacked electricity access in the 2026 SDG7 reporting
- **Claim:** The 2026 Tracking SDG 7 joint release reports more than 560 million people in sub-Saharan Africa without electricity and 970 million without clean cooking.
- **Sources:** SRC-AFR-20261213-017.
- **Source type:** Joint institutional statistical release.
- **Editorial status:** VERIFIED AT RELEASE LEVEL.
- **Scope/limits:** Sub-Saharan Africa scope; do not label these as all-Africa figures or conflate electricity with clean cooking.

### CLM-AFR-20261213-011 — AU AI and Data Policy frameworks establish policy direction, not proof of capability
- **Claim:** The AU published a Continental AI Strategy in August 2024 and a Data Policy Framework in July 2022.
- **Sources:** SRC-AFR-20261213-018; SRC-AFR-20261213-019.
- **Source type:** Official policy frameworks.
- **Editorial status:** VERIFIED AS POLICY PUBLICATION.
- **Scope/limits:** Publication does not establish domestic compute, data control, AI model ownership or operational capability.

### CLM-AFR-20261213-012 — Agenda 2063's 53% figure is a programme performance measure
- **Claim:** The AU Commission reported continental performance of 53% on the first Biennial Progress Report of the Second Ten-Year Implementation Plan in June 2026.
- **Sources:** SRC-AFR-20261213-020; SRC-AFR-20261213-021; SRC-AFR-20261213-022.
- **Source type:** Official plan, readout and decision record.
- **Editorial status:** VERIFIED AS AU-REPORTED PROGRAMME PERFORMANCE.
- **Scope/limits:** Not a score of sovereignty, democracy or overall development; inspect indicator definitions and country coverage.

### CLM-AFR-20261213-013 — AU's Security Council reform position calls for at least two permanent and five non-permanent African seats
- **Claim:** The AU continues to affirm the Ezulwini/Sirte Common African Position, including at least two permanent seats and five non-permanent seats.
- **Sources:** SRC-AFR-20261213-023.
- **Source type:** Official AU institutional position.
- **Editorial status:** VERIFIED AS POLICY POSITION.
- **Scope/limits:** A common position is not an adopted UN Charter amendment or a current permanent African seat.

### CLM-AFR-20261213-014 — Burkina Faso, Mali and Niger's ECOWAS withdrawal became effective on 29 January 2025
- **Claim:** ECOWAS stated that withdrawal took effect on 29 January 2025 and announced transitional arrangements for travel, trade and movement.
- **Sources:** SRC-AFR-20261213-024.
- **Source type:** Official regional organisation statement.
- **Editorial status:** VERIFIED AS ECOWAS-REPORTED LEGAL/ADMINISTRATIVE POSITION.
- **Scope/limits:** Does not by itself evaluate AES performance, the full legal consequences or subsequent bilateral/regional arrangements.

### CLM-AFR-20261213-015 — UN tax convention negotiations remained in progress after the Nairobi sixth session
- **Claim:** The sixth session ran from 30 November to 10 December 2026; stakeholder reporting records unresolved differences on selected provisions and no final convention adoption at that session.
- **Sources:** SRC-AFR-20261213-009; SRC-AFR-20261213-025.
- **Source type:** Official UN session record plus civil-society analysis.
- **Editorial status:** CORROBORATED WITH ATTRIBUTED ANALYSIS.
- **Scope/limits:** Use official revised drafts and chair/committee reports for the exact status of each article; do not present stakeholder characterisations as agreed text.



### CLM-AFR-20261213-016 — AES founding charter and confederation treaty have distinct legal milestones
- **Claim:** UN document S/2023/695 reproduces the Liptako-Gourma Charter establishing the Alliance of Sahel States between Burkina Faso, Mali and Niger. The three heads of state subsequently adopted the Treaty establishing the Confederation of Sahel States at Niamey on 6 July 2024; Article 25 provides that it enters into force on the day the last instrument of ratification is deposited.
- **Sources:** SRC-AFR-20261213-028; SRC-AFR-20261213-029; SRC-AFR-20261213-030.
- **Source type:** Treaty text and official presidential announcement.
- **Editorial status:** VERIFIED AT TREATY-TEXT AND OFFICIAL-ANNOUNCEMENT LEVEL.
- **Scope/limits:** This record does not establish the current deposit date or complete ratification status of all three states. Do not describe the treaty as in force without depositary evidence.


## The Land Before Kenya — bounded source-page claims · 11 December 2026

### CLM-LBK-20261211-001 — Namorotukunan preserves multiple Pliocene archaeological horizons
- **Claim:** A 2025 study reports three archaeological horizons at Namorotukunan (FwJj 52) with age estimates around 2.75, 2.58 and 2.44 Ma and Oldowan artefacts.
- **Source:** Braun et al. (2025), https://doi.org/10.1038/s41467-025-64244-x
- **Evidence class:** Archaeology; lithic analysis; stratigraphy/tephrochronology.
- **Editorial status:** CORROBORATED AT THE PUBLISHED STUDY LEVEL.
- **Scope/limits:** Specific excavated locality and horizons. Does not identify a modern ethnic, linguistic or political community.

### CLM-LBK-20261211-002 — Paleolake Lorenyang had a dynamic margin during the Early Pleistocene
- **Claim:** A 2026 core-based study reconstructs a dynamic lacustrine margin in the Turkana Basin between approximately 1.9 and 1.4 Ma, with repeated transgression/regression.
- **Source:** Beck et al. (2026), https://doi.org/10.1016/j.quascirev.2026.110097
- **Evidence class:** Environmental science; sedimentology; palaeolimnology.
- **Editorial status:** CORROBORATED AS THE AUTHORS' RECONSTRUCTION.
- **Scope/limits:** Core-based and model-dependent; not a complete basin-wide shoreline chronology.

### CLM-LBK-20261211-003 — Omo catchment sediment contribution to the Turkana Depression
- **Claim:** A 2026 source-to-sink study estimates that the Omo catchment supplied approximately 82–100% of sediment accumulated in the Turkana Depression over the modelled 27 Ma interval.
- **Source:** Poirier et al. (2026), https://doi.org/10.1016/j.jafrearsci.2026.106271
- **Evidence class:** Geology; sedimentology; geomorphology; landscape modelling.
- **Editorial status:** INTERPRETATION / MODEL-DEPENDENT ESTIMATE.
- **Scope/limits:** Refers to sediment contribution, not water balance, and depends on source-to-sink reconstruction assumptions.

### CLM-LBK-20261211-004 — Early Turkana pastoralists retained dietary diversity
- **Claim:** A 2026 isotopic study reports dietary diversity among the earliest Turkana pastoralists and a later shift towards more specialised diets.
- **Source:** Chritz et al. (2026), https://doi.org/10.1073/pnas.2532741123
- **Evidence class:** Bioarchaeology; stable isotopes; environmental and residue proxies.
- **Editorial status:** CORROBORATED FOR THE SAMPLED INDIVIDUALS AND AUTHORS' ANALYSIS.
- **Scope/limits:** The study analyses 111 ancient individuals across Kenya and Tanzania; findings do not establish a uniform diet for all early herders.

### CLM-LBK-20261211-005 — Turkwel assemblages show regional variability
- **Claim:** A 2026 review identifies substantial local variability in Turkwel-associated ceramics, subsistence and sites across Kenya, Uganda, Ethiopia and South Sudan, and proposes revised phases/facies.
- **Source:** Petek-Sargeant (2026), https://doi.org/10.1007/s10437-026-09658-8
- **Evidence class:** Archaeology; ceramic analysis; regional synthesis.
- **Editorial status:** INTERPRETATION / REVIEW SYNTHESIS.
- **Scope/limits:** The proposed phases, facies and historical relationships are working hypotheses; ceramic style is not an ethnic or linguistic identifier.

### CLM-LBK-20261211-006 — Medieval Swahili coast individuals show intertwined African and Asian ancestry
- **Claim:** A 2023 ancient-DNA study reports African and Asian ancestry contributions among sampled individuals from six medieval/early modern coastal towns and one inland site.
- **Source:** Wang et al. (2023), https://doi.org/10.1038/s41586-023-05754-w
- **Evidence class:** Ancient DNA; archaeology; historical context.
- **Editorial status:** CORROBORATED FOR THE SAMPLED INDIVIDUALS AND PUBLISHED MODELS.
- **Scope/limits:** Eighty individuals from specified sites; results do not define all Swahili populations, languages, cultural practices or identities.

These claims are bounded to the cited publications and their stated samples, methods and models. They do not substitute for full-text, supplementary-data or specialist review.


## CLM-0016 — Holocene humid conditions supported occupation in parts of the Sahara

- **Claim:** Palaeoclimate and archaeological evidence support substantially wetter early-to-middle Holocene conditions and human occupation in multiple parts of the present-day Sahara.
- **Sources:** SRC-AHP-001; SRC-AHP-004; SRC-AHP-005; SRC-AHP-006; SRC-AHP-007.
- **Source type:** Peer-reviewed palaeoclimate and archaeological research.
- **Editorial status:** CORROBORATED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** This is a broad regional statement. It does not mean the entire Sahara was uniformly green, continuously wet or occupied at all times.
- **Next check:** Build a region-by-region proxy and site matrix; verify chronology and exact evidence in full texts.

## CLM-0017 — The African Humid Period had regional and temporal variability

- **Claim:** The AHP and its termination were not a single uniform climatic event; proxy records show regional differences and variability, including drought episodes within broader humid intervals.
- **Sources:** SRC-AHP-001; SRC-AHP-003; SRC-AHP-004; SRC-AHP-005.
- **Source type:** Peer-reviewed palaeoclimate and geoarchaeological research.
- **Editorial status:** CORROBORATED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** The timing and magnitude of events differ by basin, proxy, dating method and region; one record cannot establish continental synchrony.
- **Next check:** Compare calibrated chronologies and proxy resolution across a western-central-eastern Sahara transect.

## CLM-0018 — Takarkori preserves a local sequence of changing environments and lifeways

- **Claim:** Published geoarchaeological and pollen research at Takarkori documents Early and Middle Holocene environmental changes and occupation by hunter-gatherer groups followed by pastoral communities.
- **Sources:** SRC-AHP-005; SRC-AHP-002.
- **Source type:** Peer-reviewed geoarchaeology, archaeobotany and ancient-genomics research.
- **Editorial status:** CORROBORATED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** This is a site-level sequence, not a template for every Saharan region. The aDNA study concerns two individuals and cannot define the full population.
- **Next check:** Review stratigraphic units, dating, faunal assemblages, sample context and genomic methods in full.

## CLM-0019 — Gobero records distinct Holocene occupation phases and arid-period abandonment

- **Claim:** The published Gobero study identifies two major occupation phases associated with humid intervals, separated by an interval of severe aridity and abandonment.
- **Sources:** SRC-AHP-006.
- **Source type:** Peer-reviewed archaeological and bioarchaeological study.
- **Editorial status:** VERIFIED AT ABSTRACT / SOURCE-PAGE LEVEL.
- **Scope/limits:** The claim concerns the Gobero site complex and the chronology proposed by that study; it does not establish a universal Saharan population replacement event.
- **Next check:** Review direct dates, site formation, burial chronology and subsequent scholarly reassessments.

## CLM-0020 — The Takarkori ancient-DNA evidence is geographically and numerically narrow

- **Claim:** The 2025 Takarkori study reports ancient genomic results from two approximately 7,000-year-old individuals, so its population-history conclusions must be bounded to the sampled context.
- **Sources:** SRC-AHP-002.
- **Source type:** Peer-reviewed ancient-genomics study.
- **Editorial status:** VERIFIED AT SOURCE-PAGE / ABSTRACT LEVEL.
- **Scope/limits:** The study does not provide a census of Green Sahara populations or establish language, ethnicity, cultural identity or modern racial classification.
- **Next check:** Review the full methods, supplementary data, ancestry models and comparative sample coverage.

## CLM-0021 — Reconstructed Saharan water networks are not proof of a specific human migration route

- **Claim:** Palaeohydrological reconstructions identify ancient watercourses and connected aquatic habitats, but archaeological corroboration is required before assigning a specific human route or migration.
- **Sources:** SRC-AHP-008.
- **Source type:** Peer-reviewed palaeohydrology and biogeography research.
- **Editorial status:** INTERPRETATION / METHOD CONTROL, grounded in the source's stated reconstruction.
- **Scope/limits:** Animal biogeography and water-network reconstruction are not direct evidence of a named human migration, language or ethnic group.
- **Next check:** Compare dated archaeological sites, mobility isotopes and route accessibility for each proposed corridor.


## Kenya–Africa Power, People and Sovereignty claims · 23 December 2026

These claims are bounded to the source passages and records listed. They do not constitute full policy, country or programme evaluations.

### CLM-POPSOV-20261223-001 — Martin Kimani's UN appointment and Sudan briefing

- **Claim:** The UN announced Martin Kimani's appointment as Assistant Secretary-General for Africa in September 2026; the UN published his open Security Council remarks on Sudan dated 21 December 2026.
- **Sources:** SRC-POPSOV-20261223-001; SRC-POPSOV-20261223-002.
- **Editorial status:** VERIFIED AT OFFICIAL SOURCE LEVEL.
- **Scope/limits:** Establishes appointment and publication of remarks, not policy effectiveness or conflict-party compliance.
- **Next check:** Compare subsequent UN reporting, Security Council products and implementation of mediation proposals.

### CLM-POPSOV-20261223-002 — UN and IGAD mediation coordination on Sudan

- **Claim:** IGAD reported convening a Third Forum of Special Envoys on 21 July 2026, involving the Quintet and other mediation actors to harmonise Sudan peace efforts.
- **Sources:** SRC-POPSOV-20261223-004.
- **Editorial status:** VERIFIED AS AN OFFICIAL INSTITUTIONAL REPORT.
- **Scope/limits:** The forum's occurrence and stated purpose do not prove that mediation became coherent or effective.
- **Next check:** Acquire meeting outcomes, follow-up records and Sudanese civilian stakeholder assessments.

### CLM-POPSOV-20261223-003 — Kenya's registered-voter baseline

- **Claim:** IEBC reported 25,442,749 registered voters as at 8 December 2026 and 3,322,291 registrations since 29 September 2025.
- **Sources:** SRC-POPSOV-20261223-007.
- **Editorial status:** VERIFIED AS IEBC-REPORTED ADMINISTRATIVE FIGURES.
- **Scope/limits:** Register totals are not turnout forecasts, party preferences or a complete assessment of registration quality.
- **Next check:** Extract county and constituency tables and compare with subsequent IEBC releases.

### CLM-POPSOV-20261223-004 — IEBC second review of party nomination rules

- **Claim:** IEBC announced on 18 December 2026 that all 105 political parties that submitted nomination rules had met the applicable requirements following its second review.
- **Sources:** SRC-POPSOV-20261223-008.
- **Editorial status:** VERIFIED AS IEBC'S REPORTED PROCEDURAL DETERMINATION.
- **Scope/limits:** Does not establish popularity, internal democratic practice, candidate eligibility or electoral success.
- **Next check:** Archive the full notice and the underlying party-specific compliance records.

### CLM-POPSOV-20261223-005 — Ghana–Burkina Faso railway and Paga inland-port proposal

- **Claim:** Ghana's Information Services Department reported that Ghana and Burkina Faso agreed to pursue a railway connection and inland port at Paga, with a letter of intent for the inland-port project.
- **Sources:** SRC-POPSOV-20261223-006.
- **Editorial status:** VERIFIED AS A GOVERNMENT ANNOUNCEMENT.
- **Scope/limits:** Does not establish completed feasibility, financing, procurement, construction or operation.
- **Next check:** Obtain signed instruments, feasibility studies, financing and procurement records.

### CLM-POPSOV-20261223-006 — Mahama's stated economic-sovereignty position

- **Claim:** Ghana's official account of Mahama's 11 December 2026 address records his call for African economic sovereignty, value addition and stronger regional industrial and infrastructure cooperation.
- **Sources:** SRC-POPSOV-20261223-005.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED SPEECH REPORT.
- **Scope/limits:** Verifies the stated position, not its implementation or economic results.
- **Next check:** Compare with budget allocations, industrial output, trade composition and programme delivery.

### CLM-POPSOV-20261223-007 — Raffinor-BF inauguration and stated capacity

- **Claim:** Raffinor-BF and Associated Press report the inauguration of Burkina Faso's first national gold refinery in September 2026 and an initial stated capacity of approximately 164 tonnes per year.
- **Sources:** SRC-POPSOV-20261223-012; SRC-POPSOV-20261223-013.
- **Editorial status:** CORROBORATED AT INAUGURATION / SPECIFICATION LEVEL.
- **Scope/limits:** Capacity is not actual throughput, certified output, net state revenue or household benefit.
- **Next check:** Obtain operating, ownership, feedstock, assay, export, tax and audit records.

### CLM-POPSOV-20261223-008 — Dissolution of political parties in Burkina Faso

- **Claim:** Reuters reported that Burkina Faso's military government approved a decree dissolving political parties on 29 January 2026; Human Rights Watch documented broader concerns about political and civic restrictions.
- **Sources:** SRC-POPSOV-20261223-010; SRC-POPSOV-20261223-011.
- **Editorial status:** CORROBORATED; legal and rights implications require continued review.
- **Scope/limits:** Attribute human-rights findings and government justifications; do not infer every reported allegation is judicially established.
- **Next check:** Obtain the decree, subsequent legislation, court records and responses from affected organisations and authorities.

### CLM-POPSOV-20261223-009 — Kenya public-debt audit source availability

- **Claim:** The Office of the Auditor-General maintains an index of public-debt audits covering domestic debt, Eurobond proceeds, commercial loans, debt servicing and external-loan contracting.
- **Sources:** SRC-POPSOV-20261223-009.
- **Editorial status:** VERIFIED AT INDEX LEVEL.
- **Scope/limits:** No audit finding is established by the index page alone.
- **Next check:** Acquire and analyse each relevant report, recommendation, management response and parliamentary follow-up.

### CLM-POPSOV-20261223-010 — Linda Mwananchi nomination-rule compliance report

- **Claim:** Capital FM reported that Linda Mwananchi Movement received IEBC compliance certification for its nomination rules ahead of the 2027 election.
- **Sources:** SRC-POPSOV-20261223-014.
- **Editorial status:** UNVERIFIED PENDING PRIMARY CERTIFICATE.
- **Scope/limits:** Secondary report only; nomination-rule compliance is not a measure of electoral support or candidate eligibility.
- **Next check:** Obtain the certificate and verify the party's legal identity and records with IEBC and the Registrar of Political Parties.



### CLM-POPSOV-20261223-011 — UN humanitarian briefing describes escalating civilian and infrastructure harm in Sudan

- **Claim:** In its 21 December 2026 Security Council briefing, OCHA reported that drone warfare was extending civilian harm beyond front lines and affecting civilian locations, essential infrastructure and humanitarian operations.
- **Sources:** SRC-POPSOV-20261223-003.
- **Editorial status:** VERIFIED AS A DESCRIPTION OF THE UN HUMANITARIAN BRIEFING; underlying incident-level attribution remains subject to verification.
- **Scope/limits:** This records what OCHA reported, not an independent adjudication of every incident or responsibility for individual attacks.
- **Next check:** Acquire linked OHCHR incident reporting, humanitarian situation reports and corroborating field documentation.


## Africa 2026 — continental strategic review claims · 24 December 2026

### CLM-AFR-20261224-001 — IMF and World Bank publish distinct 2026 Sub-Saharan Africa growth estimates
- **Claim:** The IMF October 2026 REO projects 4.5% growth for Sub-Saharan Africa in 2026; the World Bank October 2026 Africa Economic Update projects 4.3%.
- **Sources:** SRC-AFR-20261224-002; SRC-AFR-20261224-003.
- **Editorial status:** VERIFIED AS INSTITUTIONAL FORECASTS.
- **Scope/limits:** Forecasts, not actual national accounts. Preserve source, vintage, geography and assumptions; do not collapse them into a single estimate.

### CLM-AFR-20261224-002 — IMF identifies inflation and constrained fiscal buffers as material regional risks
- **Claim:** The IMF projects median inflation of 4.3% in 2026 and 5.0% in 2027, and identifies high interest burdens, low reserves in many countries and falling aid as constraints.
- **Sources:** SRC-AFR-20261224-002.
- **Editorial status:** VERIFIED AS IMF FORECAST AND RISK ASSESSMENT.
- **Scope/limits:** Regional median and institutional analysis; not a country-by-country inflation or fiscal assessment.

### CLM-AFR-20261224-003 — AfDB identifies NAFAD and a large African institutional-investor asset base
- **Claim:** The AfDB's 2026 year-end review cites approximately US$4 trillion in African institutional-investor assets and an annual development-financing gap exceeding US$400 billion; it identifies NAFAD as a principal initiative.
- **Sources:** SRC-AFR-20261224-001.
- **Editorial status:** VERIFIED AS AfDB-REPORTED ESTIMATES AND INSTITUTIONAL PROGRAMME DESCRIPTION.
- **Scope/limits:** Assets are not automatically deployable capital; financing gap is an estimate; NAFAD announcements are not proof of capital mobilisation or disbursement.

### CLM-AFR-20261224-004 — AU adopted a 2026 water and sanitation policy priority
- **Claim:** The AU designated 2026 as its Theme of the Year on sustainable water availability and safe sanitation; the Africa Water Vision 2063 and Policy provides the continental policy framework.
- **Sources:** SRC-AFR-20261224-004; SRC-AFR-20261224-005.
- **Editorial status:** VERIFIED AS OFFICIAL POLICY AND THEME.
- **Scope/limits:** Adoption and publication do not establish country implementation or service-delivery outcomes.

### CLM-AFR-20261224-005 — AU Executive Council records major water and sanitation access gaps and a financing objective
- **Claim:** EX.CL/Dec.1353(XLIX) records more than 400 million people without safe drinking water and more than 800 million without safely managed sanitation, and calls for efforts towards US$30 billion annually in climate-resilient water investment by 2030.
- **Sources:** SRC-AFR-20261224-006.
- **Editorial status:** VERIFIED AS OFFICIAL DECISION TEXT.
- **Scope/limits:** Preserve the decision's terminology and reference context. The annual financing figure is an objective, not evidence of funding mobilised.

### CLM-AFR-20261224-006 — Africa's 2026 SDG report identifies uneven and insufficient progress
- **Claim:** The 2026 Africa Sustainable Development Report focuses on SDGs 6, 7, 9, 11 and 17 and states that progress remains uneven and below the pace required to meet 2030 targets.
- **Sources:** SRC-AFR-20261224-007.
- **Editorial status:** VERIFIED AS JOINT REPORT FINDING.
- **Scope/limits:** Use underlying indicator definitions, country coverage and data vintage before reproducing numerical performance claims.

### CLM-AFR-20261224-007 — IISS reports regionalised conflicts and political-security instability
- **Claim:** The IISS 2026 regional analysis describes persistent conflict dynamics in the Great Lakes and Horn, insurgent pressure in the Sahel, and election-related instability, repression and coup events during its reporting period.
- **Sources:** SRC-AFR-20261224-008.
- **Editorial status:** VERIFIED AS ATTRIBUTED SPECIALIST ASSESSMENT.
- **Scope/limits:** Not a complete continent-wide political audit; incident-level attribution and legal status require primary corroboration.

### CLM-AFR-20261224-008 — AfDB reports an AI investment initiative and projected job potential
- **Claim:** The AfDB 2026 year-end review describes a “$10 Billion for AI” initiative, with an intended mobilisation of US$1 billion annually over ten years, deployment beginning in five countries and an expansion target of twenty countries by end-2027; it cites a potential 25 million jobs by 2035.
- **Sources:** SRC-AFR-20261224-001.
- **Editorial status:** VERIFIED AS INSTITUTIONAL PROGRAMME DESCRIPTION AND PROJECTION.
- **Scope/limits:** Do not state that the full amount has been raised, deployed or that projected jobs have been created. Verify country-level commitments, disbursements and outputs.

### CLM-AFR-20261224-009 — Bundibugyo outbreak reporting requires strict date and geography controls
- **Claim:** Africa CDC's November 2026 continental response plan and WHO's 23 October 2026 report document a Bundibugyo outbreak centred in the DRC and cases reported in other countries, including Kenya and Nigeria, at their respective reporting cut-offs.
- **Sources:** SRC-AFR-20261224-009; SRC-AFR-20261224-010.
- **Editorial status:** VERIFIED AS DATED OFFICIAL SITUATION REPORTING.
- **Scope/limits:** Does not establish each country's outbreak status on 24 December 2026. Later national Ministry of Health or Africa CDC closure notices are required before asserting outbreak termination.


### CLM-AFR-20261224-010 — Agenda 2063 first biennial STYIP report records 53% continental performance
- **Claim:** AU Executive Council EX.CL/Dec.1360(XLIX) takes note of an overall 53% performance score for the first STYIP reporting cycle and records participation by 44 Member States and five RECs.
- **Sources:** SRC-AFR-20261224-011.
- **Editorial status:** VERIFIED IN OFFICIAL AU DECISION.
- **Scope/limits:** First reporting cycle for STYIP 2024–2033; not a 2026 country score, not a uniform result across states and not a household-outcome measure. The decision also records varied progress and reporting/data limitations.

### CLM-AFR-20261224-011 — AU leadership reports partner financing of approximately 81% of programme budget
- **Claim:** The AU Commission Chairperson's 4 December 2026 PRC opening readout states that approximately 81% of the AU programme budget continues to be financed by international partners.
- **Sources:** SRC-AFR-20261224-012.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED OFFICIAL LEADERSHIP STATEMENT.
- **Scope/limits:** Not independently reconciled here to audited financial statements, budget execution, arrears, assessed contributions or earmarked funding. Do not describe as an audited ratio without that reconciliation.

### CLM-AFR-20261224-012 — AfDB's May 2026 African Economic Outlook projects 4.2% continental growth
- **Claim:** AfDB's May 2026 African Economic Outlook projects Africa-wide growth of 4.2% in 2026.
- **Sources:** SRC-AFR-20261224-013.
- **Editorial status:** VERIFIED AS AN INSTITUTIONAL FORECAST.
- **Scope/limits:** Continental coverage and May forecast vintage; distinct from October IMF/World Bank Sub-Saharan Africa forecasts.

### CLM-AFR-20261224-013 — IMF AFRREO database covers 45 African Department countries
- **Claim:** The IMF October 2026 AFRREO data mapper describes 26 macroeconomic series and coverage of 45 countries in the IMF African Department, with projections based on information available to country desks as of 1 October 2026.
- **Sources:** SRC-AFR-20261224-014.
- **Editorial status:** VERIFIED AS DATASET METADATA.
- **Scope/limits:** Not a complete 55-member AU dataset; variable definitions and country data quality may not be fully comparable.

## African Union institutional capacity claims · 26 December 2026

These bounded claims support the institutional-capacity dossier. They distinguish legal mandates, official programme descriptions, announced financing and actual implementation.

### CLM-AUIC-20261226-001 — The AU has an established continental STI strategy for 2025–2034
- **Claim:** The African Union published STISA-2034 in July 2025 as its continental science, technology and innovation strategy.
- **Sources:** SRC-AUIC-20261226-001; SRC-AUIC-20261226-002.
- **Editorial status:** VERIFIED AT OFFICIAL DOCUMENT / SOURCE-PAGE LEVEL.
- **Scope/limits:** Publication of a strategy does not establish that its programmes are financed or implemented.

### CLM-AUIC-20261226-002 — The STISA implementation platform identifies AESTIF operationalisation and an estimated US$6.8bn investment requirement
- **Claim:** The STISA implementation overview identifies an estimated US$6.8bn investment requirement and describes operationalising AESTIF as a priority in the initial implementation phase.
- **Sources:** SRC-AUIC-20261226-002.
- **Editorial status:** VERIFIED AS A PROGRAMME-PLATFORM STATEMENT.
- **Scope/limits:** The figure is an estimated requirement, not capital raised, appropriated or disbursed. AESTIF's legal status, capitalisation and grant operations remain unverified.
- **Next check:** Obtain the underlying implementation plan and AESTIF constitutive, governance and financial records.

### CLM-AUIC-20261226-003 — The AU's 0.2% import levy is an adopted financing decision, with country implementation requiring verification
- **Claim:** The AU's public financing explanation traces the 0.2% levy on eligible imports from outside the continent to the July 2016 Kigali financing decision and describes its intended contribution to operational, programme and peace-support budgets.
- **Sources:** SRC-AUIC-20261226-003; SRC-AUIC-20261226-004.
- **Editorial status:** VERIFIED AS AN AU-REPORTED DECISION AND POLICY DESIGN.
- **Scope/limits:** The existence of the decision does not establish implementation, collection or remittance in each member state.
- **Next check:** Acquire current country-by-country legal instruments, collection data and remittance records.

### CLM-AUIC-20261226-004 — AU financing figures refer to different periods and budget measures
- **Claim:** The AU financing page reports a historical average of 67% of assessed contributions collected annually and approximately 30 member states partially or completely defaulting on average; a 13 November 2026 AU readout separately reports projected 2027 member-state financing shares of approximately 99% of the operational budget, 4% of the programme budget and 12% of the peace-and-security budget, and levy implementation in 18 of 55 member states.
- **Sources:** SRC-AUIC-20261226-003; SRC-AUIC-20261226-004.
- **Editorial status:** VERIFIED AS ATTRIBUTED AU COMMUNICATIONS; FINANCIAL RECONCILIATION PENDING.
- **Scope/limits:** Historical averages, projected 2027 budget shares and a member-state implementation count are not interchangeable. The event readout is not an audited financial statement.
- **Next check:** Reconcile against approved budgets, audited statements and country remittance data.

### CLM-AUIC-20261226-005 — Article 11 of the African Youth Charter expressly addresses institutional support for youth organisations
- **Claim:** Article 11 calls for youth participation platforms and technical and financial support to build the institutional capacity of youth organisations.
- **Sources:** SRC-AUIC-20261226-005.
- **Editorial status:** VERIFIED IN THE CHARTER TEXT.
- **Scope/limits:** The provision is directed to States Parties. Country ratification and domestic implementation must be assessed separately; it does not establish that a proposed AU grant facility exists.

### CLM-AUIC-20261226-006 — The PAU Statute provides for research policy and multiple financing sources
- **Claim:** Articles 26–27 of the revised PAU Statute provide for PAU research policy aligned with AU priorities and identify Assembly appropriations, member-state and host-country contributions, grants, subventions, non-governmental contributions and tuition-related charges as financing sources.
- **Sources:** SRC-AUIC-20261226-006.
- **Editorial status:** VERIFIED IN THE STATUTE TEXT.
- **Scope/limits:** A statutory financing provision does not establish current funding sufficiency, institute-level budgets or research performance.

### CLM-AUIC-20261226-007 — AfCFTA's stated objectives include industrial development and regional value-chain development
- **Claim:** The AU's AfCFTA overview identifies industrial development through diversification and regional value chains among the agreement's objectives.
- **Sources:** SRC-AUIC-20261226-007.
- **Editorial status:** VERIFIED AS AN OFFICIAL STATEMENT OF OBJECTIVES.
- **Scope/limits:** Objectives are not evidence that regional value chains are already functioning at scale or that manufacturing outcomes have been achieved.

### CLM-AUIC-20261226-008 — AfDB's 2026 industrialisation review identifies continuing structural constraints
- **Claim:** The AfDB's 2026 Annual Development Effectiveness Review describes constraints including limited value addition, shallow capital markets, infrastructure gaps and skills shortages, while discussing support for industrial zones, SME finance, manufacturing competitiveness and digital transformation.
- **Sources:** SRC-AUIC-20261226-008.
- **Editorial status:** VERIFIED AS AN INSTITUTIONAL REPORT SUMMARY.
- **Scope/limits:** The chapter landing page is not a complete project-level evaluation or a substitute for national and sector-specific data.
- **Next check:** Review the full chapter, project tables and country-level outcome evidence.

## Africa and the international order claims · 26 December 2026

### CLM-UNAFR-20261226-001 — Nusseibeh argues for a UN partnership aligned with African ambitions
- **Claim:** In her 24 December 2026 CNBC Africa article, Lana Zaki Nusseibeh argues that the UN should act as a partner in Africa's ambitions and connect international cooperation and investment to African priorities.
- **Sources:** SRC-UNAFR-20261226-001.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED ARTICLE POSITION; ARTICLE STATISTICS NOT INDEPENDENTLY VERIFIED.
- **Scope/limits:** This records the author's argument, not proof that the UN has adopted the proposed approach or that every statistic in the article is accurate.
- **Next check:** Acquire the complete article and independently verify each demographic, economic and institutional statistic.

### CLM-UNAFR-20261226-002 — The African Model states the Common African Position on Security Council reform
- **Claim:** The African Model submitted in April 2026 calls for at least two permanent African seats, five non-permanent seats, equal prerogatives including the veto if retained, and African Union authority to select Africa's representatives.
- **Sources:** SRC-UNAFR-20261226-002.
- **Editorial status:** VERIFIED IN THE SUBMITTED AFRICAN MODEL DOCUMENT.
- **Scope/limits:** This is the African negotiating position, not an implemented change to the UN Charter or current Security Council composition.
- **Next check:** Compare the model with current intergovernmental negotiation texts, other regional models and member-state positions.

### CLM-UNAFR-20261226-003 — UN Charter amendments require the Article 108 adoption and ratification thresholds
- **Claim:** Article 108 requires adoption by a two-thirds vote of the General Assembly and ratification by two-thirds of UN members, including all permanent members of the Security Council.
- **Sources:** SRC-UNAFR-20261226-003.
- **Editorial status:** VERIFIED IN THE CHARTER TEXT.
- **Scope/limits:** The legal threshold does not predict whether the required political agreement will be achieved.

### CLM-UNAFR-20261226-004 — Resolution 2719 provides case-by-case access to assessed contributions for qualifying AU-led peace support operations
- **Claim:** Resolution 2719 provides a framework for qualifying AU-led peace support operations to access UN assessed contributions of up to 75% of annual budgets on a case-by-case basis, with the remaining resources to be jointly mobilised.
- **Sources:** SRC-UNAFR-20261226-004.
- **Editorial status:** VERIFIED IN THE RESOLUTION; IMPLEMENTATION STATUS REVIEWED THROUGH SECONDARY ANALYSIS.
- **Scope/limits:** The framework is not automatic financing for every operation. Authorisation, compliance, planning and budget conditions apply.

### CLM-UNAFR-20261226-005 — The Resolution 2719 framework had not been applied to a specific operation by the December 2026 review
- **Claim:** Security Council Report's December 2026 review states that, despite joint AU–UN preparatory work, the Security Council had not yet applied Resolution 2719's financing framework to a specific operation.
- **Sources:** SRC-UNAFR-20261226-004.
- **Editorial status:** CORROBORATED AS A DATED SECONDARY IMPLEMENTATION ASSESSMENT.
- **Scope/limits:** This is a status statement bounded to the review's publication date. It should be refreshed against the Secretary-General's 2026 report and subsequent Council decisions.

### CLM-UNAFR-20261226-006 — UN OSAA reports estimates of a US$1.6 trillion development-financing gap and US$88.6 billion in annual illicit financial flows
- **Claim:** UN OSAA's financing-for-development material reports an estimated US$1.6 trillion gap for achieving the SDGs and Agenda 2063 and cites an estimate of US$88.6 billion in annual illicit financial flows from Africa.
- **Sources:** SRC-UNAFR-20261226-005.
- **Editorial status:** VERIFIED AS FIGURES REPORTED IN UN OSAA MATERIAL.
- **Scope/limits:** These are estimates with distinct definitions, methods and reference periods; they are not audited consolidated accounts and must not be added together or treated as directly comparable.
- **Next check:** Review the underlying report and source methodology, including the reference period and coverage of the illicit-flow estimate.

### CLM-UNAFR-20261226-007 — The AU announced the Africa Think Tank Platform grant agreements in April 2026
- **Claim:** The AU Commission reported grant agreements with 13 African think tanks under a five-year US$50 million Africa Think Tank Platform funded by the World Bank Group, with US$24.2 million identified for phased disbursement.
- **Sources:** SRC-UNAFR-20261226-006.
- **Editorial status:** VERIFIED AS AN OFFICIAL AU LAUNCH ANNOUNCEMENT.
- **Scope/limits:** The announcement does not establish that all funds have been disbursed, that all outputs have been delivered or that long-term sustainability is secured.
- **Next check:** Obtain grant agreements, disbursement records, grantee outputs and independent programme evaluation.

### CLM-UNAFR-20261226-008 — Ghana announced the signing of the Accra Reset Memoranda and a requested implementation-planning process
- **Claim:** Ghana's Presidency reported that the Accra Reset Memoranda were signed on 4 December 2026, covering economic transformation, institutional capacity, global health sovereignty and human capital formation; signatories were asked to develop implementation strategies within 60 days.
- **Sources:** SRC-UNAFR-20261226-007.
- **Editorial status:** VERIFIED AS AN OFFICIAL GOVERNMENT ANNOUNCEMENT.
- **Scope/limits:** The announcement does not prove implementation, secured financing, measurable outcomes or adoption by the African Union.
- **Next check:** Obtain the memorandum text, signatory list, implementation plans, financing commitments and subsequent progress reports.

### CLM-UNAFR-20261226-009 — Nusseibeh's article is a candidate's public policy position, not an official UN statement
- **Claim:** The UN's official selection page records that the United Arab Emirates nominated Lana Zaki Nusseibeh for Secretary-General on 21 October 2026. Her CNBC Africa article should therefore be read as attributed public policy positioning by a candidate, not as an adopted UN policy or AU position.
- **Sources:** SRC-UNAFR-20261226-001; SRC-UNAFR-20261226-008.
- **Editorial status:** VERIFIED AS TO THE OFFICIAL NOMINATION; INTERPRETIVE CONTEXT FOR THE ARTICLE.
- **Scope/limits:** Nomination does not establish election, appointment, endorsement by African states or adoption of the article's proposals by the UN.
- **Next check:** Review the candidate's official vision statement, CV and campaign-financing disclosure and compare stated commitments with the article and other public statements.

## AU Studies Symposium / Johannesburg claims · 24 December 2026

### CLM-AUSYM-20261224-001 — Symposium event details

- **Claim:** APRM reports that the 4th African Union Studies Annual Symposium took place in Rosebank, Johannesburg, on 5–6 November 2026, convened by APRM with the University of Johannesburg, TrustAfrica and GIZ.
- **Sources:** SRC-AUSYM-20261224-001; SRC-AUSYM-20261224-002.
- **Editorial status:** VERIFIED AT OFFICIAL EVENT-REPORT LEVEL.
- **Scope/limits:** The concept note gives a planned 4–6 November event window; the post-event report identifies the symposium dates as 5–6 November. This does not verify the separate declaration text.
- **Next check:** Obtain event programme and final attendance/organiser record if detailed participant claims are required.

### CLM-AUSYM-20261224-002 — Symposium discussion themes

- **Claim:** APRM's post-event report identifies sustainable peace financing, African philanthropy, conflict prevention and continental/regional early-warning mechanisms as central discussion areas.
- **Sources:** SRC-AUSYM-20261224-001.
- **Editorial status:** VERIFIED AS OFFICIAL EVENT-REPORT CONTENT.
- **Scope/limits:** A topic being discussed does not establish an adopted recommendation, funding commitment or implemented mechanism.
- **Next check:** Acquire the original symposium outcome document and relevant session papers.

### CLM-AUSYM-20261224-003 — Proposed Johannesburg Consensus Communiqué

- **Claim:** APRM's post-event report says a Johannesburg Consensus Communiqué was proposed as an outcome.
- **Sources:** SRC-AUSYM-20261224-001.
- **Editorial status:** VERIFIED AS REPORT WORDING.
- **Scope/limits:** The report does not provide the text or prove adoption. It does not establish that this proposed communiqué is identical to the Johannesburg Declaration announced separately.
- **Next check:** Obtain the final text and formal adoption/publication record from the issuing institution.

### CLM-AUSYM-20261224-004 — Existing AU early-warning institutional baseline

- **Claim:** The AU PSC communiqué of its 1349th meeting (21 May 2026) situates the APRM's early-warning contribution in synergy with APSA and AGA and refers to the Continental Early Warning System under Article 12 of the PSC Protocol.
- **Sources:** SRC-AUSYM-20261224-003.
- **Editorial status:** VERIFIED AT OFFICIAL COMMUNIQUÉ LEVEL.
- **Scope/limits:** This is a pre-symposium institutional baseline. It is not evidence that the symposium created or implemented a new mechanism.
- **Next check:** Compare any acquired declaration clauses with the PSC Protocol, APRM Statute, APSA and AGA instruments; distinguish reaffirmation from new commitments.

## CLM-AFR-20261224-014 — AfDB East Africa growth estimate
- **Claim:** AfDB estimated East African growth at 6.6% in 2025 and forecast 5.9% for 2026 in its July 2026 regional outlook.
- **Source:** SRC-AFR-20261224-015.
- **Status:** SOURCE-VERIFIED / FORECAST.
- **Limits:** Do not report the 2026 forecast as an actual outcome or compare it directly with Africa-wide or Sub-Saharan Africa forecasts without geography and vintage labels.

## Epistemic sovereignty and colonial knowledge hierarchies — 25 December 2026

These claims are bounded to the sources and screening levels recorded below. They support the initial D-60 synthesis; they do not establish a complete history of colonial science or a continent-wide account of African knowledge systems.

### CLM-EPI-20261225-001 — Quijano's coloniality framework
- **Claim:** Aníbal Quijano's 2000 article analyses coloniality of power and Eurocentrism as structures whose influence can persist beyond formal colonial administration.
- **Sources:** SRC-EPI-20261225-001.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED THEORETICAL ARGUMENT.
- **Scope/limits:** The article's empirical and historical focus is Latin America. African applications are interpretive extensions requiring region-specific evidence.
- **Next check:** Compare with African decolonial scholarship and bounded national case studies.

### CLM-EPI-20261225-002 — Decolonising research methods
- **Claim:** Linda Tuhiwai Smith's *Decolonizing Methodologies* examines the relationship between imperialism and research and argues for indigenous control over research agendas and methods.
- **Sources:** SRC-EPI-20261225-002.
- **Editorial status:** VERIFIED AT PUBLISHER-METADATA / CONTENTS LEVEL.
- **Scope/limits:** Publisher metadata and contents establish the book's stated scope, not a full chapter-by-chapter assessment.
- **Next check:** Review relevant chapters and record page-level support from the consulted edition.

### CLM-EPI-20261225-003 — African indigenous-knowledge publication review
- **Claim:** A 2022 systematic and bibliometric review examined African indigenous-knowledge research from 1990 to 2020 and reported gaps in the African narrative and concentration in selected research areas and regions.
- **Sources:** SRC-EPI-20261225-003.
- **Editorial status:** VERIFIED AT ABSTRACT / ARTICLE-METADATA LEVEL.
- **Scope/limits:** Findings depend on the review's database coverage, search strategy, languages and inclusion criteria. They do not describe all African knowledge production.
- **Next check:** Reproduce the search protocol and inspect supplementary data before using quantitative results.

### CLM-EPI-20261225-004 — IPBES characterisation of indigenous and local knowledge
- **Claim:** IPBES guidance characterises indigenous and local knowledge systems as diverse, dynamic and context-grounded; it recognises that many are empirically tested, applied, contested and validated through different means.
- **Sources:** SRC-EPI-20261225-005.
- **Editorial status:** VERIFIED IN OFFICIAL INTERGOVERNMENTAL GUIDANCE.
- **Scope/limits:** The definition does not make every claim within every knowledge system empirically established, nor does it prescribe one universal validation method.
- **Next check:** Review the full methodological annex and apply its principles to one bounded African case study.

### CLM-EPI-20261225-005 — UNESCO community-led knowledge transmission
- **Claim:** UNESCO's LINKS programme describes methodologies that place research and documentation in the hands of knowledge-holding communities and supports intergenerational transmission and indigenous languages.
- **Sources:** SRC-EPI-20261225-004.
- **Editorial status:** VERIFIED AS A DESCRIPTION OF UNESCO PROGRAMME GUIDANCE.
- **Scope/limits:** Programme description is not independent evidence of the outcomes of every supported project.
- **Next check:** Select evaluated projects and review community-defined outcomes.

### CLM-EPI-20261225-006 — Kenya's statutory protections for traditional knowledge
- **Claim:** Kenya's Protection of Traditional Knowledge and Cultural Expressions Act, 2016 includes protection criteria, voluntary registration, prior informed consent, holder rights and acknowledgement provisions in sections 6–11.
- **Sources:** SRC-EPI-20261225-006.
- **Editorial status:** VERIFIED AGAINST THE ACCESSIBLE STATUTORY TEXT.
- **Scope/limits:** Does not establish the extent of implementation, enforcement, county registration or compliance in any specific case.
- **Next check:** Verify current text and regulations against Kenya Law; review county implementation records and relevant decisions.

### CLM-EPI-20261225-007 — WIPO treaty adoption and conditional entry into force
- **Claim:** WIPO member states adopted the Treaty on Intellectual Property, Genetic Resources and Associated Traditional Knowledge on 24 May 2024; its entry into force is conditional on the treaty's ratification/accession threshold.
- **Sources:** SRC-EPI-20261225-007.
- **Editorial status:** VERIFIED AT OFFICIAL WIPO SOURCE LEVEL.
- **Scope/limits:** This claim does not assert that the Treaty is currently in force in any particular jurisdiction or that it resolves all traditional-knowledge rights questions.
- **Next check:** Check the current contracting-party list, entry-into-force date and any Kenyan signature, ratification or accession record.

### CLM-EPI-20261225-008 — WHO global traditional-medicine strategy
- **Claim:** WHO's Global Traditional Medicine Strategy 2025–2034 identifies evidence, safety, regulation, integration into health systems and cross-sectoral value as strategic objectives.
- **Sources:** SRC-EPI-20261225-008.
- **Editorial status:** VERIFIED AT OFFICIAL WHO PUBLICATION-PAGE LEVEL.
- **Scope/limits:** A strategy is not proof of national adoption, clinical efficacy or implementation.
- **Next check:** Compare the strategy with African regional and national policies and measurable implementation reports.

### CLM-EPI-20261225-009 — WHO global traditional-medicine research funding estimate
- **Claim:** WHO's 16 September 2026 research-priorities publication states that traditional, complementary and integrative medicine receives less than 1% of global health research funding.
- **Sources:** SRC-EPI-20261225-009.
- **Editorial status:** VERIFIED AS A STATEMENT REPORTED BY WHO.
- **Scope/limits:** This is a global estimate, not an Africa-specific funding share; the underlying funding methodology has not been independently reproduced here.
- **Next check:** Review the publication's methods and identify Africa-specific funder and expenditure data.

### CLM-EPI-20261225-010 — Epistemic equality is not truth equivalence
- **Claim:** Fair consideration of knowledge producers does not require treating every proposition as equally supported; evaluation should use methods appropriate to the claim and disclose institutional power, context and uncertainty.
- **Sources:** SRC-EPI-20261225-001–005.
- **Editorial status:** INTERPRETATION / CORPUS METHODOLOGICAL POSITION.
- **Rationale:** This is a synthesis and normative research position, not a verbatim statement from a single source.
- **Scope/limits:** The appropriate evidence standard varies across empirical, historical, legal, ethical, cultural and spiritual questions.
- **Next check:** Test the framework against one empirical, one historical and one community-governance case study.


### CLM-UNAFR-20261227-001 — General Assembly adoption of resolution 80/250
- **Claim:** On 25 March 2026, the UN General Assembly adopted A/RES/80/250, declaring the trafficking of enslaved Africans and racialized chattel enslavement of Africans to be “the gravest crime against humanity”; the recorded vote was 123 in favour, 3 against and 52 abstentions.
- **Sources:** SRC-UNAFR-20261227-001–002.
- **Editorial status:** VERIFIED AGAINST THE ADOPTED UN TEXT AND OFFICIAL UN ADOPTION SUMMARY.
- **Scope/limits:** Quote the adopted wording precisely. The resolution does not by itself establish a court judgment, binding individual compensation entitlement or completed implementation.
- **Next check:** Track Member State implementation and the Secretary-General's report requested for the General Assembly's eighty-second session.

### CLM-UNAFR-20261227-002 — Secretary-General's call to remove barriers affecting people of African descent
- **Claim:** At the 25 March 2026 General Assembly commemoration, Secretary-General António Guterres called for the removal of persistent barriers preventing people of African descent from exercising their rights and realizing their potential.
- **Sources:** SRC-UNAFR-20261227-003.
- **Editorial status:** VERIFIED AS AN ATTRIBUTED STATEMENT IN THE OFFICIAL UN TRANSCRIPT.
- **Scope/limits:** This records the Secretary-General's statement; it does not quantify the barriers or establish the effectiveness of any policy response.
- **Next check:** Identify measurable national and regional indicators for rights, participation, discrimination and inclusive development.


## Collective Sovereignty — bounded initial claims · 30 December 2026

### CLM-CSOV-20261230-001 — Pelindaba establishes an African nuclear-weapon-free-zone treaty framework

- **Claim:** The Treaty of Pelindaba entered into force on 15 July 2009. Its Article 3 prohibits parties from researching, developing, manufacturing, stockpiling, acquiring, possessing or controlling nuclear explosive devices; Article 8 recognises peaceful nuclear science and technology subject to the treaty's safeguards and security framework.
- **Sources:** SRC-CSOV-20261230-001; SRC-CSOV-20261230-002.
- **Editorial status:** VERIFIED AT TREATY-TEXT / AU SOURCE-PAGE LEVEL.
- **Limits:** The treaty's obligations attach to parties and must be read with its protocols and current status list. This claim is not a country-by-country compliance assessment or legal opinion.

### CLM-CSOV-20261230-002 — The AU Free Movement Protocol had not entered into force on the reviewed 21 December 2026 source page

- **Claim:** The AU's 21 December 2026 migration update states that the continental Free Movement Protocol still lacked the 15 national ratifications required for entry into force; the AU treaty register lists the protocol as adopted on 29 January 2018 without an entry-into-force date in the reviewed listing.
- **Sources:** SRC-CSOV-20261230-005; SRC-CSOV-20261230-006.
- **Editorial status:** VERIFIED AT SOURCE-PAGE LEVEL, DATE-BOUNDED.
- **Limits:** Re-check the depositary status before any current legal statement. This does not negate regional mobility rights already created by other instruments, including the EAC Common Market Protocol.

### CLM-CSOV-20261230-003 — EAC Common Market instruments provide for regional movement and economic rights subject to treaty rules

- **Claim:** The EAC describes its Common Market framework as covering free movement of persons and workers, rights of residence and establishment, and movement of services and capital, subject to treaty provisions and specified limitations.
- **Source:** SRC-CSOV-20261230-007.
- **Editorial status:** VERIFIED AS AN EAC INSTITUTIONAL DESCRIPTION.
- **Limits:** Institutional description is not proof of uniform implementation. Country law, administrative practice, restrictions and remedies require separate review.

### CLM-CSOV-20261230-004 — The AU defines an African diaspora for institutional engagement purposes

- **Claim:** The AU Diaspora Division describes the African diaspora as people of African origin living outside the continent, irrespective of citizenship or nationality, and identifies diaspora participation in the building and development of the AU and continent.
- **Source:** SRC-CSOV-20261230-008.
- **Editorial status:** VERIFIED AS AN AU INSTITUTIONAL DEFINITION.
- **Limits:** This definition is not a national citizenship rule, visa category, residence entitlement or proof of ancestry for an individual.

### CLM-CSOV-20261230-005 — Official AU materials display an unresolved discrepancy in the stated reparations decade end-year

- **Claim:** The AU AUCER/AULER meeting page describes the Decade of Justice for Africans and People of African Descent through Reparations as 2026–2035, while ACHPR Resolution 653 (2025) refers to an AU Decade spanning 2026–2036.
- **Sources:** SRC-CSOV-20261230-003; SRC-CSOV-20261230-004.
- **Editorial status:** DISPUTED / UNRESOLVED SOURCE CONFLICT.
- **Limits:** Do not select or silently reconcile either end-year. Acquire the controlling Assembly or Executive Council decision and check whether the discrepancy reflects different instruments, inclusive counting or an editorial error.

### CLM-CSOV-20261230-006 — WIPO describes collective management as one mechanism for administering copyright and related rights

- **Claim:** WIPO describes collective management organisations as intermediaries that may monitor uses, negotiate licensing terms, license works and collect and distribute fees for represented rights holders.
- **Source:** SRC-CSOV-20261230-009.
- **Editorial status:** VERIFIED AT WIPO SOURCE-PAGE LEVEL.
- **Limits:** National law, repertoire coverage, membership rules, mandates, tariffs, deductions, transparency and actual distributions must be examined before evaluating any particular CMO.

These are bounded institutional and treaty-page claims, not a completed assessment of African mobility, reparations, creator income, nuclear policy or continental security outcomes.


## Kenya / EAC mobility — bounded initial claims · 30 December 2026

### CLM-MOB-20261230-001 — Kenyan citizens by birth do not lose citizenship by acquiring another nationality

- **Claim:** Article 16 of the Constitution of Kenya provides that a citizen by birth does not lose Kenyan citizenship by acquiring another nationality.
- **Sources:** SRC-MOB-20261230-001; SRC-MOB-20261230-002.
- **Editorial status:** VERIFIED AT CONSTITUTIONAL / OFFICIAL IMMIGRATION SOURCE-PAGE LEVEL.
- **Limits:** Individual citizenship status, documentation and any obligations under the other nationality's law require separate review.

### CLM-MOB-20261230-002 — Kenya's Directorate publishes a three-month disclosure instruction for acquired dual citizenship

- **Claim:** The Directorate of Immigration Services states that a Kenyan who acquires another nationality must disclose the other citizenship within three months.
- **Source:** SRC-MOB-20261230-002.
- **Editorial status:** VERIFIED AS CURRENT PUBLISHED ADMINISTRATIVE GUIDANCE.
- **Limits:** Verify the statutory provision, applicable forms and current procedure before giving individual advice.

### CLM-MOB-20261230-003 — Kenya publishes a permit and pass architecture for foreign nationals' work and residence

- **Claim:** The Directorate of Immigration Services identifies permit and pass categories, including Classes A, B, C, D, F, G, I, K and M, and states that work permits and passes are regulated by the Kenya Citizenship and Immigration Act, 2011 and attendant regulations.
- **Sources:** SRC-MOB-20261230-003; SRC-MOB-20261230-004.
- **Editorial status:** VERIFIED AS OFFICIAL ADMINISTRATIVE DESCRIPTION.
- **Limits:** Category summaries do not establish an individual's eligibility or cover every later amendment.

### CLM-MOB-20261230-004 — EAC Common Market framework includes movement of persons and workers, residence and establishment

- **Claim:** The EAC describes its Common Market as covering movement of persons, workers, services and capital, and rights of residence and establishment, including provisions under Articles 7 and 10.
- **Source:** SRC-MOB-20261230-005.
- **Editorial status:** VERIFIED AS EAC INSTITUTIONAL DESCRIPTION OF TREATY FRAMEWORK.
- **Limits:** Rights are subject to treaty limitations and national procedures; the EAC acknowledges incomplete implementation against the original 2015 target.

### CLM-MOB-20261230-005 — EAC guidance describes permit/pass procedures and a stated Kenya/Rwanda fee exemption for EAC nationals

- **Claim:** EAC guidance says a worker with a contract longer than 90 days should apply for a work permit within 15 working days of entry, a worker employed for no more than 90 days should apply for a special pass, and Kenya and Rwanda abolished work-permit fees for EAC nationals.
- **Source:** SRC-MOB-20261230-006.
- **Editorial status:** VERIFIED AS PUBLISHED EAC GUIDANCE.
- **Limits:** Verify current national implementation, amendments, exemptions and actual administrative practice before relying on the details for a particular case.

### CLM-MOB-20261230-006 — The AU stated on 21 December 2026 that the continental Free Movement Protocol still lacked the 15 ratifications required to take legal effect

- **Claim:** The AU's 21 December 2026 migration update states that the Protocol still lacked the 15 national ratifications required to take legal effect.
- **Sources:** SRC-MOB-20261230-007; SRC-MOB-20261230-008.
- **Editorial status:** VERIFIED AS DATE-BOUNDED AU STATEMENT.
- **Limits:** Refresh the AU depositary status list before publication or legal use. This does not displace EAC and other regional instruments already in force.

These claims establish a Kenya/EAC research baseline only. They do not amount to a 55-country legal comparison or legal advice for a particular traveller, creator, employer or diaspora claimant.


## EAC country comparison — bounded source-page claims · 30 December 2026

### CLM-MOB-20261230-007 — Rwanda publishes a professional player or artist employment-permit category

- **Claim:** Rwanda's Directorate General of Immigration and Emigration lists employment permit category C2 for a professional player or artist, with an employment-contract and supporting-document process.
- **Source:** SRC-MOB-20261230-012.
- **Editorial status:** VERIFIED AS PUBLISHED OFFICIAL ADMINISTRATIVE GUIDANCE.
- **Limits:** The page does not establish a universal artist visa, automatic eligibility for independent/self-employed creators, or an exemption for short-term performances. Confirm current fees and scope.

### CLM-MOB-20261230-008 — DRC's 15 October 2025 Gazette order requires a foreign-worker work card for employment under contract

- **Claim:** The identified DRC ministerial order states that a foreigner may not occupy employment under a work contract without first obtaining a foreign-worker work card and places duties on employers.
- **Source:** SRC-MOB-20261230-011.
- **Editorial status:** VERIFIED AT THE IDENTIFIED OFFICIAL-GAZETTE DOCUMENT LEVEL.
- **Limits:** The cited provisions concern employment contracts; do not extrapolate to all independent, short-term or self-employed creative activity. Verify subsequent amendments and full Gazette issue.

### CLM-MOB-20261230-009 — Uganda publishes fee treatment for some EAC nationals while retaining a permit application requirement

- **Claim:** Uganda's Directorate states that Kenyan and Rwandan nationals are exempt from immigration fees but must still apply for and obtain a work permit.
- **Source:** SRC-MOB-20261230-019.
- **Editorial status:** VERIFIED AS PUBLISHED OFFICIAL ADMINISTRATIVE GUIDANCE.
- **Limits:** Reconfirm the current fee schedule and legal basis; this is not a general permit exemption for all EAC nationals.

### CLM-MOB-20261230-010 — South Sudan publishes a separate work-permit procedure through its Ministry of Labour

- **Claim:** South Sudan's Ministry of Labour publishes a work-permit procedure for foreign nationals and lists required supporting documentation.
- **Source:** SRC-MOB-20261230-015.
- **Editorial status:** VERIFIED AS PUBLISHED GOVERNMENT SERVICE GUIDANCE.
- **Limits:** Current fees, statutory authority, exemptions and practical implementation require confirmation.


## Collective Sovereignty execution frameworks — bounded claims · 30 December 2026

### CLM-CSOV-20261230-007 — The AU recognises 55 Member States
- **Claim:** The AU's official Member States page lists 55 Member States.
- **Source:** SRC-CSOV-20261230-010.
- **Editorial status:** VERIFIED AT OFFICIAL AU MEMBER-STATE PAGE LEVEL.
- **Limits:** This establishes the register's coverage universe, not uniform continental law or REC membership.

### CLM-CSOV-20261230-008 — The continental Free Movement Protocol remained below its entry-into-force ratification threshold in the AU's 21 December 2026 update
- **Claim:** The AU stated that the Protocol still lacked the 15 national ratifications required to take legal effect.
- **Source:** SRC-CSOV-20261230-011.
- **Editorial status:** VERIFIED AS DATE-BOUNDED AU STATEMENT.
- **Limits:** Refresh the AU depositary status before publication; do not infer that regional instruments are inoperative.

### CLM-CSOV-20261230-009 — The ICA defines cooperatives through voluntary association, joint ownership and democratic control
- **Claim:** The ICA's Statement on the Cooperative Identity defines a cooperative as an autonomous voluntary association meeting members' shared needs through a jointly owned and democratically controlled enterprise.
- **Source:** SRC-CSOV-20261230-012.
- **Editorial status:** VERIFIED AS ICA NORMATIVE DEFINITION.
- **Limits:** Actual national legal forms, member rights and implementation vary.

### CLM-CSOV-20261230-010 — ILO Recommendation 193 is an international recommendation concerning cooperative promotion
- **Claim:** ILO Recommendation 193 addresses cooperative promotion and recognises cooperatives' potential contribution to employment, resource mobilisation, investment and participation.
- **Source:** SRC-CSOV-20261230-013.
- **Editorial status:** VERIFIED AT ILO NORMLEX SOURCE LEVEL.
- **Limits:** It is a Recommendation, not a binding convention; national adoption and law must be assessed.

### CLM-CSOV-20261230-011 — Ostrom's commons principles are analytical design principles, not a universal institutional template
- **Claim:** Ostrom's Nobel Prize lecture describes design principles associated with long-enduring common-pool resource institutions, including boundaries, locally congruent rules, collective choice, monitoring, graduated sanctions, conflict resolution, recognition of local rule-making and nested enterprises.
- **Source:** SRC-CSOV-20261230-014.
- **Editorial status:** VERIFIED AS ATTRIBUTED SCHOLARLY FRAMEWORK.
- **Limits:** Adaptation to digital, cultural, urban or other commons requires separate analysis.

### CLM-CSOV-20261230-012 — Free Software and Open Source have distinct published definitions and emphases
- **Claim:** GNU describes Free Software in terms of four user freedoms, while the OSI's Open Source Definition sets licence criteria including source code, derived works and non-discrimination.
- **Sources:** SRC-CSOV-20261230-016; SRC-CSOV-20261230-017.
- **Editorial status:** VERIFIED AT RESPECTIVE ORGANISATION'S DEFINITION LEVEL.
- **Limits:** Neither definition by itself determines company ownership, data control, platform governance or revenue distribution.

### CLM-CSOV-20261230-013 — UN General Assembly adopted resolution A/RES/80/250 on 25 March 2026
- **Claim:** The UN Digital Library records the adoption of A/RES/80/250 on 25 March 2026.
- **Source:** SRC-CSOV-20261230-018.
- **Editorial status:** VERIFIED AGAINST UN DIGITAL LIBRARY RECORD.
- **Limits:** Do not treat the resolution alone as a judicial determination of a specific respondent's liability or an automatic individual compensation award.

### CLM-CSOV-20261230-014 — AU materials describe a 2026–2035 reparations decade and a Common African Position process
- **Claim:** The AU's 10 December 2026 AUCER/AULER meeting page describes a 2026–2035 Decade of Justice through Reparations and work on a Common African Position and Programme of Action.
- **Source:** SRC-CSOV-20261230-019.
- **Editorial status:** VERIFIED AS AU MEETING-PAGE DESCRIPTION.
- **Limits:** A previously identified ACHPR source gives a different end-year; discrepancy remains unresolved and must not be silently harmonised.

### CLM-CSOV-20261230-015 — The Treaty of Pelindaba entered into force on 15 July 2009
- **Claim:** The AU treaty page records adoption on 11 April 1996 and entry into force on 15 July 2009.
- **Source:** SRC-CSOV-20261230-020.
- **Editorial status:** VERIFIED AT OFFICIAL AU TREATY-PAGE LEVEL.
- **Limits:** Party status, protocols, safeguards and national compliance require separate verification.


## SUDO SCIENCE — education, open resources and research governance · 30 December 2026

### CLM-SUDO-20261230-001 — UNESCO defines OER by public-domain status or an open licence that permits reuse and adaptation
- **Claim:** UNESCO describes Open Educational Resources as learning, teaching and research materials in any format that are in the public domain or under an open licence permitting no-cost access, reuse, repurposing, adaptation and redistribution.
- **Source:** SRC-SUDO-20261230-001.
- **Editorial status:** VERIFIED AT UNESCO SOURCE-PAGE LEVEL.
- **Limits:** This definition does not grant permission to reuse a particular linked resource; verify the specific work, licence and embedded third-party content.

### CLM-SUDO-20261230-002 — UNESCO's Open Science Recommendation recognises justified restrictions on openness
- **Claim:** UNESCO's Recommendation describes open science as inclusive and equitable, while recognising that access may need to be restricted for privacy, human rights, confidentiality, intellectual property and sacred or secret Indigenous knowledge among other grounds.
- **Source:** SRC-SUDO-20261230-002.
- **Editorial status:** VERIFIED AGAINST UNESCO RECOMMENDATION TEXT.
- **Limits:** Apply restrictions proportionately; this is not a blanket basis for withholding public-interest information.

### CLM-SUDO-20261230-003 — TVETA publishes Kenyan TVET standards including CBETA and RPL
- **Claim:** TVETA's published standards catalogue identifies a Competency-Based Education, Training and Assessment standard (TVETS 01:2023, second edition) and a Recognition of Prior Learning standard (TVETS 08:2023).
- **Source:** SRC-SUDO-20261230-003.
- **Editorial status:** VERIFIED AT TVETA CATALOGUE PAGE LEVEL.
- **Limits:** This does not establish that SUDO SCIENCE is approved, accredited, registered or authorised to assess/certify learners.

### CLM-SUDO-20261230-004 — TVET CDACC describes its role in curriculum development, examinations, competence assessment and certification
- **Claim:** TVET CDACC's published FAQ describes its mandate to design/develop curricula, conduct examinations, assess competence and certify in TVET, and outlines a CBET curriculum development sequence.
- **Source:** SRC-SUDO-20261230-004.
- **Editorial status:** VERIFIED AT CDACC FAQ SOURCE-PAGE LEVEL.
- **Limits:** The FAQ is an institutional summary; confirm current procedures and awarding authority for any actual programme.

### CLM-SUDO-20261230-005 — MIT OpenCourseWare publishes free online course materials
- **Claim:** MIT OpenCourseWare states that it publishes materials from more than 2,500 MIT courses for learners and educators.
- **Source:** SRC-SUDO-20261230-005.
- **Editorial status:** VERIFIED AT OCW LANDING-PAGE LEVEL.
- **Limits:** Availability does not imply that all course materials have identical licences or that all third-party content can be redistributed.


## Constitution of Kenya, 2010 — source-screen claims · 30 December 2026

### CLM-KNO-20261230-001 — The Parliament/NCLR reprint has an internal Article 153/154 table-of-contents discrepancy
- **Claim:** In the Parliament-hosted NCLR PDF, the arrangement of articles lists “153—Secretary to the Cabinet” immediately after “153—Decisions, responsibility and accountability of the Cabinet”; the body labels the Secretary to the Cabinet provision as Article 154. The body therefore distinguishes Articles 153 and 154 while the table-of-contents entry appears misnumbered.
- **Source:** SRC-KNO-20261230-002.
- **Editorial status:** VERIFIED AS AN INTERNAL DISCREPANCY IN THE SCREENED PDF.
- **Limits:** This is a finding about the screened reprint's table of contents, not evidence that the promulgated Constitution itself misnumbers Article 154. Compare against the archival source and Kenya Law edition before transcription; do not silently correct or reproduce the TOC error as constitutional text.

### CLM-KNO-20261230-002 — The Parliament/NCLR PDF includes a distinct subsidiary-legislation section after the constitutional text
- **Claim:** The screened PDF places a “SUBSIDIARY LEGISLATION” section after the Constitution's schedules, including a promulgation instrument and a Director of Public Prosecutions delegation notice. The appended material must be separated from the Constitution proper during transcription and preservation.
- **Source:** SRC-KNO-20261230-002.
- **Editorial status:** VERIFIED AT PDF SOURCE LEVEL.
- **Limits:** The exact boundary, complete contents and edition-specific pagination require binary inspection. Do not treat appended notices as constitutional articles or schedules.

### CLM-KNO-20261230-003 — The Presidential Library catalogue and linked PDF expose inconsistent page counts
- **Claim:** The Presidential Library catalogue for KPL-DOC-194 reports 290 pages, while the linked PDF service identifies the PDF as 137 pages.
- **Source:** SRC-KNO-20261230-001.
- **Editorial status:** VERIFIED AS A CATALOGUE/PDF-METADATA DISCREPANCY.
- **Limits:** This does not establish missing content or an incomplete archival record. Inspect the binary, physical/printed pagination and archival catalogue record before drawing conclusions.


## Kenya–Uganda bilateral relations pilot — 30 December 2026

### CLM-KNO-20261230-004 — Kenya and Uganda maintain reciprocal diplomatic representation and publish bilateral cooperation areas
- **Claim:** Kenya's Ministry of Foreign & Diaspora Affairs identifies Kenya's High Commission in Kampala and Uganda's High Commission in Nairobi, and lists trade/investment, education, agriculture, tourism, health, peace/security and social/cultural cooperation areas.
- **Source:** SRC-KNO-20261230-004.
- **Editorial status:** VERIFIED AT KENYA MFA BILATERAL-PAGE LEVEL.
- **Limits:** Diplomatic representation and stated areas do not establish active programmes, budgets or outcomes.

### CLM-KNO-20261230-005 — Uganda MOFA identifies a 20 February 2014 agreement establishing the Kenya–Uganda JMC
- **Claim:** Uganda's Ministry of Foreign Affairs states that the JMC is held biennially on a rotational basis under an Agreement establishing the Uganda–Kenya JMC dated 20 February 2014.
- **Source:** SRC-KNO-20261230-005.
- **Editorial status:** VERIFIED AS AN OFFICIAL UGANDA MOFA DESCRIPTION OF THE ESTABLISHMENT BASIS.
- **Limits:** Signed agreement text, legal status, amendments, duration and termination provisions were not inspected.

### CLM-KNO-20261230-006 — The second Kenya–Uganda JMC session met in Kampala from 12 to 14 May 2024
- **Claim:** Kenya MFA's official English communiqué records the second session, done at Kampala on 14 May 2024. It records a call for a joint monitoring and evaluation mechanism and an intention for Kenya to host the third session in 2026.
- **Source:** SRC-KNO-20261230-006.
- **Editorial status:** VERIFIED AGAINST THE OFFICIAL KENYA MFA COMMUNIQUÉ.
- **Limits:** The communiqué does not prove that the proposed M&E mechanism became operational or that the third session occurred in 2026.

### CLM-KNO-20261230-007 — Kenya's Presidency reported eight Kenya–Uganda agreements signed on 30 July 2025
- **Claim:** The Presidency of Kenya reported eight agreements signed during President Museveni's official visit and identified sectors including tourism, Greater Busia Metro, mining, fisheries, agriculture, livestock, transport, standards/quality and investment promotion. It also attributed a count of 17 existing agreements to the President.
- **Source:** SRC-KNO-20261230-007.
- **Editorial status:** VERIFIED AS A PRESIDENCY STATEMENT.
- **Limits:** Eight titles and texts were not individually listed. The 17 existing agreements are not a verified treaty inventory. Do not allocate individual instrument IDs until the documents are obtained.

### CLM-KNO-20261230-008 — Kenya and Uganda's Greater Busia Metro bilateral MoU was reported signed in July 2025
- **Claim:** Kenya's Permanent Mission to UN-Habitat reported on 5 November 2025 that the bilateral MoU between Kenya and Uganda was signed in Nairobi in July 2025 and that the inaugural JTC meeting took place in Busia on 5 November 2025.
- **Source:** SRC-KNO-20261230-008.
- **Editorial status:** VERIFIED AS AN OFFICIAL MISSION REPORT.
- **Limits:** Full MoU, exact signing date, legal status, funding, safeguards and implementation results were not available. Its relationship to the eight agreements reported on 30 July 2025 must be confirmed before counting.

### CLM-KNO-20261230-009 — Kenya, Uganda and UN-Habitat signed a tripartite Greater Busia Metro MoU on 6 November 2025
- **Claim:** Kenya's Permanent Mission to UN-Habitat reports that the three parties signed a tripartite MoU on 6 November 2025, described as establishing a funding mechanism for the Greater Busia Metro 2025–2028 project.
- **Source:** SRC-KNO-20261230-009.
- **Editorial status:** VERIFIED AS AN OFFICIAL MISSION REPORT.
- **Limits:** The source does not disclose the full MoU, funding amount, disbursement, procurement or results.

### CLM-KNO-20261230-010 — Kenya MFA reported a tripartite petroleum agreement and an SGR extension agreement as 2024 diplomatic milestones
- **Claim:** Kenya MFA's 20 December 2024 statement reports a tripartite agreement on importation/transit of refined petroleum products and an agreement for SGR extension to Malaba and from Malaba to Kampala.
- **Source:** SRC-KNO-20261230-010.
- **Editorial status:** VERIFIED AS AN OFFICIAL MFA REPORT OF THE MILESTONES.
- **Limits:** The statement is not the instruments. Exact titles, parties, signing dates, legal status, financing and implementation require the signed texts. Do not infer the petroleum agreement's third party.

### CLM-KNO-20261230-011 — Kenya High Commission Kampala's publication page stated that no bilateral instruments with Uganda were published on that page
- **Claim:** The High Commission's newsroom “Reports & treaties” section stated that no bilateral instruments with Uganda were published there when the page was last updated on 1 November 2026.
- **Source:** SRC-KNO-20261230-011.
- **Editorial status:** VERIFIED AS A PAGE-LEVEL PUBLICATION-STATUS OBSERVATION.
- **Limits:** This does not establish that no bilateral instruments exist or that they are not published by the Ministry, Presidency, Uganda or another official repository.


## CLM-0022 — Cooperative digital infrastructure research is not a deployment record

- **Claim:** The current cross-domain cooperative infrastructure dossier explicitly classifies the work as research and states that no network build, radio survey, benchmark, deployment, provider integration or legal review is claimed.
- **Sources:** [WARENA cooperative networking research](https://github.com/donfelohke/WARENA/blob/main/docs/research/cooperative-networking-and-self-hosted-services-2026-11-23.md); [FELOH Corpus cross-domain synthesis](https://github.com/donfelohke/feloh-corpus/blob/main/docs/research/COOPERATIVE-DIGITAL-INFRASTRUCTURE-CROSS-DOMAIN-UPDATE-2026-11-23.md).
- **Source type:** First-party project research records.
- **Editorial status:** VERIFIED AS A STATEMENT IN THE REFERENCED PROJECT DOCUMENTS.
- **Scope/limits:** This verifies what the documents declare, not the absence of unrecorded activity outside the repositories or the technical correctness of every cited external source.
- **Next check:** Record any later site survey, hardware selection, test protocol, observed result, provider agreement or legal review as a separate dated evidence record.
