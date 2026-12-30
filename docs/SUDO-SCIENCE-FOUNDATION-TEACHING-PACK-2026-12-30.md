# SUDO SCIENCE — Foundation Teaching Pack

**Date:** 30 December 2026  
**Status:** PROPOSED TEACHING MATERIAL / PILOT-READY DRAFT — facilitator and subject-expert review required  
**Parent:** [Federated Science, Engineering & Capability Programme](SUDO-SCIENCE-FEDERATED-SCIENCE-ENGINEERING-AND-CAPABILITY-PROGRAMME-2026-12-30.md)  
**Curriculum map:** [24-unit core curriculum](SUDO-SCIENCE-CORE-UNITS-TOPICS-MATERIALS-AND-LEARNING-WORKFLOWS-2026-12-30.md)

> A lesson is not a link dump. It is a question, a sequence of learning actions, a practice environment, feedback, evidence and a reason to care.

This pack provides a first teachable layer for CS-01–04 and computing bridge units CS-09 and CS-11. It is a draft for a supervised pilot, not a delivered course, accredited qualification or substitute for subject-expert review.

## 1. Teaching contract

Every lesson must publish: learner profile and entry assumptions; observable outcomes; prerequisite diagnostic and remediation; exact reading/media with edition and rights status; facilitator preparation; worked example and guided practice; independent practice and extension; feedback and assessment criteria; accessibility and offline alternatives; safety/privacy controls; learner artefacts and retention; review date, owner and change history.

**Minimum lesson pattern:** retrieve → explain → model → practise together → practise independently → apply locally → reflect → assess → revisit.

Use explanation for orientation, worked examples for modelling, exercises for fluency, projects for transfer, and peer explanation for consolidation.

## 2. Learner entry and diagnostic

The diagnostic is formative, not a gatekeeping exam. Record demonstrated strengths by subject.

| Area | Diagnostic | Reveals | Response |
|---|---|---|---|
| Reading | Summarise a technical paragraph and identify its claim | Comprehension and source judgement | Vocabulary support; guided annotation |
| Numeracy | Fractions, percentages, ratios, units and estimation | Arithmetic fluency | Short practice pathway |
| Algebra | Solve and check a one-variable equation | Symbol manipulation | Visual and worked-example route |
| Logic | Interpret if/then and a truth table | Formal reasoning | Concrete examples and puzzles |
| Digital practice | Create, save, locate and version a text file | Computer fluency | Offline CLI and GUI options |
| Communication | Explain a process in speech, writing or diagram | Expression and sequencing | Multimodal response |

Learners may demonstrate prior competence through work, apprenticeship, repair portfolios, code, field records or oral explanation. RPL must follow applicable Kenyan standards and recognised arrangements. This programme does not itself award a formal Certificate of Competence.

## 3. Detailed lesson sequences

### CS-01 — Reading, evidence and explanation

**Driving question:** How do we know what a technical source actually establishes?

**Outcomes:** distinguish claim, evidence, inference and opinion; identify author/institution, date, scope and version; extract a claim accurately; cite a source and describe a limitation; explain a concept in text, diagram and speech.

**Preparation:** select one short primary technical source and one secondary explainer on the same topic. Verify access and rights. Prepare a claim/evidence worksheet and accessible plain-text copy.

**90-minute sequence**
1. 0–10: classify five statements as claim, evidence, inference or opinion.
2. 10–20: model source inspection: author, date, purpose, method, scope, limitations.
3. 20–35: paired annotation; mark direct statements and inferences.
4. 35–50: compare primary source and explainer; identify additions, omissions and disagreement.
5. 50–65: write a 120–180-word sourced explanation.
6. 65–78: convert it into a labelled diagram.
7. 78–87: two-minute oral explanation and peer question.
8. 87–90: exit ticket — one known fact, one uncertainty, one next source.

**Assessment:** source metadata 20%; accurate extraction 25%; fact/inference distinction 20%; citation and limitation 15%; clarity across formats 20%.

**Misconceptions:** official does not mean infallible; a citation does not prove the cited passage supports a claim; confidence is not evidence.

**Homework:** find one claim in a public policy or technical document. Record the exact supporting passage and one limitation. Do not use personal data or restricted community knowledge.

### CS-02 — Units, ratios and modelling

**Driving question:** Can we make a transparent estimate before we buy, build or promise?

**Outcomes:** convert SI units; calculate ratios, percentages and rates; solve/check a linear equation; estimate order of magnitude; state assumptions and distinguish estimate from measurement.

**Worked case:** estimate daily energy demand for a small study/workspace using a supplied hypothetical appliance table. Do not present it as measured local demand.

**120-minute sequence**
1. 0–15: diagnostic on units and fractions.
2. 15–30: dimensional analysis and unit cancellation.
3. 30–45: convert Wh, kWh, W and hours; verify independently.
4. 45–65: build a load table from hypothetical power and usage.
5. 65–80: calculate daily energy and state an uncertainty range.
6. 80–95: compare estimate with a hypothetical meter reading.
7. 95–110: sensitivity test — which assumption changes the result most?
8. 110–120: submit calculation sheet and limitation.

**Assessment:** units 25%; method/arithmetic 25%; assumptions 20%; uncertainty/sensitivity 20%; explanation 10%.

**Extension:** compare energy per learner, work session and month; model tariff scenarios using a supplied dated tariff source.

**Safety:** paper/computational exercise only. No mains equipment or opened power supplies.

