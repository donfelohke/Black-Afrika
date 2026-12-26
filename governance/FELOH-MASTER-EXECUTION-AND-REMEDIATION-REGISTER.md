# FELOH Master Execution and Remediation Register

**Baseline:** 2026-12-26  
**Status:** Proposed for review  
**Governance:** This register does not ratify the proposed FELOH Corpus Charter or confer unapproved authority.  
**Principle:** ROOTED · SOVEREIGN · OPEN

## 1. Purpose and scope

This is the cross-repository execution-control document for the FELOH GitHub ecosystem. FELOH Corpus maintains the programme-level register; each repository retains ownership of its implementation and local records. This is a federated model: central coordination, distributed execution.

The initial baseline is derived from the portfolio audit supplied for 2026-12-26. Repository states, PR numbers, branch protections, issue states and acceptance results must be re-verified against GitHub before execution decisions. Nothing is complete merely because it appears here.

## 2. Governance rules

1. **No implied ratification.** The proposed Charter remains proposed until a proper ratification process is completed and recorded.
2. **Evidence before completion.** Every completed item links to implementation and verification evidence.
3. **Reconcile before merge.** Overlapping research registers must be reconciled before dependent work is integrated.
4. **Preserve provenance.** Retain dated snapshots and historical PR/branch records. Supersede and cross-reference; do not silently erase history.
5. **No maturity inflation.** Distinguish proposed, research-only, implemented, tested, released and independently verified.
6. **No implicit mutation authority.** This register does not itself authorise merges, settings changes or releases.
7. **Repository autonomy.** Local maintainers execute local work and maintain local evidence.

## 3. Controlled vocabularies

**Status:** Proposed · Ready · Active · Blocked · In review · Verified · Deferred · Superseded.

**Priority:** P0 integrity/release safety; P1 discoverability and high-leverage consistency; P2 documentation/research integrity; P3 evidence and longer-horizon assurance.

A task is **Verified** only when its acceptance criteria pass and evidence is linked.

## 4. Dependency-ordered programme

### Phase 0 — Integrity and trustworthy baselines (P0)

**0.1 Branch protection and CI**
- Re-verify default branch and protection/ruleset state for all eight repositories.
- Identify actual CI checks before configuring required checks; do not require a check that does not exist or report consistently.
- Confirm pull-request requirements, force-push restrictions and branch-deletion restrictions.
- Record exceptions and rationale.
- **Acceptance:** an eight-repository protection matrix links to verified settings and active checks; every exception has a follow-up.

**0.2 Website release acceptance**
- Keep website issue #187 open until acceptance evidence is recorded.
- Test the deployed build in real desktop and mobile browsers.
- Verify EN/SW toggle, keyboard navigation, accessible names and focus order, screen-reader landmarks, contrast, responsive layout, and call/WhatsApp hand-off paths.
- Record the exact tested commit and deployment.
- **Acceptance:** dated test report identifies devices/browsers, commit, pass/fail results, defects and retest evidence. Close #187 only after agreed criteria pass.

**0.3 Corpus shared-register baseline**
- Inspect shared-file overlap and current diffs in #222, #223, #225 and #226.
- Produce one reconciled baseline preserving citations, evidence labels, terminology and dated provenance.
- Record contradictions and dispositions explicitly.
- **Acceptance:** reviewed conflict/disposition log and internally consistent baseline. No overlapping PR merges before this gate.

### Phase 1 — Research and standards integration (P1/P2)

**1.1 Stacked continental review**
- Re-evaluate #224 only after dependency #223 and the shared-register baseline are settled.
- Confirm its base branch and diff; identify duplicate or superseded material.
- **Acceptance:** dependency satisfied; diff reviewed against reconciled baseline; citations and evidence classifications pass.

**1.2 Editorial / technical / creative standards**
- Review #221 for consistency with evidence rules, terminology, accessibility and designcopy/techcopy/adcopy doctrine.
- **Acceptance:** standards are actionable, non-contradictory and linked from relevant documentation.

**1.3 Gallery asset governance**
- Establish one asset lifecycle vocabulary, with rights clearance and publication approval tracked independently.
- Proposed lifecycle: proposed → received → under_review → approved_for_use → published → archived; rejected and withdrawn are explicit dispositions.
- Track provenance, creator/rights holder, permission basis, consent scope, attribution, expiry/review date and publication decision separately.
- **Acceptance:** documented schema, migration map from legacy terms and examples for cleared, uncleared, restricted, withdrawn and archived assets.

### Phase 2 — Repository-local integration and discoverability (P1/P2)

**2.1 Specialist documentation links**
- Review website #359, profile #60, Gallery #52, NAKEBUSEN #78, Genje #80 and WARENA #113.
- Verify every destination exists, is canonical and represents the current authority.
- **Acceptance:** links resolve, labels reflect destination status, and no stale or circular navigation is introduced.

**2.2 IKAI research drafts**
- Review IKAI #79 (Compute Mirror programme) and #80 (systems foundations) against existing M1 / REFLECTION± records and the current master dossier.
- Inventory companion specifications as present, forthcoming, superseded or out of scope.
- Preserve draft/research-only status until technical review and evidence requirements are met.
- **Acceptance:** no duplicate authority; master dossier includes a companion-document map, unresolved questions and maturity labels.

**2.3 Repository metadata**
- Audit descriptions, topics and homepage fields for all eight repositories. The audit reports seven incomplete repository cards; verify which seven remain incomplete before editing.
- Do not describe proposed institutions or research prototypes as ratified or released products.
- **Acceptance:** metadata is applied through reviewed, repository-scoped changes and all links resolve.

**2.4 Profile presentation**
- After destinations and metadata stabilise, order profile pins: website → NAKEBUSEN → WARENA → feloh-corpus → Ikai → Genje.
- **Acceptance:** pinned repositories exist, are public, accurately described and reflect current priorities.

### Phase 3 — Evidence and continuity (P3)

**3.1 IKAI bounded optical experiment**
- Select one experiment after reviewing optical feasibility and safety.
- Write the protocol and measurable acceptance criteria before hardware claims.
- Candidate measures include visible-area uniformity, ambient-light readability, reflected-image quality, digital-output legibility, switching behaviour, thermal behaviour and power consumption. Select only those relevant to the chosen configuration.
- Record equipment, geometry, environment, calibration, raw observations, uncertainty, failures and reproduction steps.
- **Acceptance:** repeatable experiment report with raw evidence, limitations and clear separation of measurement from interpretation.

**3.2 Engineering assurance**
- Inventory existing CI before adding checks.
- Prioritise dependency pinning/update policy, basic secret and vulnerability scanning, appropriate static checks and reproducibility records.
- Avoid tools that create noise or cannot be maintained.
- **Acceptance:** each check has documented scope, owner, failure policy and successful run evidence; exceptions are recorded.

**3.3 Living review**
- Review this register on a defined cadence; update status only with evidence.
- Record decisions, blockers, scope changes and supersession history.
- **Acceptance:** every active/blocked item has a next action and dependency; verified items link to evidence.

## 5. Eight repository workstreams

Repository identifiers below follow the supplied audit and must be checked against GitHub before changes. Workstream ownership defaults to the repository maintainers; no individual owner is invented.

| ID | Repository | Accountable scope | Dependencies |
|---|---|---|---|
| WS-01 | donfelohke.github.io | Release QA, #187, metadata, #359, customer hand-offs | Phase 0; Corpus link baseline |
| WS-02 | feloh-corpus | Shared registers, master registers, evidence rules, programme governance | Phase 0 |
| WS-03 | WARENA | Engineering doctrine, reproducibility, CI assurance, #113 | Phase 0 |
| WS-04 | Ikai | Compute-mirror dossier, #79/#80, experiment protocol | Research reconciliation |
| WS-05 | NAKEBUSEN | Accurate service/location/payment copy, links, metadata | Website content baseline |
| WS-06 | Genje | Creative records, documentation links, maturity labels | Canonical link map |
| WS-07 | Gallery | Rights, consent, provenance, publication lifecycle, #52 | Taxonomy decision |
| WS-08 | donfelohke | Profile README, pin order, #60, canonical links | Metadata and destination stability |

## 6. Metadata proposals (not yet applied)

| Repository | Proposed description | Suggested topics |
|---|---|---|
| Website | Public website for NAKEBUSEN loc-care services in Eldoret and the FELOH portfolio. Static, accessible and tracking-free. | static-site, nakebusen, portfolio, kenya |
| feloh-corpus | Shared governance, evidence, terminology and research records for the FELOH ecosystem. Proposed institutional framework; not yet ratified. | governance, research, african-studies, evidence |
| WARENA | Libre-first systems engineering and infrastructure practice focused on reproducible, local-first, inspectable computing. | gnu, guix, systems-engineering, reproducible-builds |
| Ikai | Reflective-computing research integrating human practice and sovereign systems. Passive-first; research programme, not a released product. | research, optics, human-computer-interaction, privacy |
| NAKEBUSEN | Specialist loc-care enterprise. Beautiful Roots. Considered Loc Care. Eldoret, Kenya. | locs, beauty, kenya, craft |
| Genje | Creative practice for sound, movement, live coding and Genge-rooted expression. | live-coding, movement, creative-coding, genge |
| Gallery | Asset rights, consent, provenance and publication governance for the FELOH ecosystem. | governance, assets, rights, provenance |
| Profile | Public profile and navigation hub for FELOH projects and work. | Confirm repository purpose before applying topics |

Homepage fields should point to the public website or the repository's own documentation index according to purpose. Do not point every repository to the same homepage merely for uniformity.

## 7. PR sequencing and verified disposition

The complete 26 December 2026 open-PR recount, changed-file inventory, workflow observations, dependencies, recommended merge order and acceptance checklist are maintained in [FELOH Open Pull Request Disposition](FELOH-OPEN-PR-DISPOSITION-2026-12-26.md). That report supersedes the preliminary sequencing snapshot in earlier audit notes. Re-fetch PR state and head SHA immediately before every integration decision.

The initial audit snapshot found 17 open PRs across eight repositories. Ten have since been integrated in dependency order; seven remain open. See the linked disposition's post-audit integration log for exact merge SHAs and current blockers. Baseline CI/mergeability observations are historical and do not constitute browser acceptance, deployment, research validation or policy ratification.

