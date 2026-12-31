# FELOH Eight-Repository Audit Register

**Register ID:** FELOH-AUDIT-2026-12-30-01  
**Version:** 0.1 — evidence-backed baseline  
**Status:** ACTIVE / INCOMPLETE — not a certification or closure report  
**Audit date:** 30 December 2026  
**Audit authority:** FELOH Corpus, hosted in Black-Afrika  
**Scope:** All eight canonical public repositories owned by `donfelohke`  
**Method:** Read-only source inspection, current-main commit identification, selected policy/document review, and GitHub Actions read-back.  
**Change discipline:** Remediation must be delivered through focused, reviewable pull requests. Do not merge this register as evidence that its findings are resolved.


> **Live reconciliation addendum — 30 December 2026, 18:03 UTC**
>
> This addendum supersedes the earlier snapshot where values differ. The eight default-branch trees were re-read at the exact SHAs in §2; all eight responses returned `truncated=false`. The current tracked-file inventory is **1,132 files** (Website 222; Founder profile 33; Black-Afrika 423; WARENA 159; GENJE 72; IKAI 109; NAKEBUSEN 76; Gallery 38). The previous 1,085-file total is superseded.
>
> Current main SHAs are updated in §2. Current Black-Afrika ecosystem link-integrity run **#1014** completed successfully on main SHA `1e0b0a563341d7bcca790a4d857d8e34baf8c52a`. All eight repository checkouts, canonical identity checks, local Markdown/HTML/Org links, rendered IKAI local routes and the advisory external URL audit completed successfully. PR link-integrity run **#1043** passed local checkout/link/rendered-route checks on the latest audit-register head; its external URL audit is skipped by the PR-event condition.
>
> Remediation status changed since the original findings: IKAI PR **#118** is now represented in current main (`bb62de96`); WARENA PR **#153** is now represented in current main (`3e081c5a`). Website PR **#431** and Gallery PR **#77** remain open and unmerged. Website PR #431 remains open with refreshed checks passing; Gallery PR #77 remains open with its governance-baseline check passing. AUD-015 is proposed in Website PR #434; AUD-016 records the static-site architecture gate for the isolated preview. The corresponding findings must be tracked as completed-on-main, open-PR validation, or still outstanding—not as uniformly unresolved.
>
> PR **#317** remains draft and is **0 commits behind; branch is based on current main** current Black-Afrika main. Branch reconciliation is complete; this register update does not authorize merge. The semantic, rights, privacy, reproducibility, bilingual and browser acceptance work remains incomplete unless separately evidenced.

## 1. Purpose and interpretation

This register makes audit work traceable to repository paths, observed commits, evidence, severity, dependencies, remediation and measurable acceptance criteria.

Finding classes:

- **Verified defect:** a directly observed contradiction, failure or incorrect implementation.
- **Control gap:** a necessary assurance, inventory or operating control is not yet evidenced.
- **Unverified:** the available inspection does not support a conclusion. This is not a defect finding.
- **Passed check:** a specific automated check passed on the stated commit; it does not imply wider assurance.

Severity:

- **P0 — Critical:** immediate risk of serious harm, disclosure, financial misdirection or unsafe release.
- **P1 — High:** blocks a release, materially affects rights, privacy, source integrity or core operation.
- **P2 — Medium:** material governance, maintainability, reproducibility or completeness gap.
- **P3 — Low:** editorial, discoverability or non-blocking improvement.

No P0 finding is asserted in this baseline. A missing test is not evidence of a failed implementation. A policy is not evidence that a control is deployed.

## 2. Canonical repository snapshot

The following are the latest default-branch commits returned by GitHub commit search during this audit. Findings must be rechecked if the branch head changes before remediation.

