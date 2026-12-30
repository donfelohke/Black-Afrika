# Governance, Decisions and Assurance Framework

**Status:** Proposed operating framework; not evidence that a council, statutory body, regulator or legal entity has been constituted.  
**Version:** 1.0 · 30 December 2026

## 1. Governance objective

Ensure that programme scope, decisions, money, evidence, infrastructure, data and public claims remain accountable. Governance must preserve specialist technical authority while preventing one repository, vendor, funder or individual from silently assuming powers it does not hold.

## 2. Governance layers

| Layer | Responsibility | Does not do |
|---|---|---|
| FELOH Corpus / Black-Afrika | Shared charter, evidence, policy, programme portfolio, cross-repository decisions and public-interest oversight | Replace regulators, utilities, courts, community institutions or technical sign-off |
| WARENA engineering authority | Engineering requirements, reference architectures, technical risk, reproducibility and operational qualification | Grant statutory licences or make policy decisions outside its mandate |
| IKAI research authority | Research ethics, experiment design, model evaluation, privacy and scientific limitations | Certify general AI safety or decide legal data-controller authority |
| GENJE creative authority | Creative interpretation, cultural expression and public engagement | Approve infrastructure, data processing or third-party asset rights |
| Gallery asset governance | Provenance, rights, consent, attribution and channel-specific publication review | Create rights the contributor does not hold |
| Community/member bodies | Local needs, consent/participation, cooperative decisions and grievance input where duly constituted | Waive statutory protections or rights of non-members |
| Competent public authorities | Statutory licensing, regulation, safety, land, environment, procurement and legal enforcement | Be presumed to have approved a project absent formal evidence |
| Independent reviewers | Review evidence, safety, cost, rights, evaluation and conflicts | Substitute for accountable operator or competent regulator |

## 3. Decision classes

- **D0 Editorial:** wording, navigation and formatting within accepted policy.
- **D1 Research:** research questions, sources, methods and evidence labels.
- **D2 Engineering:** design assumptions, technical requirements, tests and architecture.
- **D3 Data/AI:** personal data, datasets, model training, evaluation, sharing and automated decisions.
- **D4 Finance/procurement:** budgets, funding, vendor selection, contracts and asset ownership.
- **D5 Site/operations:** land, utility interfaces, construction, commissioning and operation.
- **D6 Safety-critical / nuclear:** high-consequence engineering, nuclear readiness and statutory safety matters.
- **D7 Institutional:** charter, authority boundaries, licensing policy, public commitments and changes to programme scope.

Each decision record must state the class, decision owner, required reviewers, legal authority, evidence, alternatives, dissent, conflicts, approval state, conditions, expiry/review date and change history.

## 4. Approval gates

**Research approval** authorises investigation only.  
**Design approval** authorises a bounded design task, not procurement or installation.  
**Procurement approval** requires lawful authority, funding, specifications, competition/justification, due diligence and conflicts review.  
**Site approval** requires rights of access, permits, consultation and safeguards.  
**Construction approval** requires competent design, contractor qualification, safety controls and utility coordination.  
**Commissioning approval** requires test records and acceptance by the responsible asset owner/operator.  
**Operational approval** requires trained operator, maintenance, insurance, incident response, monitoring and funding.  
**Scale approval** requires independent evaluation and an explicit new decision.

No approval at one gate automatically implies approval at the next.

## 5. Community and public participation

Before selecting a pilot, identify affected people and institutions, publish a plain-language description, disclose likely benefits/risks/costs, provide accessible participation channels, record dissent, protect personal information, and establish a grievance route. Participation must not be represented as consent unless the process and evidence support that claim. Where land, Indigenous/community rights, labour, resettlement or environmental impacts arise, use applicable legal and human-rights safeguards.

## 6. Procurement and financial integrity

- Define need and functional requirements before naming vendors.
- Compare build, buy, lease, open-source, cooperative and grid-service options.
- Publish evaluation criteria and conflicts of interest.
- Separate specification authors, evaluators, approvers and payment authority where feasible.
- Record beneficial ownership and related-party relationships where lawful and relevant.
- Prohibit undisclosed commissions, gifts, kickbacks and vendor-controlled evidence.
- Require total cost of ownership, interoperability, data export, repairability, warranty and exit terms.
- Track funds, assets, liabilities, grant restrictions and replacement reserves.
- Publish award and performance information subject to lawful confidentiality and security restrictions.

## 7. Conflicts, complaints and whistleblowing

Declare personal, financial, family, employment, political, vendor and intellectual-property conflicts relevant to a decision. A conflicted reviewer must recuse or have an independently justified management plan. Maintain confidential reporting for safety, corruption, rights violations and security concerns; protect complainants to the extent possible and required by law. Record investigations, findings, remedies and unresolved issues.

## 8. Assurance and independent review

Independent review is required before high-risk pilots, before public claims of validated performance, and before scaling. Reviewers must disclose conflicts and have relevant competence. Assurance reports include scope, method, evidence examined, limitations, findings, corrective actions, owner and closure evidence.

## 9. Public claims and status

Use the programme status vocabulary consistently:
- Proposed — designed but not adopted/approved.
- Approved for research — bounded research authorised.
- Designed — documented design exists.
- Implemented — code/configuration/asset exists at a specified revision.
- Tested — test executed with result.
- Validated — acceptance criteria passed with review evidence.
- Deployed — operating in a named environment under an accountable operator.
- Suspended / retired — operation paused or ended with record.

A merged PR is not automatically policy ratification; a successful CI run is not field validation; an installed component is not a reliable service.

## 10. Repository and decision controls

Use focused branches and PRs, protect default branches where settings support it, require appropriate review for high-impact changes, use signed releases where feasible, pin CI dependencies, use least-privilege tokens and preserve decision provenance. Repository settings must be inspected before asserting branch protection or mandatory review is enabled.

## 11. Review cycle

Review governance annually and after material legal changes, safety incidents, privacy/security incidents, significant project failures, funding changes or a change in institutional authority. Preserve prior versions and explain supersession.