This register authorises no merge. Apply each repository's actual review policy, dependency gates and current PR head SHA.

## 8. Required task record

Every task must record: stable ID; exact repository; priority/status; verified baseline and date; dependencies; bounded change; observable acceptance criteria; evidence links (PR, commit, workflow, issue, test or source register); decision and rationale; one concrete next action.

A merged PR is not proof of successful deployment, usability or experimental validity.

## 9. Immediate next actions

1. Re-fetch all eight repository identities, default branches, protection settings and listed open PRs.
2. Confirm the exact profile repository name and verify the reported seven metadata gaps.
3. Refresh Corpus #222/#224/#225/#226 against current main serially; preserve shared registers and keep #225/#226 draft pending source/governance review.
4. Inspect issue #187 and define browser acceptance against the current deployed commit.
5. Review Gallery's current asset vocabularies and draft a migration table.
6. Reconcile IKAI #79/#80 with the master dossier and companion specifications.
7. Only after review, open focused repository-scoped PRs for agreed changes.

## 10. Change log

| Date | Change |
|---|---|
| 2026-12-26 | Initial proposed cross-repository execution and remediation register based on the portfolio audit and yearbook synthesis. |

**Closing rule:** Preserve provenance. Reconcile before merging. Demonstrate before claiming. Build only where necessary.

**2026-12-26 audit update:** Repository identity and the initial 17 open PRs were re-verified. The profile repository is `donfelohke`. Ten PRs have since merged; eight are currently open, including #228. See the linked PR disposition for exact SHAs, remaining conflicts and revised sequencing. Branch protection and repository metadata settings remain to be independently verified.