| Repository | Responsibility | Observed main SHA |
|---|---|---|
| [donfelohke.github.io](https://github.com/donfelohke/donfelohke.github.io) | FELOH public website and audience routing | `806cd0e8c8b7eb69b60c6a98d7bccff517e02d4c` |
| [donfelohke](https://github.com/donfelohke/donfelohke) | F3L0H founder profile and portfolio orientation | `223b9c3bed477f1cda8fb62d5c22a583976d34f6` |
| [Black-Afrika](https://github.com/donfelohke/Black-Afrika) | Research & Knowledge Preservation; shared FELOH Corpus governance | `1e0b0a563341d7bcca790a4d857d8e34baf8c52a` |
| [WARENA-Digital](https://github.com/donfelohke/WARENA-Digital) | Engineering & Technology | `3e081c5a07f032ac8ed06175a7c094db88a255ff` |
| [GENJE-Digital-Natives](https://github.com/donfelohke/GENJE-Digital-Natives) | Creative Expression | `bd01f8e302a61e53a32685e0328ee1b3c42dde64` |
| [IKAI-Reflective-Computing](https://github.com/donfelohke/IKAI-Reflective-Computing) | Research & Experimentation | `bb62de96b3bdb83661f142a040de9e100674e2f8` |
| [NAKEBUSEN-The-Black-Pearl](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl) | Commercial & Cultural Expression; sole transaction authority | `ecbdf0e2efd49e9a64a572ce6f884fae875bfbcb` |
| [Gallery](https://github.com/donfelohke/Gallery) | Asset provenance, rights, consent and publication approval | `d6daf80654a19c5cd05e34e84d6607ef770a8253` |

### 2.1 CI read-back on the observed commits

| Repository | Workflow result observed |
|---|---|
| Website | Static site validation: success; GitHub Pages: success |
| Founder profile | Documentation link validation: success |
| Black-Afrika | Knowledge base documentation validation: success; current-main ecosystem link run #1014 passed including advisory external URL audit; PR link run #1043 passed local checks; PR-event external URL audit skipped |
| WARENA | Validate repository baseline: success |
| GENJE | Validate repository baseline: success |
| IKAI | Validate and build IKAI portal: success |
| NAKEBUSEN | Validate repository baseline: success |
| Gallery | Validate Gallery governance baseline: success |

**Important:** Black-Afrika ecosystem link integrity run #951 completed successfully on earlier commit `829a4f8eee8f397994cfaf4635f0fff7871edd55`. It checked all eight repository checkouts, canonical identities, local Markdown/HTML/Org links, rendered IKAI routes and the advisory external URL audit. The newer run #1014 on the snapshot SHA above completed successfully, including the advisory external URL audit. Do not transfer the older run's success to a different commit.

## 3. Findings register

### AUD-001 — Refresh current cross-repository link-integrity evidence

- **Repository/path:** [Black-Afrika/.github/workflows/ecosystem-link-integrity.yml](https://github.com/donfelohke/Black-Afrika/blob/main/.github/workflows/ecosystem-link-integrity.yml); cross-repository target set is the eight repositories in §2.
- **Class / severity:** Control gap / P1 release-evidence dependency.
- **Evidence:** Ecosystem link integrity run #1014 completed successfully on current main commit `1e0b0a563341d7bcca790a4d857d8e34baf8c52a`. The eight-repository checkout, identity, local Markdown/HTML/Org links, rendered IKAI routes and advisory external URL audit all passed.
- **Finding:** Prior successful coverage is established, but current-main acceptance is not yet established.
- **Dependency:** Re-run after any change to a repository head or workflow; current-main acceptance is complete for the observed SHA.
- **Remediation:** Current-main acceptance is complete for the observed SHA. Re-run after any change to a repository head or workflow; isolate failures in the owning repository and do not weaken URL or identity checks to obtain a green result.
- **Acceptance:** Run #1014 passed on the exact observed main SHA; all intended local-route and advisory external URL steps completed. Revalidate if any of the eight main SHAs changes.

### AUD-002 — Complete the semantic, provenance and source-claim audit

- **Repository/path:** [Black-Afrika/docs/FELOH-CANONICAL-AUTHORITY-REGISTER-2026-12-30.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-CANONICAL-AUTHORITY-REGISTER-2026-12-30.md); [Black-Afrika/docs/LICENSING-AND-RIGHTS-MATRIX.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/LICENSING-AND-RIGHTS-MATRIX.md); [Black-Afrika/docs/README.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/README.md); issue [#229](https://github.com/donfelohke/Black-Afrika/issues/229).
- **Class / severity:** Control gap / P1.
- **Evidence:** The authority register explicitly assigns specialist source ownership. Issue #229 remains open and its latest recorded disposition says the full semantic, provenance, source-claim, external-link, workflow, runtime/security and reproducibility review is incomplete.
- **Finding:** The current source-of-truth model is documented, but the full file-by-file review has not been completed.
- **Dependency:** A fresh tracked-file inventory for each of the eight observed main SHAs; source-register and programme indexes; domain-owner review where claims concern specialist facts.
- **Remediation:** Inventory every tracked file; classify by artefact type, authority, maturity and rights class; inspect substantive claims against primary sources; identify duplicates, stale copies and supersession; preserve historical records; log each unresolved item here or in a linked finding record.
- **Acceptance:** Every tracked path has an audit disposition; every substantive research claim sampled has source, date, evidence class and limitation; every discrepancy has an owner, dependency and measurable closure test; issue #229 is closed only after review evidence is linked.

### AUD-003 — Verify licence application at artefact level

- **Repository/path:** [Black-Afrika/docs/LICENSING-AND-RIGHTS-MATRIX.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/LICENSING-AND-RIGHTS-MATRIX.md); [Black-Afrika/docs/policies/FELOH-LIBRE-SOURCE-AND-COPYLEFT-POLICY-2026-12-30.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/policies/FELOH-LIBRE-SOURCE-AND-COPYLEFT-POLICY-2026-12-30.md); `LICENSING.md` and `LICENSE` in Black-Afrika, WARENA, GENJE, IKAI and NAKEBUSEN; Gallery asset manifest and policy.
- **Class / severity:** Control gap / P1 before redistribution of affected artefacts.
- **Evidence:** The shared matrix correctly distinguishes software, substantial documentation, third-party dependencies, datasets, models, hardware, creative works and cultural knowledge. The five practice repositories have local licensing guidance. Root `LICENSE` files are GPL Version 3 texts; local `LICENSING.md` files state `GPL-3.0-only` for controlled first-party software and `GFDL-1.3-or-later` for qualifying substantial documentation.
- **Finding:** The policy architecture is present. A complete artefact-level inventory, rights-holder authority check, SPDX metadata/header review and third-party compatibility review has not been evidenced across all tracked files. No claim is made that all files are incorrectly licensed.
- **Dependency:** Tracked-file inventory; dependency manifests and lockfiles; Gallery asset records; source and rights-holder provenance.
- **Remediation:** Produce a per-file or per-directory rights ledger for software, documentation, dependencies, data, model artefacts, hardware, media, trademarks and cultural materials. Preserve upstream notices. Record exceptions and unknown rights; quarantine unknown material from redistribution.
- **Acceptance:** Every distributed artefact has an identified rights basis and authority; software identifiers match the adopted decision; qualifying documentation has explicit notices; third-party terms are compatible; unknown or restricted items are excluded from release.

### AUD-004 — Reconcile IKAI AI-assistance licensing wording with current policy

- **Repository/path:** [IKAI/AI-ASSISTED-DEVELOPMENT.md](https://github.com/donfelohke/IKAI-Reflective-Computing/blob/main/AI-ASSISTED-DEVELOPMENT.md); [IKAI/LICENSING.md](https://github.com/donfelohke/IKAI-Reflective-Computing/blob/main/LICENSING.md); [shared FELOH copyleft policy](https://github.com/donfelohke/Black-Afrika/blob/main/docs/policies/FELOH-LIBRE-SOURCE-AND-COPYLEFT-POLICY-2026-12-30.md).
- **Class / severity:** Verified wording inconsistency / P2 — **RESOLVED ON MAIN**.
- **Evidence:** The earlier IKAI AI-assistance wording was corrected in PR #118, now represented by current main commit `bb62de96b3bdb83661f142a040de9e100674e2f8`. The current main workflow `Validate and build IKAI portal` passed on that commit.
- **Finding:** Historical inconsistency is resolved; retain this entry as provenance and do not reopen unless a new contradiction appears.
- **Dependency:** None for the recorded correction. Continue to preserve the work-class distinction in future changes.
- **Remediation:** Completed by PR #118; no additional correction is proposed.
- **Acceptance:** Current IKAI AI-assistance guidance, local `LICENSING.md` and shared policy use compatible work-class language; existing grants are not retroactively changed.

### AUD-005 — Evidence IKAI privacy controls in an implementation, not policy alone

- **Repository/path:** [IKAI/docs/privacy-model.md](https://github.com/donfelohke/IKAI-Reflective-Computing/blob/main/docs/privacy-model.md); [IKAI/SECURITY.md](https://github.com/donfelohke/IKAI-Reflective-Computing/blob/main/SECURITY.md); [IKAI/GOVERNANCE.md](https://github.com/donfelohke/IKAI-Reflective-Computing/blob/main/GOVERNANCE.md).
- **Class / severity:** Control gap / P1 before any participant-data study or deployment.
- **Evidence:** The privacy model requires purpose, authority, data inventory, processing location, access, persistence, export/correction and deletion records. It explicitly states that a policy document alone is not an implementation audit. The current tree contains `.github/workflows/validate.yml` and a static Jekyll portal build, but no dedicated functional test suite for prototype data flows. Security guidance says the repository does not assert automated scanning or branch protection.
- **Finding:** Privacy principles and required controls are documented; operational data-flow and test evidence for each actual prototype/study has not been established by this audit.
- **Dependency:** Inventory of implemented prototypes and their hardware/software revisions; `docs/privacy-model.md`; `docs/IKAI-COMPUTE-MIRROR-MK1-SPECIFICATION-2026-12-26.md`; any real data flows. Use synthetic data for validation where possible.
- **Remediation:** For each prototype, produce a data-flow diagram and threat model; test consent/withdrawal, capture-off, local-only operation, access, retention, export and deletion; document logs and failure states. Do not collect participant data until the relevant safeguards are approved and tested.
- **Acceptance:** Every active prototype has a named version, test report and data-flow record; tests demonstrate the declared controls; no diagnostic, scoring, face-identification, covert-monitoring or undisclosed cloud behaviour is introduced.

### AUD-006 — Refresh Gallery asset intake and approval state

- **Repository/path:** [Gallery/ASSET-MANIFEST.md](https://github.com/donfelohke/Gallery/blob/main/ASSET-MANIFEST.md); [Gallery/CURATION-QUEUE.md](https://github.com/donfelohke/Gallery/blob/main/CURATION-QUEUE.md); [Gallery/ASSET-APPROVAL-WORKFLOW.md](https://github.com/donfelohke/Gallery/blob/main/ASSET-APPROVAL-WORKFLOW.md).
- **Class / severity:** Control-readiness gap / P2; P1 for any proposed public asset lacking clearance.
- **Evidence:** The manifest states intake is in progress, says it does not approve assets for public release, and records its last review as 6 December 2026. It labels entries as candidate intake and says original bytes, provenance, rights and human review are required. The curation queue is recommendation-only and dated 31 October 2026. The asset-approval workflow labels itself proposed.
- **Finding:** The controls are conceptually sound, but the manifest and queue need a current reconciliation and the proposed workflow needs an explicit operational adoption decision. No asset is presumed cleared.
- **Dependency:** Original asset files, creator/source records, licences or written permissions, identifiable-person consent and channel-specific publication purpose.
- **Remediation:** Reconcile candidate entries against actual repository bytes; migrate admitted assets to the canonical lifecycle/rights/publication state model; record checksum and provenance; retain unresolved candidates as proposed or restricted; approve only named derivatives for named channels.
- **Acceptance:** Every admitted asset has a unique ID, repository path, integrity record, creator/source, rights basis, consent status, intended use, reviewer, decision date and channel conditions; no unapproved asset is linked from a public surface.

### AUD-007 — Verify WARENA reproducibility and operational claims against executable evidence

- **Repository/path:** [WARENA/README.md](https://github.com/donfelohke/WARENA-Digital/blob/main/README.md); [WARENA/docs/PROJECT-OVERVIEW-2026-12-29.md](https://github.com/donfelohke/WARENA-Digital/blob/main/docs/PROJECT-OVERVIEW-2026-12-29.md); [WARENA/CONTRIBUTING.md](https://github.com/donfelohke/WARENA-Digital/blob/main/CONTRIBUTING.md); [WARENA/GOVERNANCE.md](https://github.com/donfelohke/WARENA-Digital/blob/main/GOVERNANCE.md).
- **Class / severity:** Control gap / P2.
- **Evidence:** WARENA governance and contribution guidance require exact assumptions, commands, observed results, rollback/recovery and reproducibility evidence. The observed current workflow is named `Validate repository baseline` and passed; the workflow name/result alone does not establish a reproducible system build or operational deployment.
- **Finding:** The repository has a reproducibility plan, a proposal-stage environment runbook, and a passing test for one read-only historical archive-audit utility. The audit has not yet tied any claimed deployed host/system environment to a clean-build record, pinned inputs, command transcript and independent rerun.
- **Dependency:** Full WARENA tracked-file inventory; `docs/reproducibility-plan.md`; `docs/reproducible-environment-runbook.md`; `tests/test_maverik_source_audit.py`; `prototypes/maverik-historical/tools/maverik-source-audit.py`; declared Guix/Nix manifests, scripts and hardware assumptions where present.
- **Remediation:** Create or refresh reproducibility records for each executable artefact; pin upstream inputs and tool versions; document hardware and network assumptions; perform clean build/rebuild or explicitly classify the item as research/design only.
- **Acceptance:** Each claimed reproducible artefact has a commit-pinned recipe, dependency closure, environment, commands, exit status, output hashes where useful, and a second clean run or documented reason it cannot be reproduced.

### AUD-008 — Verify GENJE work-level authorship, media rights and release records

- **Repository/path:** [GENJE/README.md](https://github.com/donfelohke/GENJE-Digital-Natives/blob/main/README.md); [GENJE/LICENSING.md](https://github.com/donfelohke/GENJE-Digital-Natives/blob/main/LICENSING.md); [GENJE/CONTRIBUTING.md](https://github.com/donfelohke/GENJE-Digital-Natives/blob/main/CONTRIBUTING.md); [GENJE/GOVERNANCE.md](https://github.com/donfelohke/GENJE-Digital-Natives/blob/main/GOVERNANCE.md).
- **Class / severity:** Control gap / P2; P1 before public release of uncleared media.
- **Evidence:** Local guidance requires authorship, collaborators, credits, source assets, licensing, consent, privacy and release maturity. The root licensing guidance expressly separates music, samples, performance, choreography and audiovisual assets from software licences.
- **Finding:** The required rules are documented. A complete work-by-work rights, collaborator and publication-state reconciliation has not been evidenced in this audit. This is not a finding that a particular work is infringing.
- **Dependency:** Inventory of actual creative works and embedded third-party media; contributor and permission records.
- **Remediation:** Create or verify a per-work release ledger, linked to asset-level Gallery records where applicable. Distinguish research, draft, prototype, live practice, archive and public release.
- **Acceptance:** Every publicly released work has creator/collaborator credits, provenance, permitted use, consent where needed, third-party terms, attribution and an approved publication state.

### AUD-009 — Cross-check NAKEBUSEN public facts against its controlling service catalogue

- **Repository/path:** [NAKEBUSEN/docs/service-catalogue.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/docs/service-catalogue.md); [NAKEBUSEN/README.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/README.md); [NAKEBUSEN/GOVERNANCE.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/GOVERNANCE.md); [NAKEBUSEN/SECURITY.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/SECURITY.md).
- **Class / severity:** Release control / P1 for any public mismatch; no price defect asserted in this baseline.
- **Evidence:** The service catalogue identifies itself as the controlling record for approved service names, fixed prices, scope and publication conditions. It specifies Retouch & Styling KES 700; Sisterlocs Retie KES 1,500; Artificial Locs Installation KES 3,500, with scope and approval safeguards. The README and governance preserve Eldoret as the sole current operating base and **ONLY NAKEBUSEN TRANSACTS**.
- **Finding:** Canonical service authority is identifiable. A complete current-public-surface comparison, including all seven website routes, payment details, directions, contact handoffs and archived material, remains to be recorded.
- **Dependency:** Website source snapshot, current public fetch and owner confirmation for any operational facts that have changed.
- **Remediation:** Compare every live customer-facing claim with the service catalogue and payment policy. Keep enquiry distinct from appointment confirmation; preserve price/scope safeguards and the sole transaction boundary.
- **Acceptance:** All public service names, prices, scopes, payment recipient details, location and contact routes match the current specialist authority; no unsupported service, booking or availability promise remains.

### AUD-010 — Confirm founder profile and account-level presentation

- **Repository/path:** [Profile README.md](https://github.com/donfelohke/donfelohke/blob/main/README.md); [Profile CONTRIBUTING.md](https://github.com/donfelohke/donfelohke/blob/main/CONTRIBUTING.md); account-level About, pinned repositories, topics and security settings.
- **Class / severity:** Coverage gap / P2.
- **Evidence:** Profile README and contribution guidance establish the founder identity and require the profile to route to specialist sources rather than replace them. Documentation link validation passed on observed main commit `223b9c3bed477f1cda8fb62d5c22a583976d34f6`.
- **Finding:** Repository content was inspected; account-level metadata, pinned repository order and security settings were not accessible through this content review.
- **Dependency:** Authorized account-level read access or owner-provided screenshots/export of About, pins, topics and security settings.
- **Remediation:** Review description, website URL, pinned repository order, topics and security controls; compare each to the canonical repository register. Do not claim settings are enabled without direct read-back.
- **Acceptance:** Account-level settings are recorded with date and evidence; pins route to the intended eight-repository architecture; no stale or non-canonical repository destination remains.

### AUD-011 — Complete website source acceptance, then run browser release gates

- **Repository/path:** [Website/docs/RELEASE-CHECKLIST.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/RELEASE-CHECKLIST.md); [Website/docs/WEBSITE-AUDIT-DISCREPANCY-REGISTER.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/WEBSITE-AUDIT-DISCREPANCY-REGISTER.md); issues [#187](https://github.com/donfelohke/donfelohke.github.io/issues/187) and [#391](https://github.com/donfelohke/donfelohke.github.io/issues/391).
- **Class / severity:** Release gate / P1.
- **Evidence:** Static site validation, site checks and GitHub Pages deployment passed on main commit `806cd0e8c8b7eb69b60c6a98d7bccff517e02d4c`. Direct inspection of all eight production HTML routes on that SHA shows `index.html` has 122 `data-sw` strings and a language toggle, but all six secondary content routes (`about.html`, `nakebusen.html`, `practices.html`, `research.html`, `visit.html`, `work.html`) have zero `data-sw` strings and no language toggle; `404.html` also has none. Separately, the 13 route dictionaries and source-to-target parity audit are scoped to `preview/*.html`, not the current root production routes; all dictionaries remain DRAFT, with 662 mapped drafts, 249 locked terms, 77 genuinely unmapped units, 0/13 fully mapped routes and 0/13 human editorial reviews. Preview dictionary coverage therefore does not establish production-route parity. Issue #187 remains the real-browser/deployed-page acceptance gate; issue #391 tracks the six production secondary routes.
- **Finding:** Build and deployment evidence is positive, but the current production site is not bilingual across its six secondary routes. The 13-route preview translation inventory is a separate surface and remains entirely draft; it cannot be used as proof that the production site meets the bilingual release requirement. Real-browser/device/accessibility acceptance is also incomplete.
- **Dependency:** Complete EN/SW parity for all seven production routes (including accessible names, navigation and metadata), complete the separately scoped 13-route preview mapping with zero unmapped units, obtain fluent Kenyan Kiswahili editorial review and owner sign-off, and test the current deployed SHA in real browsers and assistive technologies.
- **Remediation:** Complete the translation inventory without promoting drafts or locked terms to approved translations; review visible text, metadata, accessible names, navigation and error/success states; execute the full #187 viewport, keyboard, screen-reader, focus, contrast, zoom, reduced-motion, CTA and live-route matrix.
- **Acceptance:** All seven production routes have complete EN/SW parity, accessible names, navigation and metadata; the 13 preview routes have complete source-unit disposition and semantic parity with zero unmapped units; fluent human editorial review and owner approval are recorded. Browser report identifies deployed SHA, routes, devices, viewport sizes, assistive technologies, results and defects; critical/high defects are fixed and re-tested before closing the release gate.

### AUD-012 — Establish enforceable main-branch review and status-check controls

- **Repository/path:** `main` branch settings and repository rulesets for all eight repositories; current visible rulesets are [Website protect-main](https://github.com/donfelohke/donfelohke.github.io/rules/25816590) and [Black-Afrika protect-main](https://github.com/donfelohke/Black-Afrika/rules/25816591).
- **Class / severity:** Governance/security control gap / P1 for repositories publishing production-facing or rights-sensitive changes; P2 for the remaining documentation-only repositories.
- **Evidence:** GitHub branch metadata reports `protected=true` only for Website and Black-Afrika. Founder profile, WARENA, GENJE, IKAI, NAKEBUSEN and Gallery report `protected=false`; their repository rulesets endpoint returned an empty list. The two active rulesets enforce only `deletion` and `non_fast_forward`, and both grant repository-role bypass mode `always`. No required PR review or status-check rule appears in the visible ruleset definitions. The branch-protection detail endpoint returned HTTP 403 for Website and Black-Afrika, so legacy protection details could not be independently verified.
- **Finding:** Six default branches have no visible active repository ruleset; the two existing rulesets protect against deletion and force-push but do not enforce the review/CI gates described in repository contribution guidance.
- **Dependency:** Owner/admin decision on required review count, status checks, emergency bypass policy and treatment of repositories where the workflow is documentation-only. The connected integration did not provide branch-protection administration access.
- **Remediation:** Design one consistent main-branch protection baseline. Require pull requests for substantive changes; require the repository's relevant validation workflows; block force-push and deletion; restrict bypass to a documented emergency role/process; record any justified repository-specific exception. Do not enable required checks until their exact check names and successful branch runs are verified.
- **Acceptance:** All eight main branches have an active, readable ruleset or an explicitly approved exception; rules require PR review and the correct passing checks; bypass is restricted and documented; a test PR demonstrates that direct push or missing checks cannot bypass the intended gate; settings are re-read after application.

### AUD-013 — Add explicit SPDX identifiers to first-party Python source modules

- **Repository/path:** Website `tests/test_design_and_integrity.py`, `tests/test_pages.py`, `tests/test_site.py`; WARENA `tests/test_maverik_source_audit.py`, `prototypes/maverik-historical/tools/maverik-source-audit.py`.
- **Class / severity:** Verified source-header omission against the adopted policy / P2.
- **Evidence:** Direct inspection of all five first-party Python files found no `SPDX-License-Identifier` header at the original snapshot. The WARENA pair is now corrected on current main by PR #153 (`3e081c5a`). The three Website test modules remain proposed in PR #431, whose refreshed static validation, site checks and Pages workflow all pass on the reconciled PR head.
- **Finding:** WARENA's two omissions are resolved on main. The Website's three source-header additions remain unmerged; no runtime or licence-grant defect is asserted.
- **Dependency:** Human review and merge decision for Website PR #431; preserve executable shebangs as line one.
- **Remediation:** WARENA correction completed. Website correction remains isolated in PR #431; keep application behavior unchanged.
- **Acceptance:** WARENA headers verified on current main; Website PR #431's three checks pass on its reconciled head and the diff contains only the three intended source-header additions.

### AUD-014 — Disable persisted checkout credentials in Gallery CI

- **Repository/path:** [Gallery/.github/workflows/validate.yml](https://github.com/donfelohke/Gallery/blob/main/.github/workflows/validate.yml).
- **Class / severity:** Security hardening gap / P2.
- **Evidence:** Review of all eight repository workflow definitions found that seven use `persist-credentials: false` on checkout. Gallery's validation workflow uses the same pinned `actions/checkout` SHA but did not disable credential persistence. Its workflow has read-only `contents: read` permission and does not need a persisted Git credential for subsequent steps.
- **Finding:** Gallery is the sole workflow with this avoidable credential-persistence setting.
- **Dependency:** Gallery workflow validation on the PR head.
- **Remediation:** Add `with: persist-credentials: false` to the checkout step without changing permissions, action pin or validation logic.
- **Acceptance:** Gallery PR [#77](https://github.com/donfelohke/Gallery/pull/77) passes its governance-baseline workflow; the final workflow retains read-only permissions and does not persist checkout credentials.

### AUD-015 — Align Kiswahili reviewer instructions with approved payment terminology

- **Repository/path:** [Website/translations/KISWAHILI-HUMAN-REVIEW-PACK.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/translations/KISWAHILI-HUMAN-REVIEW-PACK.md), [Website/preview/README.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/preview/README.md), and [Website/preview/MIGRATION-MAP.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/preview/MIGRATION-MAP.md); controlling sources: [NAKEBUSEN/docs/payments-and-support.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/docs/payments-and-support.md) and [Website/docs/PUBLIC-FACTS-REGISTER.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/PUBLIC-FACTS-REGISTER.md) PF-045.
- **Class / severity:** Verified editorial-control inconsistency / P2.
- **Evidence:** The human-review pack, preview README and migration map retained “M-PESA Buy Goods” or “Buy Goods Till” wording. The controlling NAKEBUSEN payment record and website PF-045 approve merchant FELIX LWOVA and Till 3511456 but explicitly prohibit “Buy Goods” in customer-facing copy. The payment sticker may contain provider wording; that does not authorise reproducing it in public copy. The November native-experience document is explicitly historical and is intentionally not treated as active copy.
- **Finding:** A translation reviewer could preserve wording that the commercial authority expressly excludes from customer-facing publication.
- **Dependency:** Translation editorial pack and route-level copy review; no change to payment destination or transaction process.
- **Remediation:** Corrected the reviewer instruction and both active preview/migration references to preserve merchant FELIX LWOVA and Till 3511456 while explicitly prohibiting “Buy Goods” in customer-facing copy. The three-file correction is proposed in [Website PR #434](https://github.com/donfelohke/donfelohke.github.io/pull/434).
- **Acceptance:** Reviewer pack, preview README, migration map, translation governance and NAKEBUSEN payment authority agree on exact customer-facing payment terminology; no draft or published route reintroduces the prohibited label.
  
### AUD-016 — Keep the flagship preview within the static HTML/CSS architecture

- **Repository/path:** [Website/preview/README.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/preview/README.md); [Website/preview/index.html](https://github.com/donfelohke/donfelohke.github.io/blob/main/preview/index.html); [Website/preview/assets/site.js](https://github.com/donfelohke/donfelohke.github.io/blob/main/preview/assets/site.js); the remaining preview routes share the same script.
- **Class / severity:** Architecture and release-control gap / P1 before preview promotion; not a defect in the current root Pages site.
- **Evidence:** The preview README identifies the directory as a standalone redesign proposal isolated from the existing root website. Its HTML loads `assets/site.js`; the script dynamically modifies route content and language controls and uses browser storage for a persistent language-preview preference. The current root website remains separately published. The approved website architecture is static HTML/CSS without an executable JavaScript runtime.
- **Finding:** Promoting the preview unchanged would introduce a JavaScript runtime and persisted browser state that do not meet the approved static-site constraint. The isolation boundary currently prevents this from being a live-site defect.
- **Dependency:** Preserve the no-runtime architecture while completing bilingual route design and the 13-route translation acceptance work in AUD-011.
- **Remediation:** Replace the runtime language toggle with native, accessible links between explicit English and Kiswahili static routes; use correct document-language metadata and route-level navigation. Remove `site.js`, localStorage and executable inline handlers. Keep structured-data JSON-LD separate from executable code.
- **Acceptance:** The promoted site has no executable JavaScript, no local/session storage, no remote runtime dependencies, and provides complete EN/SW navigation through ordinary links; keyboard and screen-reader tests pass on all published routes.

### AUD-017 — Remove competing controlled mirrors of the canonical dictionary

- **Repository/path:** The authoritative master is [Black-Afrika/docs/FELOH-CANONICAL-DICTIONARY-AND-METADATA-VOCABULARY-2026-12-29.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-CANONICAL-DICTIONARY-AND-METADATA-VOCABULARY-2026-12-29.md). Divergent local copies exist at the same path in the founder profile, Website, WARENA, GENJE, IKAI, NAKEBUSEN and Gallery repositories.
- **Class / severity:** Verified cross-repository semantic/source-control divergence / P1 for canonical identity, terminology or metadata changes; P2 for non-substantive editorial drift.
- **Evidence:** Read the master and all seven local copies at the current-main SHAs in §2. The master is 339 lines (blob `e0ddb2035e8344da5ee39b6695c27afeabbf1a93`). The founder-profile copy is 307 lines; the Website and IKAI copies are 356 lines; WARENA, GENJE and NAKEBUSEN copies are 336 lines; the Gallery copy is 328 lines. The seven copies resolve to four distinct content hashes, none matching the master. Diff inspection confirms different governing-domain sections and different final FELOH/Black-Afrika/Corpus role descriptions. The copies label themselves “controlled mirror” in their local headers; the master maintenance protocol says to update the central dictionary first and prefer a short pointer over long competing definitions.
- **Finding:** Readers can encounter materially different canonical identity, repository-domain and terminology wording depending on which repository they read. The stated mirror relationship is not being maintained. This is not resolved by the fact that each file links to Black-Afrika.
- **Dependency:** Black-Afrika remains the sole authority for shared identity and terminology. Specialist repositories remain authoritative for their own operational facts, implementation, research protocols and creative works.
- **Remediation:** Replace each of the seven long duplicate dictionaries with a concise local pointer to the Black-Afrika master. Keep genuinely specialist terminology in a local glossary or domain document, not in a copied cross-ecosystem master. Update indexes only where the link target changes. Deliver seven independent PRs, one per repository, and verify the final content hashes/links after merge.
- **Acceptance:** All seven local paths explicitly identify themselves as pointers, not controlled copies; each links to the exact master path; no local copy republishes conflicting shared definitions; the master remains unchanged by mirror cleanup; all six repository documentation checks pass.

### AUD-018 — Enforce unique source and claim identifiers

- **Repository/path:** [Black-Afrika/docs/source-register.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/source-register.md); [Black-Afrika/docs/claim-register.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/claim-register.md); [Black-Afrika/research/claims/claim-ledger.md](https://github.com/donfelohke/Black-Afrika/blob/main/research/claims/claim-ledger.md).
- **Class / severity:** Verified research-provenance integrity defect / P1 for claims that depend on a collided source ID; P2 for duplicate records that do not change the underlying source.
- **Evidence:** At the observed main snapshot, the source register contained 269 source rows but only 257 unique IDs. Four `SRC-CSOV-20261230-010` through `-013` identifiers each referred to two different works/institutions. Six `SRC-SAGE` rows were repeated in a duplicate section; two loc-care research rows were duplicated with slightly different metadata. The claim register contained 22 claim headings but reused `CLM-0013` for two different claims. The separate `research/claims/claim-ledger.md` remains a clearly labelled empty scaffold, not the populated initial claim register.
- **Finding:** Identifier collision makes provenance resolution ambiguous: a citation key can point to more than one source or claim. Duplicate rows also inflate source counts and create inconsistent source descriptions.
- **Dependency:** Black-Afrika owns the shared source/claim registers; specialist repositories remain responsible for domain-specific evidence and primary-source interpretation.
- **Remediation:** Focused correction is proposed in [Black-Afrika PR #321](https://github.com/donfelohke/Black-Afrika/pull/321): remove the duplicate Sage block, consolidate duplicate loc-care source rows, assign distinct IDs to the four reused political-economy sources, add a uniqueness/non-reuse rule, and renumber the second claim to `CLM-0022`.
- **Acceptance:** On the PR head, all 261 retained source rows have unique IDs and all 22 claim headings have unique IDs; source descriptions and limitations are preserved; documentation validation passes. Do not treat this register cleanup as verification of the substantive claims or external sources.

### AUD-019 — Correct IKAI's unverified gendered name claim

- **Repository/path:** [Website/docs/PUBLIC-FACTS-REGISTER.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/PUBLIC-FACTS-REGISTER.md), PF-040; controlling context: [Black-Afrika canonical dictionary](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-CANONICAL-DICTIONARY-AND-METADATA-VOCABULARY-2026-12-29.md), §4 “IKAI language note”; [IKAI/docs/IKAI-NAME-NOTE.md](https://github.com/donfelohke/IKAI-Reflective-Computing/blob/main/docs/IKAI-NAME-NOTE.md).
- **Class / severity:** Verified semantic/evidence mismatch / P2; P1 if repeated as a public linguistic or cultural fact.
- **Evidence:** Website PF-040 states “IKAI is a Turkana female name meaning ‘home’” and labels it F2. The current Black-Afrika dictionary and IKAI name note instead record founder-provided context associating **Akai** with **house / homestead**, with **Ikai/Ekai** only reported as spelling variants. They explicitly state that the spelling relationship, pronunciation, morphology, usage and gendered naming are not independently established; no gendered naming rule may be asserted.
- **Finding:** PF-040 promotes an attributed, uncertain language account into a definitive gendered name and gloss. That conflicts with the controlling language note and the corpus glossary.
- **Dependency:** Founder attribution may be retained; independent linguistic/community validation remains outstanding. Do not infer a gendered naming rule from the founder's account.
- **Remediation:** Corrected wording is proposed in [Website PR #436](https://github.com/donfelohke/donfelohke.github.io/pull/436). Preserve Akai as the clearest founder-provided word-level gloss; label Ikai/Ekai as reported variants and retain uncertainty.
- **Acceptance:** PF-040 matches the canonical dictionary and IKAI name note; no active public or internal index describes IKAI as a verified female name or states a settled “home” translation; no linguistic validation is implied.

### AUD-020 — Supersede stale Eldoret location correction in dated operations research

- **Repository/path:** [NAKEBUSEN/docs/ELDORET-LOC-CARE-OPERATIONS-AND-REGULATORY-VERIFICATION-2026-11-24.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/docs/ELDORET-LOC-CARE-OPERATIONS-AND-REGULATORY-VERIFICATION-2026-11-24.md); current authority: [NAKEBUSEN/docs/service-catalogue.md](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/docs/service-catalogue.md) and [Malel local-area access directory](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/docs/MALEL-LOCAL-AREA-ACCESS-AND-WALK-IN-DIRECTORY-2026-12-27.md).
- **Class / severity:** Verified stale-current-facts note / P2; not a confirmed live-site defect.
- **Evidence:** The dated operations research record's 6 December correction still prescribes “Beside King's Square” and an older map URL, and says not to publish F743+R35. The later owner-supplied 27 December record and current Service Catalogue use F743+R35 · Malel · C39 and a different map pin. The Malel directory states King's Square has a distinct plus code F753+3CJ and that the exact relationship and shop entrance remain unverified.
- **Finding:** A reader consulting the older correction could use a superseded destination or incorrectly describe King's Square as the immediate location. The newer Service Catalogue is authoritative, but the dated research document lacks an explicit supersession notice.
- **Dependency:** Owner-supplied destination pin and current Service Catalogue; field verification of the exact entrance remains outstanding.
- **Remediation:** [NAKEBUSEN PR #113](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/pull/113) adds a dated supersession notice, retains the old correction as history, identifies the current map pin, and preserves the entrance/landmark uncertainty.
- **Acceptance:** The dated record clearly distinguishes the 6 December historical correction from the 27 December current destination anchor; no current document directs visitors to the retired map URL or states “Beside King's Square” as a verified entrance.

### AUD-021 — Make shared source and claim registers discoverable and unambiguous

- **Repository/path:** [Black-Afrika/docs/README.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/README.md); [Black-Afrika/research/README.md](https://github.com/donfelohke/Black-Afrika/blob/main/research/README.md); [Black-Afrika/research/claims/claim-ledger.md](https://github.com/donfelohke/Black-Afrika/blob/main/research/claims/claim-ledger.md); [Black-Afrika/docs/source-register.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/source-register.md); [Black-Afrika/docs/claim-register.md](https://github.com/donfelohke/Black-Afrika/blob/main/docs/claim-register.md).
- **Class / severity:** Research-governance discoverability/control gap / P2.
- **Evidence:** The shared source register and bounded initial claim register were not linked from the main docs index or research index. The separate generic research claim-ledger file contains only a placeholder row and is labelled a scaffold, but does not explain its relationship to the populated initial claim register. The research README does instruct contributors to extend existing source and claim identifiers rather than create parallel registers.
- **Finding:** Contributors may not find the shared source/claim controls or may mistake the empty scaffold for the canonical populated register. The registers' different maturity and scope are not surfaced through navigation.
- **Dependency:** Preserve the source register's PROPOSAL status and the initial claim register's bounded source-page scope; programme-specific claim ledgers remain locally owned.
- **Remediation:** [Black-Afrika PR #322](https://github.com/donfelohke/Black-Afrika/pull/322) indexes the shared registers, labels the generic ledger as an empty template, and explains the boundaries without changing any research claims.
- **Acceptance:** Both indexes expose the correct records and maturity caveats; the empty scaffold is clearly non-authoritative; contributors are directed to extend existing identifiers and programme-specific ledgers rather than create parallel registers.

## 4. Path-level inventory and review state

The companion [eight-repository file inventory](FELOH-EIGHT-REPOSITORY-FILE-INVENTORY-2026-12-30.csv) records every tracked path from the eight observed default-branch trees, its repository SHA, initial artefact class and review state.

- **1,132 paths inventoried** across eight repositories; all tree responses reported `truncated=false`.
- **62 paths marked TARGETED_REVIEW**: selected authority, claim, route-language, commercial-boundary and asset-governance sections were inspected. This is not a full-file approval.
- **1,070 paths marked INVENTORIED_NOT_REVIEWED**: path and artefact class recorded; individual content review remains pending.
- Classification is an initial triage aid based on repository path and file type. It does not prove the file's content, security, rights, correctness, operational status or release suitability.
- Artefact classification was corrected to distinguish CSS, executable source and actual media. The snapshot contains 15 stylesheets, 2 executable-source files and 1 media asset (IKAI's SVG mark); Gallery contains no media binaries. The Website preview JavaScript remains isolated from the current root site and is tracked separately under AUD-016.
- The inventory records the exact observed main SHA for each repository. Refresh it whenever any repository main changes.

### AUD-022 — Refresh Gallery curation provenance and canonical repository links

- **Repository/path:** [Gallery/ASSET-MANIFEST.md](https://github.com/donfelohke/Gallery/blob/main/ASSET-MANIFEST.md); [Gallery/CURATION-QUEUE.md](https://github.com/donfelohke/Gallery/blob/main/CURATION-QUEUE.md); [Gallery/docs/PORTFOLIO-ALIGNMENT-2026-12-19.md](https://github.com/donfelohke/Gallery/blob/main/docs/PORTFOLIO-ALIGNMENT-2026-12-19.md).
- **Class / severity:** Verified documentation freshness and canonical-link drift / P2.
- **Evidence:** The Gallery manifest's last-review date is 6 December although the 30 December tree still contains no asset binaries and the candidate/approval state remains unchanged. The curation queue shows only its original 31 October date despite later content references and current prices. The manifest points to the retired `feloh-corpus` alias and both the manifest and queue link to the retired `Genje` alias. The portfolio alignment note still refers to the execution register in `feloh-corpus`. The aliases redirect, but the canonical repository names are Black-Afrika and GENJE-Digital-Natives.
- **Finding:** Readers receive stale review metadata and non-canonical repository destinations. The content does correctly state that candidate assets are not approved and source binaries are not yet deposited; this finding does not assert an asset-rights or publication breach.
- **Dependency:** Black-Afrika is the shared authority; GENJE-Digital-Natives owns its launch brief; Gallery retains asset-level rights and publication authority.
- **Remediation:** [Gallery PR #79](https://github.com/donfelohke/Gallery/pull/79) refreshes the review dates, records the unchanged no-binary/no-approval state, and updates links to canonical repository paths while retaining original curation history.
- **Acceptance:** The manifest and queue distinguish original curation from latest review; current authority and GENJE links use canonical slugs; no candidate is promoted to admitted, rights-cleared or approved by the documentation refresh.

### AUD-023 — Remove withdrawn independent-work payment/support language from live website routes

- **Repository/path:** [Website/index.html](https://github.com/donfelohke/donfelohke.github.io/blob/main/index.html), [Website/work.html](https://github.com/donfelohke/donfelohke.github.io/blob/main/work.html), [Website/tests/test_site.py](https://github.com/donfelohke/donfelohke.github.io/blob/main/tests/test_site.py). Controlling sources: [Website/docs/CONTENT-GOVERNANCE.md](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/CONTENT-GOVERNANCE.md), [superseded payment-route record](https://github.com/donfelohke/donfelohke.github.io/blob/main/docs/INDEPENDENT-WORKS-PAYMENTS-AND-SUPPORT-2026-12-21.md), and [NAKEBUSEN payment policy](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/blob/main/docs/payments-and-support.md).
- **Class / severity:** Verified live commercial-boundary copy defect / P1.
- **Evidence:** Current main homepage and work page still say a dedicated independent-work payment destination is “still being verified”, describe “voluntary support”, and invite “independent-work support”. Current Website content governance says independent-work correspondence is non-financial and no separate donation, contribution or payment route may be published. The redacted supersession record says the 21 December route was withdrawn after the 27 December reaffirmation. NAKEBUSEN payment policy confirms that NAKEBUSEN is the sole transaction authority and independent-work correspondence is non-financial.
- **Finding:** The live copy implies a possible separate contribution route after that route was withdrawn. Although it does not publish payment identifiers, it contradicts the current commercial boundary and can invite a payment enquiry that the governance rules prohibit.
- **Dependency:** Owner-approved commercial boundary; no separate payment route is authorised.
- **Remediation:** [Website PR #437](https://github.com/donfelohke/donfelohke.github.io/pull/437) replaces the stale support wording on both routes with explicit non-financial collaboration copy, updates the homepage Kiswahili candidate, and adds regression tests to prevent reintroduction.
- **Acceptance:** Neither live route refers to a pending independent-work payment destination, voluntary monetary support, donations or contributions; both explicitly state that independent-work correspondence is non-financial and ONLY NAKEBUSEN TRANSACTS commercially. Static validation and Site checks passed on PR head `b20e910d96f35fddcb9d4288b7db3d87ab7f3b6e` (runs #2403 and #1200). The Pages build passed but deploy was skipped for the PR event (run #2100). Kiswahili wording remains subject to human editorial review; the PR does not certify bilingual release acceptance.

## 4. Repository-by-repository coverage ledger

A recursive Git tree read was completed for all eight default branches. All eight responses reported `truncated=false`. The resulting inventory contains **1,132 tracked files** across the portfolio. These counts are a dated inventory snapshot, not a semantic review of every file.

| Repository | Tracked files | Workflow definitions | Test files / executable validation | Current disposition |
|---|---:|---|---|---|
| Website | 222 | `.github/workflows/html-check.yml`; `.github/workflows/pages.yml`; `.github/workflows/site-checks.yml` | `tests/test_design_and_integrity.py`; `tests/test_pages.py`; `tests/test_site.py` | Static validation and Pages deployment passed; browser and bilingual release gates open |
| Founder profile | 33 | `.github/workflows/documentation-links.yml` | Offline local Markdown link check; no separate test suite | Link validation passed; account-level metadata not inspected |
| Black-Afrika | 423 | `.github/workflows/ecosystem-link-integrity.yml`; `.github/workflows/knowledge-base-validation.yml` | Documentation assertions and cross-repository link checks; no separate unit-test suite | Knowledge-base validation passed; main link run #1014 passed including advisory external URL audit; PR run #1043 passed local checkout/link/rendered-route checks; PR-event external URL audit skipped |
| WARENA | 159 | `.github/workflows/validate.yml` | `tests/test_maverik_source_audit.py`; `prototypes/maverik-historical/tools/maverik-source-audit.py` | Baseline validation passed; SPDX source-header correction #153 is on main; tested utility is a read-only historical archive metadata audit, not host/system reproducibility |
| GENJE | 72 | `.github/workflows/validate.yml` | Documentation contract assertions; no separate test directory or executable test suite | Baseline validation passed; per-work rights/release ledger review open |
| IKAI | 109 | `.github/workflows/validate.yml` | Static portal validation/build; no dedicated functional test suite for prototype data flows | Portal build passed; licensing wording correction #118 is on main; privacy implementation evidence remains open |
| NAKEBUSEN | 76 | `.github/workflows/validate.yml` | Service-catalogue, price, payment-boundary and required-document assertions; no separate test directory | Baseline validation passed; public facts reconciliation still required |
| Gallery | 38 | `.github/workflows/validate.yml` | Asset-manifest and governance assertions; no separate test directory | Governance baseline passed; checkout credential hardening proposed in PR #77; intake refresh and operational approval-state review open |

### 4.1 Main-branch protection read-back

GitHub branch metadata and repository rulesets were inspected for all eight repositories.

| Repository | `main` protected flag | Active repository ruleset |
|---|---|---|
| Website | true | `protect-main` — active |
| Founder profile | false | None returned |
| Black-Afrika | true | `protect-main` — active |
| WARENA | false | None returned |
| GENJE | false | None returned |
| IKAI | false | None returned |
| NAKEBUSEN | false | None returned |
| Gallery | false | None returned |

The two visible rulesets (Website and Black-Afrika) enforce only branch deletion and non-fast-forward prevention. Both allow repository-role bypass with mode `always`. No required pull-request review or required status-check rule was present in the returned ruleset definitions. The branch-protection detail endpoint returned HTTP 403 for the protected branches, so any additional legacy protection settings could not be independently read through this connection.

### 4.2 Coverage limitation

The **tracked-file inventory is complete for the eight default-branch tree snapshots** (1,132 files; no tree response was truncated). The semantic review is not complete: not every Markdown claim, code path, workflow step, dependency, binary/asset right, generated artifact, external source or repository setting has been examined. The inventory establishes the file universe; it does not certify the contents. The account-level settings and protected-branch detail endpoints remain partially inaccessible.

## 5. Tranche plan and exit criteria

### Tranche A — Cross-repository integrity
1. Current-main run #1014 has completed successfully; retain its exact SHA and re-run after future main changes.
2. Confirm all eight canonical repository checkouts and local routes.
3. Record external URL results and classify intentional archive/historical references.
4. Fix only verified broken current destinations in focused PRs.

**Exit:** current-main link-integrity workflow passes with exact SHA and run evidence.

### Tranche B — Semantic and source audit
1. Generate fresh tracked-file inventories for all eight repositories.
2. Classify each path: source, policy, research, data, code, asset, generated, archive or operational record.
3. Review claims, citations, evidence labels, maturity, supersession and specialist ownership.
4. Record findings by path, line/section where stable, source and owner.

**Exit:** every tracked path has a disposition; material claims have traceable evidence or an explicit unknown/limitation.

### Tranche C — Rights, security and provenance
1. Complete the artefact-level rights ledger across all repositories.
2. Review dependencies, licences, notices, provenance and redistribution rights.
3. Check security policies against actual GitHub settings and workflow configuration where access permits.
4. Inspect Gallery candidate/admitted asset states and creative work rights.
5. Check IKAI privacy and participant-data controls against actual implementations.

**Exit:** no material release artefact has unknown rights; sensitive-data and security controls are either tested or clearly marked not implemented/not verified; no restricted material is released.

### Tranche D — Reproducibility and implementation claims
1. Inventory executable artefacts, build systems, scripts, tests, configurations and hardware assumptions.
2. Distinguish architecture, prototype, tested implementation and live deployment.
3. Run clean, commit-pinned reproducibility checks where executable artefacts exist.
4. Record commands, environment, dependencies, output, exit status and logs.
5. Reconcile README and website claims with implementation evidence.

**Exit:** every material implementation claim is supported by reproducible evidence or downgraded to research/proposal/unknown.

### Website release gates — after Tranches A–D
Proceed to issues #187 and #391 only after the shared source, rights and implementation review is reconciled. Browser acceptance and Kiswahili review are separate human verification activities and cannot be substituted by CI.

## 6. Audit record requirements

Every new finding or update must include:

- Finding ID and exact repository/path.
- Observed commit SHA and inspection date.
- Finding class and severity with rationale.
- Evidence: direct source, workflow run, command output or review record.
- Dependency and responsible specialist authority.
- Remediation proposal and affected surfaces.
- Measurable acceptance criteria.
- PR/commit and re-test evidence when resolved.
- Residual risk or explicit reason for deferral.

A finding may be closed only when the acceptance criteria are demonstrated on the relevant current commit. A merged PR, green documentation workflow or policy statement alone is not sufficient.

## 7. Current disposition

**ACTIVE AUDIT — DO NOT CLOSE.**

- Tranche A: current-main ecosystem link-integrity run #1014 passed on the observed SHA, including the advisory external URL audit; PR run #1043 passed on the latest audit-register head.
- Tranche B: incomplete; full tracked-file semantic review remains open.
- Tranche C: policy baselines exist; artefact-level rights, security settings and implementation privacy checks remain incomplete.
- Tranche D: baseline workflows pass; executable artefact and clean reproducibility review remains incomplete.
- Website release gates: #187 and #391 remain open.

This register is an evidence-backed starting point for the next focused PRs. It does not certify legal compliance, security, accessibility, privacy, production readiness or completeness of the portfolio.