### CS-03 — Logic, graphs and proof

**Driving question:** How do we know a rule works for every case in its stated domain?

**Outcomes:** evaluate compound propositions; construct truth tables; represent a network as a graph; distinguish testing from proof; write an argument with stated assumptions.

**100-minute sequence**
1. 0–10: logic-puzzle retrieval.
2. 10–25: propositions, negation, conjunction, disjunction and implication.
3. 25–40: truth-table construction in pairs.
4. 40–55: translate a sample access rule into Boolean logic.
5. 55–70: model a local service network as nodes and edges; label direction and capacity assumptions.
6. 70–85: test a conjecture; discuss why examples alone do not prove it.
7. 85–95: guided proof by cases or contradiction.
8. 95–100: exit ticket.

**Assessment:** formalisation 25%; truth table 25%; graph model 20%; reasoning 20%; explanation 10%.

**Ethical bridge:** access-control logic must not justify surveillance or arbitrary exclusion. Permission models require legitimate policy, appeal and audit.

### CS-04 — Statistics, uncertainty and reproducible analysis

**Driving question:** What can a dataset tell us — and what can it not tell us?

**Outcomes:** distinguish population, sample and observation; calculate mean, median, range and spread; describe missingness and sampling bias; interpret a plot without causal overclaim; preserve a reproducible analysis record.

**Practice dataset:** synthetic classroom dataset with published data dictionary. Label it synthetic and never mix it with real learner records.

**120-minute sequence**
1. 0–15: inspect data dictionary and units.
2. 15–30: calculate summaries by hand.
3. 30–50: reproduce calculations in spreadsheet or Python/R.
4. 50–65: plot distribution; compare mean and median.
5. 65–80: discuss missingness, outliers and selection bias.
6. 80–95: compare two groups; explain why this does not establish causation.
7. 95–110: save code/notebook, data version, environment and output.
8. 110–120: peer reproducibility check and limitations statement.

**Assessment:** data handling 20%; calculations 20%; visualisation 15%; uncertainty/bias 25%; reproducibility 20%.

**Privacy:** use synthetic or properly consented, minimised and access-controlled data. Never publish identifiable learner, health, financial or location data.

### CS-09 — Programming and computational thinking bridge

**Driving question:** Can we turn a specified task into a program another person can run and inspect?

**Outcomes:** decompose a task; use variables, types, conditions, loops, functions and data structures; test normal/boundary cases; read errors; document and version code.

**Three 90-minute sessions**
- A: command-line orientation, files, text editor, expressions, variables, input/output.
- B: conditions, loops, functions, decomposition and test cases.
- C: lists/dictionaries, file input/output, exceptions, README, version control and peer review.

**Project:** parse a small synthetic energy log and report totals, minimum, maximum and invalid records. Define the file format before coding. Include tests and sample output.

**Assessment:** correctness 30%; decomposition/readability 20%; tests 20%; documentation 15%; reproducible run instructions 15%.

### CS-11 — GNU/Linux systems and operating principles bridge

**Driving question:** What does a computer do between the power button and a working application?

**Outcomes:** explain processes, filesystems, users/permissions, packages, services and logs; use safe read-only inspection commands; create and verify backups; document system state.

**Three 90-minute sessions**
- A: boot overview, shell, paths, files, text streams, pipes and manual pages.
- B: users/groups, permissions, processes, services, logs, package management and update model.
- C: backup/restore drill in a disposable VM or non-critical test account; verify hashes and recovery.

**Practical rule:** use a disposable VM or lab device. Never experiment on a learner's only computer, production server, shared institutional account or unbacked-up disk.

**Assessment:** command explanation 20%; safe operation 20%; permissions reasoning 15%; verified backup/restore 30%; handover documentation 15%.

## 4. Learner artefact standard

Each project submission should include: problem statement and intended user; requirements/non-goals; source/evidence register; design or method; working artefact or documented negative result; test/measurement record; limitations and risks; licence/attribution manifest; reproducibility instructions; maintenance/handover note; reflection and peer feedback.

## 5. Facilitator practice

Publish outcomes before teaching; make prerequisite gaps safe to disclose; use multiple explanations and accessible formats; ask learners to show working; correct errors without humiliation; document unresolved questions; provide offline routes; use local examples only when source, consent and context are clear.

## 6. Review and release gates

A lesson is PILOT-READY DRAFT only after subject and teaching reviewers check outcomes, content, exercises, answer key, accessibility, safety and rights. Label PILOT-TESTED only after a dated session with participant consent and recorded evaluation. Do not claim APPROVED, ACCREDITED or CERTIFIED without relevant authority and evidence.

## 7. References and rights checks

- MIT OpenCourseWare: https://ocw.mit.edu/ — course-specific terms and third-party content checked per item.
- UNESCO OER: https://www.unesco.org/en/open-educational-resources — open-licence principles, not blanket permission for linked content.
- UNESCO Open Science: https://www.unesco.org/en/legal-affairs/recommendation-open-science — openness, inclusion and justified access restrictions.
- TVETA standards: https://tveta.go.ke/tvet-standards/ — Kenyan CBETA/RPL standards; alignment is not accreditation.
- GNU documentation: https://www.gnu.org/doc/ — consult exact manual/version.
- Teach Yourself Computer Science: https://teachyourselfcs.com/ — independent study map; inspect linked rights individually.

**Change control:** update when sources, software versions, standards, safety requirements or assessment methods change. Preserve prior versions and record approvals.