**2026-12-26 integration update:** Shared editorial/technical standards and seven downstream editorial-link/portfolio PRs were merged after current-head checks. Africa 2026 (#223) and IKAI foundations (#80) were then merged. The dependent East Africa batch (#224), Johannesburg research (#222), epistemic sovereignty (#225), AU institutional capacity (#226) and Compute Mirror (#79) require conflict-aware refreshes; #225, #226 and #79 remain drafts. Documentation gap register #228 is a new draft audit record, not an implementation task. Website issue #187 remains open for real-browser acceptance.

**ROOTED · SOVEREIGN · OPEN**


## 11. Live portfolio reconciliation · 26 December 2026

**Verified snapshot:** 16 open pull requests across eight repositories, re-fetched from GitHub on 26 December 2026. This inventory supersedes every earlier open-PR count and membership list in this document.

| Repository | Open pull requests |
|---|---|
| `donfelohke.github.io` | #360 |
| `feloh-corpus` | #222, #224, #225, #226, #227, #228, #230 |
| `WARENA` | #114, #115 |
| `Ikai` | #79, #81, #82 |
| `NAKEBUSEN` | none |
| `Genje` | #81, #82 |
| `Gallery` | #53 |
| `donfelohke` | none |

### Current integrity and review notes

- **Website #360:** supply-chain hardening draft. Review identified incorrect action-pin comments and two action references that did not match the stated upstream release tags. The branch has been corrected: checkout v7.0.1, setup-python v7, upload-pages-artifact v5, deploy-pages v5 and checkout v4 now use SHAs verified against the corresponding upstream Git tag refs. Re-run and inspect CI before review; this does not establish overall workflow security.
- **Corpus #227/#228:** both remain draft governance records. Reconcile their scope before either is treated as the single programme authority. #227 is the execution/remediation register; #228 is the evidence-based documentation audit. The latter must remain a finding register, not become a second execution register.
- **Corpus #230, WARENA #115, IKAI #82 and GENJE #82:** CI supply-chain hardening drafts. Verify every SHA against the exact upstream tag or release and inspect resulting workflow behaviour before merging. A pinned SHA is not inherently correct merely because it is immutable.
- **Corpus #222/#224/#225/#226:** research drafts. Inspect branch divergence, shared-register overlap, sources and claim-level evidence serially. Green CI does not resolve content conflicts or establish research validity.
- **IKAI #79:** Compute Mirror research draft. Reconcile with the merged foundations work and existing M1 / reflective-computing records. Keep research-only until optical and systems claims have reproducible evidence.
- **IKAI #81, WARENA #114 and GENJE #81:** focused documentation-index corrections. Review exact section hierarchy and link placement, then validate.
- **Gallery #53:** proposed asset governance model. Lifecycle, rights/consent and publication approval are independent dimensions. The proposal grants no rights, creates no consent and approves no asset; migration against actual records remains a human review gate.
- **Website issue #187:** remains open for deployed-commit and real-browser acceptance. CI, deployment success or text extraction alone does not establish browser/accessibility acceptance.

### Assurance boundaries

- Workflow results must be re-fetched for each exact current PR head before integration; earlier run IDs are historical observations.
- Repository branch protection and rulesets remain **unverified** where the available integration lacks permission to inspect them.
- No PR is authorised to merge by this register. No proposed Corpus Charter is ratified.
- No release, deployment, experimental result, rights clearance or independent verification is implied by a documentation change or successful workflow.

### Immediate next actions

1. Re-fetch all 21 PRs, changed-file lists, exact head/base SHAs and workflow runs before integration.
2. Review five workflow-pin PRs and three Dependabot-only configuration PRs; verify upstream tags, comments, permissions, nested action dependencies and Dependabot configuration.
3. Reconcile #227 and #228 into distinct, non-overlapping roles and correct stale inventory text in both.
4. Refresh Corpus research branches serially and resolve shared-register overlap before reviewing claims.
5. Review IKAI #79 against the canonical foundations and optical research records.
6. Complete Gallery #53's migration review against candidate and admitted asset records.
7. Complete issue #187's real-browser acceptance against the exact deployed commit.

**Change log:** This live snapshot replaces the prior append-only status paragraphs, whose counts and membership became stale as new PRs were opened and focused fixes were prepared.

**ROOTED · SOVEREIGN · OPEN**


## 13. Live portfolio correction · 26 December 2026

The current repository-wide inventory is **21 open PRs** as of the latest 26 December recount. This supersedes all earlier 8-, 9-, 10-, 11-, 16- and 19-PR point-in-time counts for current execution:

- Website: [#360](https://github.com/donfelohke/donfelohke.github.io/pull/360)
- FELOH Corpus: [#232](https://github.com/donfelohke/feloh-corpus/pull/232), [#231](https://github.com/donfelohke/feloh-corpus/pull/231), [#230](https://github.com/donfelohke/feloh-corpus/pull/230), [#228](https://github.com/donfelohke/feloh-corpus/pull/228), [#227](https://github.com/donfelohke/feloh-corpus/pull/227), [#226](https://github.com/donfelohke/feloh-corpus/pull/226), [#225](https://github.com/donfelohke/feloh-corpus/pull/225), [#224](https://github.com/donfelohke/feloh-corpus/pull/224), [#222](https://github.com/donfelohke/feloh-corpus/pull/222)
- WARENA: [#115](https://github.com/donfelohke/WARENA/pull/115), [#114](https://github.com/donfelohke/WARENA/pull/114)
- GENJE: [#82](https://github.com/donfelohke/Genje/pull/82), [#81](https://github.com/donfelohke/Genje/pull/81)
- IKAI: [#82](https://github.com/donfelohke/Ikai/pull/82), [#81](https://github.com/donfelohke/Ikai/pull/81), [#79](https://github.com/donfelohke/Ikai/pull/79)
- NAKEBUSEN: [#79](https://github.com/donfelohke/NAKEBUSEN/pull/79)
- Gallery: [#54](https://github.com/donfelohke/Gallery/pull/54), [#53](https://github.com/donfelohke/Gallery/pull/53)
- Founder profile: [#61](https://github.com/donfelohke/donfelohke/pull/61)

Eight new supply-chain PRs (#360, #230, #115, GENJE #82, IKAI #82, NAKEBUSEN #79, Gallery #54 and profile #61) add SHA-pinned Actions in five repositories and weekly Dependabot configuration where absent in three. Upstream action.yml files were compared at the pinned commits and matching release refs for checkout v7.0.1, setup-python v7.1.0, Jekyll build-pages v1.0.13, lychee-action v2.9.0, configure-pages v6.0.0, upload-pages-artifact v3.0.1/v5.0.1 and deploy-pages v4.0.5/v5.0.1. The upload-pages-artifact v5.0.1 composite also pins its nested upload-artifact dependency to v7.0.1. Exact-head checks: WARENA #115, GENJE #82, NAKEBUSEN #79 and Gallery #54 passed; Website #360 had Static site validation and GitHub Pages checks passed while Site checks remained in progress; Corpus #230 documentation validation passed while ecosystem-link integrity remained in progress; IKAI #82 validation was queued; profile #61 has a Dependabot-only configuration diff and no associated workflow run was returned. Website Pages build/deploy jobs are intentionally skipped for pull requests.

The IKAI #79 master dossier was corrected so its roadmap accurately acknowledges that the companion optical architecture, camera/projector, MK1 and experimental-protocol records are included in the same research batch. The work remains proposed research; no prototype or measured result is claimed.

The 21-PR list is a live snapshot, not a merge instruction. Draft state, content review, current-head CI, dependency ordering and human review remain required before integration.


## 14. Owner-side GitHub portfolio settings · administrative actions

The connected GitHub workflow can create reviewable repository commits and PRs, but the available integration does not expose write operations for repository metadata, profile pins, branch protection or rulesets. These settings therefore remain owner-side actions; do not represent them as completed.

### Repository descriptions and topics proposed for the owner

| Repository | Proposed description | Suggested topics |
|---|---|---|
| Website | NAKEBUSEN · LOCS · ELDORET, KENYA — public service, contact and portfolio front door. | `nakebusen`, `loc-care`, `eldoret`, `kenya`, `static-site`, `portfolio` |
| NAKEBUSEN | Independent loc-care practice in Eldoret, Kenya; services, care knowledge and customer pathways. | `loc-care`, `dreadlocks`, `eldoret`, `kenya`, `hair-care`, `enterprise` |
| WARENA | Libre-first GNU/Linux systems engineering, reproducibility, infrastructure and user-owned computing. | `gnu-linux`, `guix`, `free-software`, `reproducible-systems`, `local-first`, `infrastructure` |
| FELOH Corpus | Shared FELOH governance, research, evidence, provenance and cross-project documentation. | `research`, `governance`, `documentation`, `evidence`, `provenance`, `africa` |
| IKAI | Reflective-computing research: optics, local perception systems, privacy and embodied interfaces. | `reflective-computing`, `optics`, `computer-vision`, `privacy`, `local-first`, `research` |
| GENJE | Genge-rooted creative practice: sound, livecoding, choreography, movement and cultural research. | `genge`, `livecoding`, `choreography`, `movement-research`, `creative-technology`, `music` |
| Gallery | FELOH asset provenance, rights, consent, curation and publication governance. | `asset-governance`, `provenance`, `rights-management`, `consent`, `curation`, `publishing` |
| Founder profile | Source-linked portfolio of loc care, libre systems engineering, reflective research and creative practice. | `portfolio`, `free-software`, `creative-technology`, `kenya`, `research`, `engineering` |

Suggested homepage field: use the public website URL only where it is the actual public entry point; do not assign a misleading product homepage to research or governance repositories. The website repository may use its canonical Pages URL as its homepage.

### Profile pins

Recommended order: public website → NAKEBUSEN → WARENA → FELOH Corpus → IKAI → GENJE. Gallery remains a supporting governance repository; the founder profile README should explain all eight repositories and their distinct authority. Profile pins are a GitHub profile setting and were not changed by these repository PRs.

### Branch protection and rulesets

**Current status: UNVERIFIED.** The available GitHub integration could not inspect branch-protection details (403), so prior repository-level status snapshots are not treated as authoritative. No branch-protection or ruleset settings were changed. Owner actions:

1. Inspect existing protection/ruleset settings on every default branch.
2. Require pull requests for main; prohibit force-push and branch deletion.
3. Require the repository's validation checks before merge; add required independent approval where the owner can maintain a practical review path.
4. Apply equivalent controls to all eight repositories, adjusting required checks to each repository's actual workflow names.
5. Verify settings after saving; do not assume a green workflow means protection is enabled.

This section is an actionable configuration proposal, not evidence that any setting has been changed.


## Supply-chain review correction — 26 December 2026

The five workflow-pin PRs now set `persist-credentials: false` on read-only checkout steps where authenticated Git operations are not required: Website #360, Corpus #230, WARENA #115, IKAI #82 and GENJE #82. The Corpus ecosystem-link workflow already applied this setting to all of its cross-repository checkouts. This reduces unnecessary credential persistence without changing the declared token permissions.

Custom `dependencies` and `automation` labels were removed from the seven new Dependabot configuration files because repository label availability was not verified. Dependabot will use its default labels instead of relying on potentially absent custom labels. Pinned action definitions were compared against their upstream release refs for the versions recorded in workflow comments; the upload-pages-artifact v5.0.1 composite's nested upload-artifact dependency is itself SHA-pinned.

Latest exact-head workflow snapshot after the read-only checkout changes: Website #360 passed all three PR workflows (1700, 583, 1397); Corpus #230 passed both documentation workflows (1007, 527); WARENA #115 passed (451); IKAI #82 passed (251); GENJE #82 passed (266). All five workflow-pin PRs and all three Dependabot-only PRs are now marked ready for review. This is a review-state change, not merge approval; re-fetch checks before integration.

**Branch reconciliation · 26 December 2026:** The proposed register branch was synchronized with current `main` at `fc868ece562145d95a1e95481f5eea191b5d6051`. The merge preserves both histories and carries four scoped file changes: this register, its PR disposition companion, the root README pointer and the documentation-index pointer. No specialist implementation or research content was replaced.


## Exact-head validation update — 26 December 2026

The following workflow results were re-fetched for the current PR heads:

- Website #360: Static site validation, Site checks and GitHub Pages validation all passed (1700, 583, 1397). The Pages workflow does not deploy from a pull request; no live deployment is implied.
- FELOH Corpus #230: documentation validation and ecosystem-link integrity passed (1007, 527).
- FELOH Corpus #227: documentation validation and ecosystem-link integrity passed (1013, 533); PR remains draft.
- FELOH Corpus #228: documentation validation and ecosystem-link integrity passed (1003, 523); PR remains draft.
- FELOH Corpus #222, #224, #225 and #226: their two documentation workflows passed on the heads checked earlier in this review (runs 949/469, 957/477, 958/478 and 962/482 respectively); all remain non-mergeable and require branch/content reconciliation.
- WARENA #115 passed (451); WARENA #114 passed (447).
- IKAI #82 passed (251); IKAI #81 passed (245); IKAI #79 passed (247) but its branch is diverged from current `main` by 12 commits ahead and 2 behind.
- GENJE #82 passed (266); GENJE #81 passed (263).
- NAKEBUSEN #79 passed (255).
- Gallery #54 passed (110); Gallery #53 passed (105).
- Founder profile #61 is a Dependabot-only configuration change; no workflow run was returned for its head.

All 21 PRs remain open at this recount: **11 ready for review and 10 draft**. The eight supply-chain PRs (#360, #230, #115, IKAI #82, GENJE #82, NAKEBUSEN #79, Gallery #54 and profile #61) and three narrow documentation-index PRs (WARENA #114, IKAI #81 and GENJE #81) are ready for review. The ten research/governance PRs remain draft. Workflow success is not a substitute for content review, branch-history reconciliation, browser acceptance, policy ratification, rights clearance or a merge decision. Re-fetch every head and workflow immediately before integration.


## 15. Latest portfolio recount and new research/link workstreams · 26 December 2026

A fresh repository-by-repository query identifies **21 open PRs across eight owned repositories**. Two additional FELOH Corpus PRs were not present in the prior 19-PR inventory:

- **Corpus #231 — ChatGPT master website/reference link register.** The branch is 10 commits ahead of `main` and 0 behind. It adds a 103-record CSV, a provenance/limitations guide and an index link. CSV parsing independently confirms 103 non-empty URL records and 103 distinct exact URL strings. This is not 103 live-checked websites: the register explicitly marks the historical corpus URLs as not live-checked and account-wide ChatGPT history as incomplete. Documentation validation passed (run 1024); the ecosystem link-integrity run was cancelled (544), so rerun it before review completion. Keep draft until the 127-source-ID / 133-URL workbook and wider source-universe reconciliation are resolved or explicitly retained as known gaps.
- **Corpus #232 — Africa and the future international order.** This is a dependent research addition based on Corpus #226's research branch, not an independent main-branch change. It has eight files, 377 additions and two deletions. Documentation validation passed (run 1019); ecosystem link-integrity was cancelled (539). It remains draft and non-mergeable because the parent research branch is itself non-mergeable and diverged. Preserve source/claim verification gates; do not treat the CNBC policy argument as independent evidence for every numerical or institutional claim.

The current 21-PR inventory is: Website #360; Corpus #232, #231, #230, #228, #227, #226, #225, #224, #222; WARENA #115/#114; IKAI #82/#81/#79; NAKEBUSEN #79; GENJE #82/#81; Gallery #54/#53; founder profile #61.

Additional current branch facts: WARENA #114 (one commit ahead), IKAI #81 (one commit ahead) and GENJE #81 (two commits ahead) have successful validation and clean comparisons against `main`. Corpus #231 has a clean comparison; #228 is two commits behind/diverged; IKAI #79 is twelve ahead and two behind; Corpus #232 depends on #226. Do not merge dependent research branches until parent/main reconciliation is complete. The latest 21-PR recount supersedes the earlier 19-PR count in this document and in the gap/disposition registers.


## Validation refresh after inventory correction — 26 December 2026

The latest exact-head workflow recheck supersedes the earlier cancelled/in-progress snapshots:

- Corpus #227 current head `537abc7644e1bddc6241d522e5cdc12b79dbc03c`: documentation validation and ecosystem link integrity passed (1034, 554).
- Corpus #228 current head `a5973ceb9e4cf2d751403a8954092cf05521af73`: documentation validation and ecosystem link integrity passed (1033, 553).
- Corpus #231 current head `a590a592de18058094709e1733b688bf946f4e3f`: documentation validation and ecosystem link integrity passed (1029, 549).
- Corpus #232 current head `6f32e7220ff32339f10bad8aa1f0ca601c9964b6`: documentation validation and ecosystem link integrity passed (1031, 551).

The new 21-PR inventory is now reflected in the execution register and PR descriptions. Workflow success confirms repository checks only; it does not establish research validity, source completeness, branch integration, website deployment, rights clearance or merge approval. Re-fetch after any further content commit.


## 16. Review-state update — 26 December 2026

The owner-side review-state pass has marked all eight supply-chain PRs ready for human review after the pinned action definitions, release-tag comments, checkout credential persistence and current workflow results were checked: Website #360, Corpus #230, WARENA #115, IKAI #82, GENJE #82, NAKEBUSEN #79, Gallery #54 and founder profile #61. The three narrow documentation-index corrections are also ready for review: WARENA #114, IKAI #81 and GENJE #81. The latter three have clean comparisons against `main` and successful repository validation.

The remaining ten PRs stay draft: Corpus #232/#231/#228/#227/#226/#225/#224/#222, IKAI #79 and Gallery #53. Reasons include incomplete recovery/source verification, research dependencies or branch divergence, shared-register reconciliation, or unresolved asset/rights policy. All 21 remain open. No PR has been merged or closed in this update; ready-for-review is not a merge decision.

## 17. Post-integration execution state · 26 December 2026

**Snapshot:** 2026-12-26 12:40 UTC (15:40 EAT).  
**Authority:** Interim operational snapshot; this register remains proposed and does not ratify the FELOH Corpus Charter or any proposed cross-project standard.

### Verified integrations

Eight PRs were merged after checking their current diffs, expected head SHAs and available workflow results:

| Repository | PR | Scope | Merge commit |
|---|---:|---|---|
| NAKEBUSEN | #80 | Correct no-braiding commercial boundary | ae217336c529387743240593fcd84a199435698e |
| Website | #361 | Mirror no-braiding copy and regression tests | 4bb56df637b8085dabc95f99e732014cd2cb7480 |
| Profile | #61 | Dependabot GitHub Actions updates | 6963615099cc6659adffcf5ae025e1301f773085 |
| Corpus | #230 | Pin Jekyll action; minimise checkout credentials | a8ec02bf74c2e84ebead2d2a96bc0f669762688c |
| WARENA | #115 | Dependabot and checkout credential minimisation | 4c3d853254cb4ba6162421de448bf5a155c4ad91 |
| IKAI | #82 | Pin Pages actions and minimise checkout credentials | ee8cc80c2191cd5e2dee126aac7be0c54ecc84a8 |
| GENJE | #82 | Dependabot and checkout credential minimisation | 9a3a8d994387c73da6ad36ae70be085772ac2948 |
| Gallery | #54 | Dependabot and checkout credential minimisation | 89fc5de4dcf50e291cec78282cd0dda2f1c53113 |

### Current live PR and issue inventory

A new GitHub search after these merges returns **16 open PRs**:

- Corpus: #233, #228, #227, #231, #232, #226, #225, #224, #222.
- Website: #360.
- NAKEBUSEN: #79.
- WARENA: #114.
- IKAI: #81, #79.
- GENJE: #81.
- Gallery: #53.

Four open issues remain: Corpus #229 and #78; Website #187 and #35.

### Integration blockers

- Website #360 and NAKEBUSEN #79 are one commit behind their current main branches and have diverged comparisons. Rebase or recreate their narrow workflow changes before merge.
- Corpus #222, #224, #225 and #226 overlap on shared source/claim registers, research programme registers and documentation indexes; GitHub reports merge conflicts. Reconcile the dependency order and source IDs before any merge.
- Corpus #232 depends on the unresolved research sequence.
- Corpus #227, #228, #231 and #233 remain draft review artefacts. Their checks passing does not establish that every finding is complete or that proposed policy is ratified.

### Assurance and publication state

- The captured default-branch push workflows passed for all eight original baseline heads. Post-merge checks also passed for Website, WARENA, IKAI, NAKEBUSEN, GENJE and Gallery. Corpus knowledge-base validation passed; its ecosystem-link run was still in progress at this snapshot. Profile #61 changed only Dependabot configuration and did not trigger a path-filtered workflow.
- Branch-protection and ruleset state remain **NOT ASSESSED**: the connected GitHub integration received HTTP 403 on branch-protection reads for all eight repositories.
- Website source now states that NAKEBUSEN does not offer braiding. Post-merge GitHub Pages validate, build and deploy all succeeded. Clean-browser publication acceptance remains open because an extraction snapshot still returned old wording.
- The website's independent-works support panel still accepts a separate M-PESA payment. Its interpretation under **ONLY NAKEBUSEN TRANSACTS** requires an explicit governance decision; no payment identifier or financial instruction was modified.
- This register remains an interim programme control. Recursive source, external-link, research claim, release, rights, operational and real-browser audits remain open.

## 18. Further integration update · 26 December 2026

**Snapshot:** 2026-12-26 12:45 UTC (15:45 EAT).

### Additional integrations

- GENJE #81 merged as 2440d19981d437f748c5fcd882d65fd9b228cdf4. The spatial-movement research link was moved beneath the Kinetography Lab section; the source document remains indexed.
- IKAI #83 merged as 059fe801eb6aa33a01c82d4f9f9cbb605a38df34, updating the pinned deploy-pages action to v5.0.1.
- IKAI #84 merged as 805a316a3622bc75138b3a2985a9e27a3f404a5e, updating the pinned upload-pages-artifact action to v5.0.1.
- Both IKAI Dependabot PR heads passed the repository validation/build workflow before merge. The post-merge run for #83 was cancelled when the next update landed; no post-merge run was returned for #84 at this snapshot. Recheck the latest main workflow before treating post-merge validation as complete.

### Current open PR inventory

Live GitHub search returns **15 open PRs**:

- Corpus: #227, #228, #233, #231, #232, #226, #225, #224, #222.
- Website: #360.
- NAKEBUSEN: #79.
- WARENA: #114.
- IKAI: #81, #79.
- Gallery: #53.

The four open issues remain Corpus #229 and #78; Website #187 and #35.

### Remaining disposition

- Website #360 and NAKEBUSEN #79 remain one commit behind their updated bases and have diverged comparisons. Rebase or recreate their narrow workflow changes.
- WARENA #114 and IKAI #81 also report non-mergeable state after their respective repositories advanced. Reconcile their small documentation-index changes against current main before merge.
- Corpus research PRs #222, #224, #225 and #226 still overlap shared registers and indexes and report conflicts. Corpus #232 remains dependent on the unresolved research sequence.
- IKAI #79 and Gallery #53 remain draft research/asset-governance work; do not promote to implementation or publication without the relevant validation and rights/consent gates.
- Corpus #227, #228, #231 and #233 remain draft governance/audit records. Proposed standards remain non-binding until a separate decision is recorded.

This update supersedes the earlier 16- and 17-open-PR snapshots for current-state reporting. Earlier sections remain dated historical snapshots.

## 19. Implementation-evidence inventory · 26 December 2026

A recursive Git tree recount of the current default branches returns **844 blob files** across the eight repositories (directories excluded). This supersedes the earlier 580-file estimate recorded in the audit issue.

| Repository | Blob files | Observed non-Markdown implementation / data surface |
|---|---:|---|
| Profile | 26 | 2 YAML workflows; profile and documentation files |
| Website | 145 | Static HTML, 6 CSS files, Python test module, 2 local SVG brand marks, workflows; no raster photo assets |
| FELOH Corpus | 297 | YAML, CSV, TOML, JSON, research and governance documents |
| WARENA | 144 | Python read-only MAVERIK archive metadata-audit tool plus standard-library regression tests; documentation and setup/prototype records |
| IKAI | 88 | Static HTML/CSS/SVG portal; no observed compute-mirror application source |
| NAKEBUSEN | 58 | Documentation and validation workflow; no observed application source |
| GENJE | 57 | Documentation and validation workflow; no observed application source |
| Gallery | 29 | Asset-governance documentation and validation workflow; no observed application source |

**Implementation-maturity finding:** this is currently a documentation-, research- and governance-heavy ecosystem. The website is the main executable public interface; IKAI has a static portal; WARENA has a read-only archive metadata tool and a passing standard-library regression suite. The current trees do not evidence released software products in NAKEBUSEN, GENJE, Gallery or the profile repository. FELOH Corpus is primarily research, data and governance infrastructure.

This finding is not a judgement on the founder's practical capability or on the value of the research. It is a publication boundary: architecture documents, research programmes, specifications and service descriptions must not be presented as implemented products or independently verified operating systems. P1/P2 work should add small reproducible demonstrations, tests, operational evidence and case studies tied to actual source code.

### Immediate portfolio implication

- Public project cards must say what exists now, not what a research plan proposes.
- WARENA capability claims need scoped, inspectable case studies or redacted evidence records where customer confidentiality applies.
- IKAI should remain a research/static-portal presentation until an optical or reflective-computing prototype passes documented experimental gates.
- GENJE should present movement notation, livecoding and performance as research/practice records unless executable tools or recorded works are actually published and rights-cleared.
- NAKEBUSEN remains the only commercial transaction practice; its public site is the current customer-facing implementation. The website has no remote font/CDN imports or common analytics/tracker markers in the inspected HTML/CSS; it contains no raster photos or gallery assets, only two local SVG brand marks.
- Gallery remains an asset-rights and publication-governance repository, not an image delivery product.

## 20. Latest integration and open-work state · 26 December 2026

**Snapshot:** 2026-12-26 12:45 UTC (15:45 EAT).

### Further merges

- Website #362 — rebased Actions hardening; merged as d307884a4b533c0594d6fb5bcb75f24dee5fd25b. Static site validation and Site checks passed; post-merge Pages deployment was queued at the latest check.
- NAKEBUSEN #81 — rebased Dependabot and checkout credential-minimisation changes; merged as a28240e56f62859225a43fed83409698d6a78b19. Repository baseline validation passed post-merge.
- WARENA #117 — added standard-library regression tests for the read-only MAVERIK archive metadata audit and documented their scope/limitations; merged as 13b9dd03efc36175f55afd234fa95d31554d53a0. Its PR validation passed. A post-merge workflow result was not returned at the latest check.

The stale Website #360 and NAKEBUSEN #79 PRs were closed as superseded by the rebased #362 and #81 integrations. Their original history remains available; no unique patch was discarded.

### Current open work inventory

Live GitHub search now returns **13 open PRs**:

- Corpus: #227, #228, #233, #231, #232, #226, #225, #224, #222.
- WARENA: #114.
- IKAI: #79, #81.
- Gallery: #53.

Four issues remain open: Corpus #229 and #78; Website #187 and #35.

### Remaining disposition

- Corpus #222, #224, #225 and #226 continue to overlap on shared registers and indexes and report conflicts; #232 remains dependent on the research sequence.
- WARENA #114 and IKAI #81 require branch reconciliation after their bases advanced.
- IKAI #79 remains research/prototype planning, not an implemented mirror.
- Gallery #53 remains draft governance work; no assets are published or rights-cleared by repository presence.
- Corpus #227, #228, #231 and #233 remain draft audit/governance records; the master register itself is still proposed, not ratified.

### Latest validation state

- Website #362 PR checks passed; post-merge Static site validation and Site checks passed; Pages deployment was queued at the last query.
- NAKEBUSEN #81 post-merge repository validation passed.
- WARENA #117 PR validation passed; post-merge run not yet returned.
- Existing post-merge checks remain as recorded in sections 17–19. Re-fetch exact heads before any release or audit closure.

This section supersedes earlier 16-, 17- and 15-PR counts for current-state reporting.

## 21. GitHub ruleset assurance · 26 December 2026

A direct GET of repository rulesets reveals two active main-branch rulesets:

| Repository | Ruleset | Enforcement | Rules | Bypass |
|---|---|---|---|---|
| Website | protect-main (25816590) | active | deletion; non-fast-forward | repository admin, always |
| FELOH Corpus | protect-main (25816591) | active | deletion; non-fast-forward | repository admin, always |

The rulesets target refs/heads/main. They do not currently specify required pull-request reviews, required status checks, or conversation resolution. The repository-role admin bypass is unconditional.

The rulesets API returned an empty list for Profile, WARENA, IKAI, NAKEBUSEN, GENJE and Gallery. Classic branch-protection reads returned HTTP 403 for all eight repositories, so those six repositories' classic branch-protection settings and the complete review/check configuration remain **NOT ASSESSED**.

**Finding:** Website and Corpus have active guardrails against deletion and non-fast-forward updates, but these rulesets alone do not enforce tested, reviewed integration. This is a governance/security improvement opportunity, not proof that no other protection exists.

**Disposition:** propose a separate, explicit owner decision on required PR reviews, required status checks, conversation resolution and administrator bypass policy. No security setting, ruleset or branch-protection configuration was changed during this execution.

## 22. Documentation completeness matrix — presence scan · 26 December 2026

This matrix records file presence from current recursive Git trees and selected documentation indexes. It is not a content-quality judgement, and a missing conventional filename does not prove that the subject is undocumented elsewhere.

| Requirement | Profile | Website | Corpus | WARENA | IKAI | NAKEBUSEN | GENJE | Gallery |
|---|---|---|---|---|---|---|---|---|
| README.md | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| docs/README.md | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| CONTRIBUTING.md | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| SECURITY.md | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Root GOVERNANCE.md | No | Yes | Yes | Yes | Yes | Yes | Yes | No |
| Root LICENSE | No | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Dedicated architecture record | No | Yes | Yes | Yes | Yes | Not located | Yes (foundations) | Not applicable / not located |
| Named setup/install guide | Not located | Yes | Not located | Yes | Not located | Not located | Not located | Not located |
| Operational/runbook record | Not located | Yes | Not located | Yes | Yes (research protocol / system operation needs further review) | Yes | Not located | Not located |
| Dedicated tests/ directory | No | Yes | No | Yes | No | No | No | No |
| Changelog/release record | No | Yes | Partial | Not located | Release criteria | Not located | Not located | Not located |

### Interpretation and remediation

- All eight repositories provide README, documentation index, contribution guidance and security policy. This is a strong navigation/governance baseline.
- Seven repositories contain a root GPL-3.0 licence; the profile repository does not. Do not add or change a licence without an explicit decision about the scope of personal prose, code and other content.
- Profile and Gallery lack a root GOVERNANCE.md, although their governance material exists in other documents. Decide whether a root pointer is useful rather than duplicating policy.
- Website and WARENA have the clearest setup/runbook and test surfaces. WARENA now has a real standard-library regression suite for its archive metadata tool.
- Corpus has strong institutional architecture, research registers and workflow validation, but the repository currently has no dedicated tests directory. Extend schema/register validators with fixture-based tests rather than treating prose checks as complete research validation.
- IKAI has architecture and system-model records plus a static portal, but no dedicated tests directory or runnable mirror implementation. Keep research and implementation states distinct.
- NAKEBUSEN has operations and privacy records but no software installation guide or application source. Its primary implementation is the separate static public website and human-operated service process.
- GENJE and Gallery are principally creative-research and asset-governance documentation repositories. A software installation guide is not automatically appropriate; document the actual contribution, validation and rights-review workflows instead.

The next audit pass must read the full contents of each canonical architecture, setup, operations, governance and release document. This presence scan does not close that work.


## 23. Current portfolio snapshot — 26 December 2026

Snapshot time: 13:15 UTC (16:15 EAT). P0 first wave integrated; full integrity audit remains open.

### Current default-branch HEADs

| Repository | Current main HEAD |
|---|---|
| Profile | 21444f1e4f5b01b45d1e074daa25ba7e485942ca |
| Website | 5302e578c6d2a5da3896bd140eaee86b78650d8a |
| FELOH Corpus | a8ec02bf74c2e84ebead2d2a96bc0f669762688c |
| WARENA | cc9701517b6e0d701a0171908772391e581e7c59 |
| IKAI | 49f5656c1438b591cf50d4fd19f22872ae7d3767 |
| NAKEBUSEN | a28240e56f62859225a43fed83409698d6a78b19 |
| GENJE | 2440d19981d437f748c5fcd882d65fd9b228cdf4 |
| Gallery | 3bd8c679b4cc1f2f034d224a88b5a68918e4f008 |

### Current recursive source inventory

The latest default-branch tree recount returns 844 blob files: Profile 26; Website 145; Corpus 297; WARENA 144; IKAI 88; NAKEBUSEN 58; GENJE 57; Gallery 29. Total Markdown files: 777.

The ecosystem remains documentation- and research-heavy. WARENA now exposes its read-only MAVERIK archive auditor, regression tests and an engineering case study. The profile README features that verified tool separately from research and proposed work. No product, original archive revival or deployed system claim was added.

### Further verified integrations

- WARENA #118: README maturity correction, case study and documentation-index link; merge 6adee780bb61d14d3f4369ce8f95a417cccc50cc.
- Profile #62: selected-work entry for the verified WARENA tool; merge 21444f1e4f5b01b45d1e074daa25ba7e485942ca.
- WARENA #119: empty documentation-index heading removed; merge cc9701517b6e0d701a0171908772391e581e7c59.
- Website #363: removed Dependabot labels absent from the repository label set; merge 8be163996eaa8f0a7fec1cc6603643c647d10344.
- Website #364: pinned actions/checkout update to v7.0.1; merge 5302e578c6d2a5da3896bd140eaee86b78650d8a.
- IKAI #85: clarified ecosystem hierarchy and WARENA systems-engineering role; merge 49f5656c1438b591cf50d4fd19f22872ae7d3767.
- Gallery #55: corrected stale plus-suffixed campaign prices against the controlling NAKEBUSEN service catalogue; merge 3bd8c679b4cc1f2f034d224a88b5a68918e4f008. No assets were added, approved or published.

Superseded PRs Website #360 → #362, NAKEBUSEN #79 → #81, WARENA #114 → #119, WARENA #116 → #117 and IKAI #81 → #85 were closed after their replacements integrated. Corpus #227 remains open alongside #234; the two PRs contain competing versions of the master execution/disposition register. #227 has 50 commits/4 changed files; #234 has a four-file diff based directly on current main. Do not merge both; owner selection is required. Historical review records and branches remain.

### Current live work inventory

A fresh per-repository GitHub API listing returns 12 open PRs: Corpus #227, #234, #233, #232, #231, #228, #226, #225, #224 and #222; IKAI #79; Gallery #53. Four open issues remain: Corpus #229 and #78; Website #187 and #35.

### Latest main-branch validation

- Profile: documentation-link validation passed on current main (run 60).
- Website: Site checks (run 590), Static site validation (run 1708) and GitHub Pages (run 1405) passed on current main.
- Corpus: knowledge-base validation passed (run 1044); ecosystem-link integrity run 564 remained in progress at capture.
- WARENA: repository validation passed on current main (run 459).
- IKAI: portal validation/build passed on current main (run 259).
- NAKEBUSEN: repository baseline validation passed on current main (run 260).
- GENJE: repository validation passed on current main (run 268).
- Gallery: governance validation passed on current main (run 115).

### Unresolved assurance and governance

- The independent-works voluntary-support payment panel remains a decision under the literal wording ONLY NAKEBUSEN TRANSACTS. Current index.html contains a collapsed support panel with M-PESA payment instructions; no payment identifiers or support instructions were changed. Owner decision required before release acceptance.
- Website source now says NAKEBUSEN does not offer braiding. Pages deploy succeeded; real-browser acceptance remains NOT VERIFIED because crawler extraction returned stale copy.
- Active main-branch rulesets were found only on Website and Corpus. Each currently enforces deletion and non-fast-forward restrictions, with unconditional admin bypass. Required reviews and status checks are not configured in those rulesets. Classic protection on all repositories remains NOT ASSESSED.
- Limited code search found no matches for common token prefixes ghp_, github_pat_, AKIA, xoxb- or sk_live_. The broad private-key search returned documentation-text false positives; no actual key material was identified in those snippets. This is not a Git-history scan or proof that secret scanning is enabled.
- Gallery asset candidates remain proposed; source bytes, provenance, rights and consent are not verified.
- Corpus research PRs #222, #224, #225 and #226 remain four commits behind current main and blocked on shared source/claim/register/index reconciliation; #232 is stacked on #226. IKAI #79 is six commits behind main; Gallery #53 is two commits behind after #55's manifest/queue correction.
- Full branch, tag, release, closed-issue, code-history, claim-level citation, external-link, accessibility, performance, rights and operational audit remains open.

No licences, security settings, branch rulesets, repository history, payment identifiers or publication assets were changed.


## 24. Release and historical-scope boundary — 26 December 2026

- The GitHub Releases API returned an empty release collection for all eight owned repositories. No formal GitHub Release is currently evidenced in this snapshot.
- Tag enumeration was not completed: the connected fetch route rejected the tags collection endpoint. Do not infer that no tags exist.
- Branch enumeration is partial. The first branch pages and all relevant open PR heads were inspected, but every historical branch and subsequent page has not yet been reconciled.
- All 12 currently open PRs were individually reviewed at least at metadata/diff level. The four open issues were read. The complete closed-issue history, every historical PR, all release assets and every commit on all branches have not been audited.
- No release was created, no tag was moved, and no historical branch or commit was deleted or rewritten.

**Acceptance consequence:** the deliverable is an interim, reproducible integrity baseline and first remediation wave, not the requested final eight-repository audit. P0 source/CI and high-confidence publication corrections are integrated; P1/P2/P3 work remains open until the remaining branch/history, research-provenance, accessibility, performance, rights and operational checks are complete.

## Execution addendum — 26 December 2026, post-consolidation integration

This addendum supersedes earlier in-document snapshots for the specific integrations listed here. It does not claim that the full portfolio audit is complete.

### Integrated changes

- FELOH 347-question architecture consolidation merged through PR #235; merge commit `cb4b40feb944f60b070500bf9b40250699fa940b`.
- Master execution/remediation register and open-PR disposition merged through PR #234; merge commit `ef3d347987af36745d2c5bf7fcc1daa645c5948c`.
- Dated portfolio integrity baseline and its navigation entry merged through PR #236; merge commit `2760ee61e7ff4f1e50ea9157e4788a034838bb9a`. The document explicitly preserves its original point-in-time counts and warns against treating them as current.
- The canonical architecture consolidation was linked from the documentation indexes of the profile, website, WARENA, GENJE, IKAI, NAKEBUSEN and Gallery. These documentation-only PRs passed their exact-head repository workflows before merge: profile #63, website #365, WARENA #120, GENJE #83, IKAI #86, NAKEBUSEN #82 and Gallery #56.
- Duplicate/stale execution-register PR #227 was closed after its content was superseded by #234. Stale baseline PR #233 was closed after its audit document was preserved and re-indexed through #236. No history was rewritten or deleted.

### Remaining live gates

- File-level documentation, workflow, research-evidence and operational audit remains open under [Corpus issue #229](https://github.com/donfelohke/feloh-corpus/issues/229).
- Documentation-gap register PR #228 and source-link register PR #231 remain review/reconciliation work; historical source recovery and link-health limitations remain explicit.
- Research PRs #222, #224, #225 and #226 share research-register dependencies and must be integrated serially after source/claim reconciliation; dependent PR #232 must follow its parent research work.
- IKAI Compute Mirror PR #79 and Gallery asset-governance PR #53 remain specialist review work. Their research, consent, rights and publication boundaries are not waived by general approval of this execution programme.
- Website issue #187 remains open for deployed-commit, clean-browser, keyboard and accessibility acceptance. Source merge and CI do not establish live deployment or real-device behaviour.
- Profile README identity refinement is proposed in profile PR #64; account bio, pinned repositories and account-level settings are not writable through the available GitHub integration and require manual account UI changes.

### Governance and safety boundary

The owner's approval authorises coordinated repository documentation and implementation work within the established project boundaries. It does not make unverified research claims true, grant rights to publish assets, ratify the proposed Corpus Charter, authorise a new payment rail, or establish that a prototype is released. No repository security settings, branch protections, secrets, payment identifiers, licences, releases, tags or deployments were changed in this tranche.


## Execution addendum — 27 December 2026, owner-authorised implementation

The owner explicitly authorised the necessary focused changes and updates across the eight owned FELOH repositories. The authorisation and dependency-ordered plan are recorded in [FELOH Execution Authorisation and Implementation Plan](FELOH-EXECUTION-AUTHORIZATION-AND-IMPLEMENTATION-PLAN-2026-12-27.md) through [PR #238](https://github.com/donfelohke/feloh-corpus/pull/238).

### Refreshed live inventory

A direct per-repository open-pulls query returned ten open PRs:
- FELOH Corpus: #237, #232, #231, #228, #226, #225, #224 and #222.
- IKAI: #79.
- Gallery: #53.

The direct issue search returned four open programme/release issues: Corpus #78 and #229; website #35 and #187. These are dated observations, not a complete historical issue/PR inventory.

### Current disposition

- PR #237 remains the active non-draft execution-register update; its checks must be re-run after this addendum.
- PR #238 records implementation authorisation and the current execution plan; it remains a separate draft pending its own checks and review.
- Corpus #228/#231 remain documentation and source-link reconciliation drafts.
- Corpus #222/#224/#225/#226 are interdependent research drafts; #232 is stacked on #226. Review and integrate serially after claim/source reconciliation.
- IKAI #79 and Gallery #53 remain specialist review items with their respective research, privacy, rights and consent gates.
- Website #187 remains open for deployed-commit, clean-browser, keyboard and accessibility acceptance.

### Correction to earlier snapshot

Profile PR #64 is merged, as recorded in the 26 December issue #229 execution update. The older statement that profile PR #64 remains proposed is superseded. Profile account bio, pin order and account-level settings still require separate verification where the connector cannot write them.

### Acceptance boundary

This authorisation permits focused implementation through reviewable branches and PRs. It does not mark the recursive audit complete, approve every open PR for merge, ratify the proposed Charter, clear Gallery assets, change payment arrangements, or establish live deployment or technical qualification. No history was rewritten, no repository was deleted, and no secrets, permissions, branch protections or deployment settings were changed.


## Execution correction — post-merge state, 27 December 2026

This dated correction supersedes the open-PR counts and pending-publication wording in earlier 27 December snapshots above. Those snapshots remain preserved as historical observations.

### Latest integrated state

The following additional work has since merged:

- Corpus #241 — canonical FELOH Communication & Design Doctrine.
- Corpus #228 — initial master documentation gap register. Its scope is explicitly index-level and does not complete the recursive audit.
- Corpus #231 — ChatGPT website/reference recovery register. Its 103 exact URL records are a partial recovery baseline, not an exhaustive conversation export or live link-health result.
- WARENA #122, IKAI #88, NAKEBUSEN #84, Gallery #58, GENJE #85, website #366 and profile #66 — repository-specific communication doctrine applications.
- Website #366 is merged at `86b03d331046924b39eeaa0ac57fc93e7d6da7c3`; exact-head static validation, site checks, and Pages validate/build/deploy jobs succeeded.

### Current open Corpus PR inventory

A refreshed direct GitHub query returned **six open Corpus PRs**:

- #240 — draft execution-register reconciliation (the branch is based on an earlier mainline snapshot and is not the preferred final integration path).
- #222 — Johannesburg symposium / AU–REC governance research.
- #224 — East Africa 2026 country evidence.
- #225 — epistemic sovereignty and African knowledge systems.
- #226 — AU institutional capacity and productive transformation.
- #232 — Africa and the future international order; stacked on #226.

All five research PRs remain drafts. #222, #224, #225 and #226 have stale/dirty base relationships; #232 depends on #226. Existing CI passes on their historical heads do not resolve base divergence or replace claim/source review. Integrate them serially onto current `main`, preserving source provenance and distinct research scope. Do not merge the stack as a batch.

### Supersession of PR #240

This current-mainline correction is carried in a fresh branch based on the post-#228/#231/#241 mainline. It supersedes PR #240's earlier snapshot. PR #240 should be closed only after the replacement passes current-mainline checks and merges; preserve its branch and history.

### Website publication status

The Pages workflow for website commit `86b03d331046924b39eeaa0ac57fc93e7d6da7c3` completed `validate`, `build` and `deploy` successfully. Current source `main/index.html` contains the passive-first Compute Mirror presentation and no longer contains the old M1/XR portfolio labels. However, the available public text extraction still returns older M1/XR content, and no clean real-browser session was available. Website issue #187 remains open. Do not mark live content or accessibility acceptance complete until the served page is checked in a real browser against the deployed commit.

### Continuing acceptance gates

1. Complete recursive file-level audit across all eight repositories.
2. Reconcile the five research drafts and their dependencies serially.
3. Verify the live website in a clean browser, including mobile, keyboard and accessibility.
4. Verify branch protections/security controls; status remains NOT VERIFIED.
5. Produce actual WARENA reproducible build, backup/restore and host qualification evidence before capability claims.
6. Preserve asset-specific Gallery consent and publication decisions; no bulk asset approval.
7. Keep research, proposal, prototype, tested implementation and deployment labels distinct.

**Status:** focused cross-repository implementation is materially integrated; recursive audit and several acceptance gates remain open.


## Execution correction — final 27 December link and PR reconciliation

This addendum updates the post-merge inventory after the canonical-doctrine link correction and closure of the superseded execution-register branch.

### Canonical doctrine links

The specialist repositories and public profile now link to the merged Corpus `main` document rather than the temporary doctrine feature branch. The documentation-only corrections merged as:

- WARENA #124
- IKAI #90
- NAKEBUSEN #86
- Gallery #60
- GENJE #87
- Profile #68
- Public website #368

Each repository's relevant README, documentation index and communication-doctrine application were updated where applicable. Reported repository checks passed; IKAI build and validation passed, deployment skipped; website static validation and publication regression checks passed, deployment skipped because the PR changed documentation only.

### Execution-register branch disposition

- PR #242 merged the current-mainline post-integration correction.
- PR #240 was closed as superseded by #242; its branch and history remain preserved.
- No force-push, destructive history rewrite or branch deletion was performed.

### Current open research work

After closure of #240, the refreshed Corpus open-PR inventory contains **five research drafts**:

- #222 — Johannesburg symposium and AU–REC governance context.
- #224 — East Africa 2026 country evidence.
- #225 — epistemic sovereignty and African knowledge systems.
- #226 — African Union institutional capacity and productive transformation.
- #232 — Africa and the future international order, stacked on #226.

The branches #222, #224, #225 and #226 were based on earlier mainline snapshots and reported dirty merge states; #232 is dependent on #226. Their historical CI successes do not remove these integration dependencies. Keep them in draft until source/claim review and current-mainline reconciliation are completed serially. No bulk merge is authorised.

### Remaining portfolio gates

- Website issue #187 remains open: Pages deployment succeeded on website main commit `86b03d331046924b39eeaa0ac57fc93e7d6da7c3`, but public crawler output remains inconsistent and clean real-browser/accessibility acceptance is unverified.
- Recursive path-level audit across all eight repositories remains incomplete.
- Branch protections/security controls remain NOT VERIFIED.
- WARENA reproducible host build, backup/restore and hardware/workload qualification remain unverified.
- IKAI Compute Mirror remains research; no physical prototype or validated optical performance is claimed.
- Gallery asset rights, consent and publication approval remain asset-specific; no asset was cleared by these documentation changes.
- NAKEBUSEN payment instructions are documented; no payment API or automated verification is claimed.
- Proposed institutional instruments remain proposed until formally adopted.

**Status:** all eight repository documentation surfaces have received the current communication-doctrine reference correction. Five Corpus research drafts and the above evidence/acceptance gates remain open.


## Architecture alignment and implementation controls — 27 December 2026

**Execution authority:** The owner has explicitly approved proceeding with necessary improvements across the eight-repository ecosystem. This authorises focused, reviewable changes; it does not ratify the proposed Corpus Charter, approve every open PR for merge, or waive repository-specific review and verification.

### Governing architecture

The [FELOH 347-Question Architecture Consolidation](../docs/FELOH-347-QUESTION-CONSOLIDATION-2026-12-26.md) is the consolidated discovery baseline. It establishes FELOH as an independently authored, African-centred body of work and preserves the distinct responsibilities of FELOH, WARENA, NAKEBUSEN, IKAI and GENJE ZA WARENA. It is not a ratified constitution, legal entity, implementation report or deployment claim.

The governing relationship is:
- **FELOH** — authorship, research, shared governance and intellectual integration.
- **WARENA** — technical foundations, systems engineering and infrastructure.
- **NAKEBUSEN** — commercial and community-facing enterprise; the only transaction point in this defined ecosystem relationship.
- **IKAI** — reflective-computing and computational-mirror research.
- **GENJE ZA WARENA** — creative, computational and embodied practice.
- **Gallery** — asset provenance, rights, consent and publication governance as a specialist repository.

The ecosystem remains a federated polyrepo. Do not create a monorepo, new organisation or additional repository without an evidence-backed need.

### Communication and Design Doctrine

The [FELOH Communication & Design Doctrine](../docs/FELOH-COMMUNICATION-AND-DESIGN-DOCTRINE-2026-12-27.md) is the shared owner-directed working standard for communication across the ecosystem. It consolidates six disciplines: Designcopy, Techcopy, technical communication, Adcopy, UX microcopy and research communication.

Apply the shared message architecture: **Outcome → Mechanism → Evidence → Boundary.**

Apply the ten communication acceptance tests: accuracy, clarity, credibility, differentiation, hierarchy, usability, accessibility, consistency, integrity and maintainability. Critical inaccuracies, unsupported material claims, misleading instructions, privacy/consent failures and false maturity claims block release.

The doctrine does not replace specialist authority. NAKEBUSEN owns current service and customer-operation facts; WARENA owns engineering and operational records; IKAI owns research methods and evidence; GENJE owns creative records; Gallery owns asset rights and publication records; the website repository owns rendered copy, browser behaviour and deployment evidence.

The doctrine remains an owner-directed working standard pending formal institutional ratification. Existing historical standards remain preserved and cross-referenced; do not silently delete or rewrite their provenance.

### Implementation sequence and control

1. Complete the path-level audit tracked by [Corpus issue #229](https://github.com/donfelohke/feloh-corpus/issues/229), including documentation, source/evidence, workflows, links, tests, licences, dependencies, security and preservation.
2. Reconcile all live PRs by current head SHA, full diff, review, checks, dependency and overlap. Historical PR counts and snapshots must not be reused as current state.
3. Apply focused, repository-specific changes in small branches and PRs. Update indexes and registers alongside substantive documents.
4. Verify each change at the appropriate level: documentation validation, software tests, reproducibility, browser/accessibility acceptance, deployment, or human/domain review. Do not conflate these.
5. Record exact PR, commit, workflow/check, evidence, limitations and remaining work. Preserve rollback and recovery paths.

### Current limitations and non-claims

The eight-repository inventory and recursive trees have been observed, but the full audit remains incomplete. Source-code and dependency review, licence-by-file review, vulnerability/secret review, full claim-level research traceability, live-browser accessibility and language acceptance, item-level Gallery rights review, and operational restore/reproducibility exercises must not be marked complete without evidence.

This authorisation does not permit destructive history rewriting, unreviewed merges, changes to permissions/secrets/settings/branch protection, licence changes, publication of restricted assets or participant data, or deployment without the applicable release gate.



## Final portfolio-state correction — 27 December 2026

This correction supersedes the earlier dated open-PR snapshots in this register. It records the result of the approved current-mainline integration sequence without erasing the historical snapshots or superseded branches.

### Research and governance integrations

| Repository | PR | Integrated result |
|---|---:|---|
| FELOH Corpus | #238 | Owner-authorised execution plan and implementation controls |
| FELOH Corpus | #239 | Current-mainline master execution-register reconciliation |
| FELOH Corpus | #241 | Shared FELOH Communication & Design Doctrine |
| FELOH Corpus | #246 | Architecture alignment, specialist authority and implementation controls |
| FELOH Corpus | #247 | African Union institutional capacity: research financing, youth organisations, intellectual cooperation and productive transformation |
| FELOH Corpus | #249 | Africa and the future international order: UN partnership, representation, Resolution 2719 and development finance |
| FELOH Corpus | #252 | Johannesburg/AU–REC governance, initial East Africa country evidence and D-60 epistemic sovereignty |
| FELOH Corpus | #228 / #231 | Documentation gap register and ChatGPT master website/reference link register |

The earlier research PRs #222, #224, #225, #226 and #232 were closed as superseded after their records were integrated through #247, #249 and #252. Their branches and review history remain preserved. The current-mainline replacements passed the Corpus knowledge-base and eight-repository link-integrity workflows before merge.

### Specialist and public-surface integrations

- **WARENA:** #121 roadmap/PR reconciliation, #122 local communication doctrine, #123 initial canonical-link correction and #124 follow-up canonical-link correction.
- **IKAI:** #87 Compute Mirror research integration, #88 local communication doctrine, #89 and #90 canonical-link corrections.
- **NAKEBUSEN:** #83 canonical Payments & Support record and validation, #84 local communication doctrine, #85 and #86 canonical-link corrections.
- **Gallery:** #57 asset-state model, #58 local communication doctrine, #59 and #60 canonical-link corrections. No asset rights or publication permission is inferred.
- **GENJE:** #84 research-link correction, #85 local communication doctrine, #86 and #87 canonical-link corrections.
- **Founder profile:** #65 research highlights, #66 local communication doctrine, #67/#68 canonical-link corrections and #69 Africa research highlights.
- **Public website:** #366 Compute Mirror/source-link correction, #367/#368 canonical-link corrections.

These updates preserve specialist repository authority. The shared doctrine is an owner-directed working standard, not a ratified constitution. The portfolio remains a federated polyrepo. **ONLY NAKEBUSEN TRANSACTS** within the defined enterprise relationship.

### Current pull-request state

A direct query of all eight owned repositories on 27 December 2026 returned **two open draft pull requests**: Website #371 (reconciled FELOH Research Atlas) and FELOH Corpus #254 (this live portfolio register refresh). The other six repositories returned no open PRs. Website #370 is closed as superseded; Website #369 is merged. The earlier NAKEBUSEN #87 entry is no longer open. This is a live PR inventory, not a claim that the recursive audit or release acceptance is complete.

### Website publication and acceptance

The public website's current `main` commit is `c1ba6fcc91fe52b291456e7cd0dbe2400c33bd09`, which includes merged PR #369 and enforces the non-financial independent-work collaboration boundary: **ONLY NAKEBUSEN TRANSACTS commercially**. Website PR #371 is the current draft for the Research Atlas; it is based on this post-#369 mainline. At the latest check, static site validation passed (run [#1726](https://github.com/donfelohke/donfelohke.github.io/actions/runs/52019731718)); Site checks (run [#607](https://github.com/donfelohke/donfelohke.github.io/actions/runs/52019731692)) and GitHub Pages PR validation (run [#1423](https://github.com/donfelohke/donfelohke.github.io/actions/runs/52019731762)) were still in progress. PR checks do not deploy the site. Live-browser acceptance and post-merge deployment verification remain pending.

A fresh public-page text extraction still returned the older **Mirror M1** card. The cause is not established; this is a source-versus-public-extraction discrepancy, not proof of a failed deployment. Website issue #187 remains open for clean-browser comparison, customer-link checks, mobile/keyboard/accessibility testing and recorded human acceptance. No browser acceptance is claimed.

### Remaining gates — still open

1. Complete the recursive path-level audit across all eight repositories, including source files, licences, dependencies, tests, workflows, release records, branches/tags, issues, PR history and provenance.
2. Complete source-level and claim-level verification for the research programmes. The Johannesburg Declaration primary text remains outstanding; the East Africa country batch is initial and limited to Kenya/Uganda; country gaps remain NOT ASSESSED; D-60 archival, statutory and community-led work remains incomplete.
3. Verify branch protections and security controls through an authorised route. The earlier branch-protection read returned 403; status remains **NOT VERIFIED**, not absent.
4. Produce WARENA reproducible build, backup/restore and host/workload qualification evidence before claiming those capabilities.
5. Keep IKAI Compute Mirror at research maturity until optical assembly, calibration, safety and performance are independently tested. No prototype is claimed.
6. Keep Gallery asset rights, consent, attribution and channel-specific publication decisions asset-specific. No bulk asset clearance is implied.
7. Keep NAKEBUSEN service and payment facts within its specialist record. Independent-work correspondence is non-financial; **ONLY NAKEBUSEN TRANSACTS**. No M-PESA API, STK push or automated payment verification is claimed.
8. Keep proposed charters, funds, facilities and institutional designs labelled proposed until adopted by the relevant authority.
9. Preserve human decision authority, community consent, privacy, attribution, reciprocity and benefit-sharing.

**Final status:** the earlier documentation and research integration tranche is merged across the eight repositories. Two new focused, draft transaction-boundary PRs are open for owner review. The full portfolio audit and the gates above remain in progress.


## Current portfolio refresh — 27 December 2026, 22:36 UTC

This is the latest direct GitHub API snapshot. It supersedes earlier live-inventory statements in this register while preserving them as dated history.

### Current default-branch heads

| Repository | main HEAD | GitHub branch protected flag |
|---|---|---|
| donfelohke | `9b0d137fd75acbd46b59c984b70cc1ace3e416bc` | false |
| donfelohke.github.io | `9ec0cf81ae2c392eba0fed76363cc1faa3d0d459` | true |
| feloh-corpus | `d2d7c6587ecd9c9a51bd565eac65d989799b9b7f` | true |
| WARENA | `3325e85d5a2b3ac02551e735237586a28a82e3be` | false |
| Ikai | `7230f72036a20ef9a0431a85d6b452cb743929b3` | false |
| NAKEBUSEN | `208b5efeb4c6f0b0f73de8e124616ac4edca3b38` | false |
| Genje | `f36b7ef5783f52226a6ef86f448147898b7c8611` | false |
| Gallery | `34dec4708950912b1c2f0ea8dbb713465684ea4b` | false |

The branch flag is the GitHub branches API's `protected` field. It is not a complete evaluation of all repository rulesets, bypass actors or effective merge controls.

### Current open PRs and exact-head verification

This register's own PR #254 is included in the total count but its head SHA necessarily changes as the register is updated; use the live PR metadata for its final head.

| Repository | PR | Head SHA | Diff | State | Verification |
|---|---:|---|---:|---|---|
| Website | [#369](https://github.com/donfelohke/donfelohke.github.io/pull/369) | `d26ce99180048f7450979b14e65397fe3c8b6b30` | 22 files | Draft | Static publication tests PASS (run 605); static site validation PASS (run 1724); Pages validation PASS (run 1421). PR build/deploy skipped as expected. |
| NAKEBUSEN | [#87](https://github.com/donfelohke/NAKEBUSEN/pull/87) | `8ea5dac73189442035956876c4d1ca000964e112` | 3 files | Draft | Repository documentation baseline PASS (run 273). |

The other five repositories currently return zero open PRs. Four open non-PR issues remain: Website #187 and #35; Corpus #229 and #78.

### Commercial-boundary correction

The public website's previous independent-works M-PESA contribution route has been withdrawn on the review branch. The website now offers non-financial collaboration and source inspection only. The NAKEBUSEN payment policy is being narrowed to agreed NAKEBUSEN services only; its existing service-payment destination and customer safeguards are preserved. Both PRs are drafts and are not yet merged. No deployment or live-browser acceptance is claimed.

### Remaining acceptance gates

- Owner review and integration decision for Website #369 and NAKEBUSEN #87.
- Reconcile the website and NAKEBUSEN public documentation after merge, then verify the deployed Pages artifact and actual browser output.
- Resolve Website #187 only after live-browser, mobile, keyboard and accessibility acceptance is recorded.
- Continue the recursive eight-repository audit; branch, issue, release, licence, dependency and research-provenance checks are not all complete.


## Current portfolio refresh — 27 December 2026, 22:42 UTC

This live snapshot supersedes the 22:36 inventory above. The website transaction-boundary correction and the NAKEBUSEN service-only payment-policy correction have both merged. The open review queue now contains two drafts.

### Current default-branch heads

| Repository | main HEAD | GitHub branch protected flag |
|---|---|---|
| donfelohke | `9b0d137fd75acbd46b59c984b70cc1ace3e416bc` | false |
| donfelohke.github.io | `c1ba6fcc91fe52b291456e7cd0dbe2400c33bd09` | true |
| feloh-corpus | `d2d7c6587ecd9c9a51bd565eac65d989799b9b7f` | true |
| WARENA | `3325e85d5a2b3ac02551e735237586a28a82e3be` | false |
| Ikai | `7230f72036a20ef9a0431a85d6b452cb743929b3` | false |
| NAKEBUSEN | `99695dc4746a35d575a212364ad69b77ae7ed56e` | false |
| Genje | `f36b7ef5783f52226a6ef86f448147898b7c8611` | false |
| Gallery | `34dec4708950912b1c2f0ea8dbb713465684ea4b` | false |

The branch flag is the GitHub branches API `protected` field. Active `protect-main` rulesets were returned only for the website and Corpus; each currently restricts deletion and non-fast-forward updates, with repository-role bypass always. No rulesets were returned for the other six repositories. This does not establish a comprehensive branch-protection or security-control assessment.

### Current open PRs

A direct per-repository listing returns **two open draft PRs**. Four non-PR issues remain open: Website #187/#35 and Corpus #229/#78.

| Repository | PR | Head SHA | Diff | State | Exact-head verification | Disposition |
|---|---:|---|---:|---|---|---|
| Website | [#370](https://github.com/donfelohke/donfelohke.github.io/pull/370) | `c52efa70746bd7a584bae485709ea7dfae8ecb11` | 2 files | Draft | No checks returned | Rebase onto current main; current branch is 1 behind and diverged. Its index hunk still references obsolete `#support`; it must preserve the merged `#collaboration` route. One WARENA source URL is broken and needs correction. |
| FELOH Corpus | [#254](https://github.com/donfelohke/feloh-corpus/pull/254) | Self-updating register branch; see live PR metadata | 2 files | Draft | Knowledge-base PASS run 1102; eight-repository local-link integrity PASS run 622. Advisory external-URL audit skipped. | Current inventory refresh. Owner review remains required. |

The other six repositories return zero open PRs.

### Merged transaction-boundary corrections

- Website #369 merged to main as `c1ba6fcc91fe52b291456e7cd0dbe2400c33bd09`. The source now has a non-financial collaboration section, no independent-work payment route and regression assertions for the sole transaction boundary.
- NAKEBUSEN #87 merged to main as `99695dc4746a35d575a212364ad69b77ae7ed56e`. The canonical Buy Goods destination remains for agreed NAKEBUSEN services only; independent-work contributions are not authorised.
- **ONLY NAKEBUSEN TRANSACTS.** Independent-work correspondence is non-financial.

### Website publication discrepancy

GitHub Pages push run [#52019241379](https://github.com/donfelohke/donfelohke.github.io/actions/runs/52019241379) completed validation, build and deployment successfully on the merged website commit. A fresh public-page extraction nevertheless returned the previous independent-works M-PESA section and the old braiding-on-demand wording. This is an unresolved source/deployment/public-fetch discrepancy. Website issue #187 remains open. Do not claim the public page is corrected until a real browser inspection confirms the live content and customer journey.

### Remaining gates

1. Rebase and review Website #370; fix the obsolete navigation hunk and broken WARENA source link, then add tests and rerun all workflows.
2. Review and merge Corpus #254 only after its current-main inventory and exact evidence are checked.
3. Complete real-browser, mobile, keyboard and accessibility QA on the deployed website; investigate the stale public-page extraction.
4. Continue the recursive eight-repository audit, including all source files, licences, dependencies, tests, workflows, releases, tags, historical PRs and research provenance.
5. Verify security alerts and effective branch rules; current branch flags/rulesets are only partial evidence.
6. Complete WARENA reproducibility, recovery and workload qualification; IKAI remains research; Gallery asset rights remain asset-specific.


## Live PR and repository-head refresh — 27 December 2026, 22:43 UTC

A fresh direct query covered all eight repositories listed in this register. All use `main` as their default branch. The current default-branch heads are:

| Repository | Current `main` HEAD |
|---|---|
| [donfelohke](https://github.com/donfelohke/donfelohke) | `9b0d137fd75acbd46b59c984b70cc1ace3e416bc` |
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | `c1ba6fcc91fe52b291456e7cd0dbe2400c33bd09` |
| [feloh-corpus](https://github.com/donfelohke/feloh-corpus) | `d2d7c6587ecd9c9a51bd565eac65d989799b9b7f` |
| [WARENA](https://github.com/donfelohke/WARENA) | `3325e85d5a2b3ac02551e735237586a28a82e3be` |
| [Ikai](https://github.com/donfelohke/Ikai) | `7230f72036a20ef9a0431a85d6b452cb743929b3` |
| [NAKEBUSEN](https://github.com/donfelohke/NAKEBUSEN) | `99695dc4746a35d575a212364ad69b77ae7ed56e` |
| [Genje](https://github.com/donfelohke/Genje) | `f36b7ef5783f52226a6ef86f448147898b7c8611` |
| [Gallery](https://github.com/donfelohke/Gallery) | `34dec4708950912b1c2f0ea8dbb713465684ea4b` |

### Current open pull requests

| Repository | PR | Head SHA | State | Mergeability / checks |
|---|---:|---|---|---|
| Website | [#371 — reconciled FELOH Research Atlas](https://github.com/donfelohke/donfelohke.github.io/pull/371) | `f27ca1ddf941a2c328e6339357cd9c7295209f1c` | Draft | GitHub reports mergeable; static validation passed, Site checks and Pages PR validation were in progress at the snapshot. |
| FELOH Corpus | [#254 — live portfolio register refresh](https://github.com/donfelohke/feloh-corpus/pull/254) | `9d3feb8016aafb1d0d36a99633fb75717d5fea2c` before this register update | Draft | GitHub reports mergeable; this PR's head changes as the register is updated. |

The other six repositories returned no open PRs in the same query. Website #370 is closed as superseded by #371. Website #369 is merged. No open PR was returned for NAKEBUSEN; the prior #87 row is historical and must not be treated as current. This register does not authorise merges. Workflow status, review, domain validation, deployment and human acceptance remain separate gates.


## Live conflict-resolution and CI refresh — 27 December 2026

This follow-up supersedes the 22:43 UTC PR-status snapshot above. It preserves the dated inventory history and records the current review queue after direct per-repository queries.

- **Open PR count: two**, both drafts: Website [#371](https://github.com/donfelohke/donfelohke.github.io/pull/371) and FELOH Corpus [#254](https://github.com/donfelohke/feloh-corpus/pull/254). The other six owned repositories have no open PRs.
- Website #370 is closed as superseded by #371. The active replacement #371 is based on current main, has no unresolved review threads, and GitHub reports mergeable_state=clean / mergeable=true.
- Website #371 exact-head checks: static publication regression tests PASS; static-site validation PASS; Pages validation PASS. PR-event build and deploy jobs were skipped as expected; no deployment is claimed from those skipped jobs.
- FELOH Corpus #254 remains open, draft and mergeable. Its knowledge-base check passed; its eight-repository link-integrity check was still in progress at the observed head. The register branch is self-updating, so the next commit changes its head and reruns checks.
- No active PR has an unresolved merge conflict or unresolved inline review thread. No PR was merged in this follow-up. Both drafts remain subject to owner review; green CI and mergeability are not merge authorization.
- The WARENA XR research link in the Website Atlas was checked against the WARENA main tree and the referenced file exists: docs/research/WARENA-XR-SPATIAL-COMPUTING-AND-RSI-UPDATE-2026-12-14.md.

**Integration boundary retained:** independent-work correspondence is non-financial; **ONLY NAKEBUSEN TRANSACTS**. Website publication, live-browser, mobile, keyboard and accessibility acceptance remain separate gates. Website issue #187 remains open for the public-page discrepancy and browser acceptance.
