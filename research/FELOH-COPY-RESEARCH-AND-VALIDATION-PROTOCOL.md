# FELOH Copy Research & Validation Protocol

**Issued:** 31 December 2026  
**Status:** Owner-directed working protocol · for review  
**Authority:** Black-Afrika / FELOH Corpus maintains shared research method and source/claim conventions. Specialist repositories own project-specific facts, implementation, operational evidence and release decisions.

## 1. Purpose

This protocol turns research into defensible communication decisions. It governs the evidence work behind BRANDCOPY, DESIGNCOPY, TECHCOPY, WEBCOPY, ADCOPY and CREATIVE COPY. COPY RESEARCH / RESEARCHCOPY is the cross-cutting evidence discipline—not a seventh production channel.

Research is not a pile of links, trend reports, competitor screenshots or AI summaries. It is a documented process that changes a decision.

**Operating chain:** QUESTION → SOURCE → METHOD → FINDING → INTERPRETATION → COPY DECISION → VALIDATION → REVIEW.

## 2. Research question before research activity

Write one bounded question before selecting sources or methods.

A useful question identifies:
- the audience or stakeholder;
- the decision, task or uncertainty;
- the subject and scope;
- the context, geography, language, platform or time period;
- what evidence would change the decision.

Weak: “Research good branding.”

Useful: “Can a first-time visitor distinguish a loc-care enquiry from a confirmed appointment on a small mobile screen, and which wording best communicates the next step?”

Do not choose a method because it is fashionable. Choose it because it can answer the question.

## 3. Source hierarchy and source handling

Use the existing FELOH source hierarchy:

1. **Primary artefacts and direct evidence:** source code, product behaviour, service records, original documents, interviews, observation, measurements, tests and approved creative works.
2. **Official records and standards:** laws, platform documentation, standards, public registers and official policy.
3. **Peer-reviewed research and scholarly books.**
4. **Specialist research and professional bodies.**
5. **Community knowledge and first-person accounts:** with consent, attribution, scope and respect for community authority.
6. **Practitioner articles and commercial research:** useful as hypotheses; assess sponsorship, method and independence.
7. **Competitor material and search results:** evidence of market language or category conventions, not proof that competitors' claims are true.

For every material source record: source ID, title, creator/publisher, URL or repository path, publication/update date, access date, source type, relevant passage/data, scope, limitations, conflicts, rights/access status and the claim(s) it supports.

A search-result snippet is a discovery aid, not a substitute for reading the source. Preserve the exact URL and date. For volatile claims, recheck at publication time.

## 4. Evidence classes and confidence

Separate evidence class from confidence. A source can be authoritative but irrelevant to the question; several weak sources do not automatically become strong evidence.

| Class | Meaning | Permitted language |
|---|---|---|
| **P — Primary** | Direct artefact, measurement, observation, testimony or record | “The inspected source shows…” / “In this test…” |
| **S — Secondary** | Scholarly or specialist interpretation of primary material | “The study argues…” / “The review reports…” |
| **C — Corroborative** | Independent contextual support or community/practitioner evidence | “This is consistent with…” |
| **U — Unverified / unresolved** | Insufficient, conflicting, inaccessible or unvalidated evidence | “Unverified”, “reported”, “proposed”, “unknown” |

Record confidence as **high / medium / low / unresolved**, with a reason. Do not turn P/S/C/U into a simplistic quality score. Preserve contradictions and missing evidence.

## 5. Methods by research problem

| Research problem | Suitable methods | Output |
|---|---|---|
| Audience needs and language | Interviews, observation, enquiry analysis, task analysis, surveys where justified | Audience/task evidence, vocabulary, objections, unresolved needs |
| Service comprehension | Task walkthroughs, comprehension checks, enquiry logs, price/scope review | Confusion points, service-language decisions, journey changes |
| Category and alternatives | Category audit, competitor content audit, offer comparison, search query analysis | Positioning map, category conventions, differentiation hypotheses |
| Terminology and translation | Glossary review, corpus/context analysis, bilingual review, fluent Kenyan Kiswahili editorial review, community/linguistic consultation | Term records, alternatives, semantic parity, review status |
| Website and information architecture | Content inventory, link audit, search intent mapping, tree tests, navigation tests | Page roles, navigation model, metadata and link decisions |
| UX and interaction | Usability tests, task completion, error analysis, accessibility review, cognitive walkthrough | Observed task outcomes, friction, accessibility defects |
| Technical claims | Source inspection, reproducible builds, tests, benchmarks, threat modelling, architecture review | Claim-to-code/test map, environment, method, result, limitations |
| Historical/cultural claims | Primary archives, scholarship, oral history, community consultation, provenance review | Source trail, chronology, attribution, uncertainty and counter-evidence |
| Creative expression | Artefact analysis, creator interviews, rehearsal/practice observation, repertoire and notation study | Authorship, context, creative process, rights and interpretive boundaries |

Do not claim an interview, survey, usability test, market study, benchmark, translation review or community consultation was performed unless a dated record exists.

## 6. Research record

Create one record for each material question:

- Research ID and version
- Project and canonical repository
- Discipline(s) informed
- Question and decision owner
- Audience/stakeholder and context
- Method and sampling/recruitment rationale
- Sources and access dates
- Raw observations or extracted evidence location
- Finding, separated from interpretation
- Confidence and rationale
- Contradictory evidence and limitations
- Copy/design/technical decision changed
- Validation method and result
- Consent, rights, privacy and retention constraints
- Reviewer, review date and next review

Do not place sensitive participant data in public repositories. Keep only the minimum public methodological record needed to establish provenance and reproducibility.

## 7. Claim-to-copy traceability

Each material public claim should map to a stable claim ID or an equivalent traceable record. The chain is:

**CLAIM → SOURCE(S) → EXTRACT / OBSERVATION → INTERPRETATION → APPROVED WORDING → PUBLIC SURFACE → REVIEW DATE.**

For a capability claim, also record implementation path, commit/version, test name, environment and observed result. For a service claim, record the approved service definition, price, inclusions, exclusions and operating confirmation. For a cultural/linguistic claim, record provenance, community or specialist review, variant forms and validation status.

Do not create duplicate source/claim identifiers when a canonical register already exists. Resolve identifier collisions and use the source/claim register maintained by the Corpus.

## 8. Research-to-copy production

Apply the six-step message architecture:

1. **Audience:** whose question or task is being served?
2. **Outcome:** what can they understand, do, decide or experience?
3. **Mechanism:** what actually produces that outcome?
4. **Evidence:** what can be inspected, tested, cited or experienced?
5. **Boundary:** what is conditional, excluded, uncertain or not yet built?
6. **Next action:** what is the single truthful next step?

Then select the relevant copy discipline:
- BRANDCOPY for identity and differentiation;
- DESIGNCOPY for hierarchy, interface language and states;
- TECHCOPY for mechanisms and operating instructions;
- WEBCOPY for page structure, discovery and journeys;
- ADCOPY for a real offer and channel;
- CREATIVE COPY for authored artistic expression and context.

## 9. Validation methods

Choose validation proportional to risk and intended use.

- **Fact check:** compare every factual statement with its source of authority.
- **Comprehension check:** ask representative readers to explain the message in their own words.
- **Task test:** observe whether users complete the intended task without unplanned assistance.
- **A/B or comparative test:** use only when traffic, sample size, ethical context and measurement support a meaningful comparison; do not invent statistical significance.
- **Technical verification:** reproduce the command, build, test or measurement in the stated environment.
- **Translation review:** verify semantic equivalence, naturalness, cultural fit, accessible names, metadata, navigation and interface states in both languages.
- **Editorial review:** test clarity, credibility, differentiation, conversion, consistency, voice and evidence.
- **Accessibility review:** combine automated checks with keyboard, screen-reader, zoom/reflow, contrast and reduced-motion inspection where relevant.

Record test design, participants/sample where appropriate, environment, date, result, limitations and decision. A test passing once does not prove universal performance.

## 10. Publication gates

A claim or artefact may be published only when:
- the audience and communication task are explicit;
- canonical identity and source ownership are correct;
- sources are accessible and traceable;
- wording matches evidence and maturity;
- uncertainty and limitations are retained;
- consent, rights, privacy and cultural restrictions are respected;
- links, prices, controls and CTAs match actual behaviour;
- accessibility and language requirements are met;
- the correct owner/reviewer approves the surface.

For the flagship website, **Bilingual = TRUE** remains a release requirement. Draft dictionaries or a translation preview are not production parity. A fluent Kenyan Kiswahili editorial review and documented route-level acceptance are required before production release.

## 11. Research integrity failures

Reject or correct:
- fabricated personas, interviews, testimonials, surveys, market sizes or performance results;
- unattributed AI-generated summaries presented as research;
- circular citation where sources repeat one another;
- unsupported claims inferred from competitor copy;
- translation treated as word substitution;
- founder-provided cultural/linguistic explanations presented as independently validated;
- research architecture presented as completed research;
- source merge, passing test or preview presented as deployed production;
- selective omission of counter-evidence or limitations.

## 12. Maintenance and governance

The master bibliography and cross-project method belong in Black-Afrika. Specialist repositories retain detailed domain records. Preserve dated research snapshots and supersession notes. Recheck volatile sources at use. Review this protocol quarterly and whenever source hierarchy, claim governance, privacy or publication requirements change.

**Related:** [Master Bibliography](FELOH-COPY-RESEARCH-MASTER-BIBLIOGRAPHY-2026-12-29.md) · [SHOW, DON'T TELL System](../standards/communication/SHOW-DONT-TELL-COMMUNICATION-AND-PRODUCTION-SYSTEM-2026-12-29.md) · [Source Register](../docs/source-register.md) · [Claim Register](../docs/claim-register.md).
