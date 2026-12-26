# FELOH Portfolio Assurance Matrix — 27 December 2026

**Status:** Phase 2 audit snapshot · evidence-based · incomplete  
**Scope:** Eight owned public repositories at their respective `main` heads fetched on 27 December 2026.  
**Purpose:** Separate documented intent, implementation present in source, and independently verified behaviour. This is a bounded first tranche, not a complete file-by-file audit.

## 1. Repository inventory

| Repository | Main commit | Tracked files | `docs/` files | Workflow files | Tracked test directory | GitHub description | Homepage | Topics | Root licence |
|---|---|---:|---:|---:|---|---|---|---|---|
| Website | `4469185dd11ce5729b01b9c74822756a6ac9b1f9` | 147 | 96 | 3 | Yes — `tests/test_site.py` | Missing | Missing | None | GPL-3.0 |
| FELOH Corpus | `6932d37a4f800550f3b9e51c33979d214838cf55` | 311 | 240 | 2 | No `tests/` directory | Missing | Missing | None | GPL-3.0 |
| WARENA | `4582466945eaffd5edb9c3d28ba5d09c2968327b` | 145 | 131 | 1 | Yes — `tests/test_maverik_source_audit.py` | Missing | Missing | None | GPL-3.0 |
| GENJE | `6540e1a0f9d14d860f441fb706ee226cdf68647d` | 58 | 48 | 1 | No `tests/` directory | Missing | Missing | None | GPL-3.0 |
| IKAI | `7230f72036a20ef9a0431a85d6b452cb743929b3` | 95 | 52 | 1 | No `tests/` directory | Missing | Missing | None | GPL-3.0 |
| NAKEBUSEN | `99695dc4746a35d575a212364ad69b77ae7ed56e` | 60 | 50 | 1 | No `tests/` directory | Missing | Missing | None | GPL-3.0 |
| Gallery | `34dec4708950912b1c2f0ea8dbb713465684ea4b` | 31 | 16 | 1 | No `tests/` directory | Missing | Missing | None | GPL-3.0 |
| Profile | `9b0d137fd75acbd46b59c984b70cc1ace3e416bc` | 27 | 17 | 1 | No `tests/` directory | Present | Missing | None | No root licence file |

All eight recursive Git trees were complete (not truncated). The GitHub repository metadata endpoint returned no homepage and no topics for all eight repositories; seven of eight descriptions are null. The profile repository is the only one with a description. These are verified metadata omissions, not a judgement about repository content.

## 2. Evidence matrix — first tranche

| Repository / exact path | Finding | Evidence and confidence | Severity | Recommended action | Observable acceptance |
|---|---|---|---|---|---|
| Website — `.github/workflows/pages.yml`, `tests/test_site.py`, `docs/ARCHITECTURE.md`, `docs/ACCESSIBILITY.md` | Static source regression coverage exists and checks page semantics, customer journey, fixed service prices, commercial boundary, translation markers, and Pages staging of `research.html`. It is not a browser or assistive-technology test. | Direct source inspection; high confidence. Pages workflow has read-only contents permission, pinned action SHAs and separate validate/build/deploy jobs. | P1 acceptance gap | Complete the existing #187 real-browser test plan; add browser automation only if it remains compatible with the static/no-framework constraint and offers clear value. | Dated desktop/mobile browser report tied to deployed commit; EN/SW, keyboard/focus, screen-reader, contrast, reflow and contact hand-off results. |
| FELOH Corpus — `.github/workflows/knowledge-base-validation.yml`, `.github/workflows/ecosystem-link-integrity.yml`, `EVIDENCE-AND-PROVENANCE-METHOD.md`, `EVIDENCE-AND-EDITORIAL-STANDARDS.md` | Workflow enforces selected required files and fixed public wording; local cross-repository Markdown/HTML/Org links are blocking; external URL audit is advisory and skipped on PR events. No `tests/` directory was found. | Direct source inspection; high confidence. Exact-head PR validation passed on #257; the post-merge link check was queued at the final fetch and must not be called passed until its push run completes. | P1/P2 coverage and provenance gap | Build a claim-level audit matrix and inspect research records against the stated evidence policy. Keep external URL outcomes distinct from offline local-link results. | Every sampled claim has exact source locator, source class/status, date, limitations and contradiction state; external scan report retained with triage. |
| WARENA — `.github/workflows/validate.yml`, `tests/test_maverik_source_audit.py`, `docs/FOUNDATIONS.md`, `docs/QUALITY-AND-ASSURANCE-2026-12-03.md` | CI validates a selected documentation baseline and runs standard-library tests. The sole tracked test file exercises read-only MAVERIK archive metadata inspection and unsafe archive paths; it does not qualify Guix builds, services, workstation images, network deployments or backup restoration. | Direct source inspection; high confidence. | P1 qualification gap | Keep system/service maturity at research or proposal unless a named host, revision, build, test and recovery record exists. Select one bounded reproducibility target for the next technical validation tranche. | Clean checkout build/evaluation with pinned inputs; recorded host/toolchain, commands, outputs, failure modes and restore/rollback evidence. |
| GENJE — `.github/workflows/validate.yml`, `docs/FOUNDATIONS.md`, `docs/QUALITY-AND-ASSURANCE-2026-12-03.md`, `docs/GENJE-SOURCE-REGISTER-AND-WORK-RECORD-TEMPLATES-2026-11-21.md` | CI is a documentation/boundary baseline; no `tests/` directory was found. Governance documents correctly distinguish artist interpretation from attested language and separate creative intent, credits, rights and consent. | Direct source inspection; high confidence. | P2 evidence/production readiness gap | Populate source and work records only when real sources, collaborators, recordings or performances exist; do not create fictitious examples as evidence. | A real work record has source IDs, versioned tools, credited roles, rights/consent scope, status and review decision; any interoperability claim has fixtures and human review. |
| IKAI — `.github/workflows/validate.yml`, `docs/FOUNDATIONS.md`, `docs/RESEARCH-PROTOCOL.md`, `docs/research-evidence-and-release-criteria.md`, `docs/IKAI-COMPUTE-MIRROR-EXPERIMENTAL-PROTOCOL-2026-12-26.md`, `docs/privacy-model.md` | CI checks required documents and builds the static Jekyll portal; deployment is fail-closed behind `IKAI_PAGES_ENABLED=true`. No `tests/` directory was found. Experimental protocol defines measurements and privacy constraints but is explicitly proposed/research, not evidence of hardware results. | Direct source inspection; high confidence. | P1 research validation gap | Choose one bounded optical experiment, freeze acceptance criteria before the run, and capture instrument/geometry/raw observations/uncertainty. Do not enable Pages until release and privacy review. | Repeatable experiment report with predeclared criteria, raw evidence, failures, calibration and data-retention decision; no prohibited identity/scoring use. |
| NAKEBUSEN — `.github/workflows/validate.yml`, `docs/QUALITY-AND-ASSURANCE-2026-12-03.md`, `docs/SERVICE-OPS.md`, `docs/payments-and-support.md`, `docs/PRIVACY.md` | CI validates service names/prices, transaction boundary, canonical payment destination and no payment identifier in service catalogue. Operating and privacy documents preserve enquiry/booking/payment distinctions. No `tests/` directory was found; workflow is string/document validation, not an operational or customer-data security test. | Direct source inspection; high confidence. | P1 operational evidence gap | Maintain private operator-approved SOP and evidence for hygiene, incidents, customer consent, records and payment reconciliation; do not put customer data in Git. | Approved operational checklist and private evidence that service, consent, payment verification and incident controls are followed; no unsupported legal-compliance claim. |
| Gallery — `ASSET-MANIFEST.md`, `ASSET-APPROVAL-WORKFLOW.md`, `docs/ASSET-STATE-MODEL.md`, `docs/CURATION-POLICY.md` | The complete 31-file tree contains no image/video asset binaries. Manifest itself states the rows are candidate intake only and that no candidate is approved or released. CI verifies governance vocabulary and required fields, not rights or consent. | Direct complete-tree and source inspection; high confidence. | P1 publication rights gate | Preserve the text-only website rule. Admit individual source files only after byte-level inspection, provenance, licence/permission, consent and named-channel human approval. | Each admitted asset has stable path/checksum, source, creator/rights basis, consent, purpose/channel, reviewer/date and derivative lineage; no candidate is marked approved by CI. |
| Profile — `.github/workflows/documentation-links.yml`, `SECURITY.md`, `docs/QUALITY-AND-ASSURANCE-2026-12-03.md` | Profile workflow validates documentation links; no `tests/` directory was found. Repository has no root licence file and no GitHub topics/homepage. | Direct metadata and tree inspection; high confidence. | P1 licensing decision / P2 discoverability | Decide and document whether profile README and supporting files are intended to be licensed; do not add GPL or another licence automatically. Add accurate description/topics only through an authorised metadata path. | Explicit owner licensing decision; root licence file or documented no-licence posture; reviewed metadata with verified destinations. |

## 3. Cross-portfolio findings

### 3.1 Repository metadata

Seven specialist/public repositories have no GitHub description; all eight have empty topics and homepage metadata. The profile repository has a description. This reduces searchability and makes the GitHub portfolio cards less informative.

**Action:** prepare repository-scoped descriptions, topic sets and homepage links for review. Do not apply speculative metadata or use a website link where a canonical specialist destination is more useful. The current GitHub connector exposes no repository metadata update operation in this workflow; metadata changes therefore remain a tracked follow-up, not a claimed edit.

### 3.2 Licensing

Seven repositories declare GPL-3.0 at the repository metadata/root licence level. The profile repository has no root licence. A missing licence means reuse permissions should not be inferred. The correct remedy is an explicit owner decision, not an automatic copy of GPL-3.0.

### 3.3 Test coverage

A missing `tests/` directory does not mean no validation exists. It means validation is predominantly workflow-level documentation, link or static-site checks. The next audit must decide whether a repository has executable behaviour that merits tests, rather than adding empty test scaffolds.

### 3.4 Maturity and boundaries

The inspected documents consistently distinguish research, proposal, prototype and validated implementation. Preserve those boundaries in README, website and metadata. Keep **ONLY NAKEBUSEN TRANSACTS** as the cross-portfolio commercial invariant. Gallery is supporting asset governance, not a public image CDN; IKAI is research, not a released product; GENJE is creative practice, not a WARENA checkout; WARENA claims require reproducible technical evidence.

## 4. Not yet verified

- Branch protection/rulesets and effective required-check settings.
- Dependency vulnerability alerts, secret scanning, push protection and private vulnerability reporting configuration.
- External URL reachability (the Corpus PR link check's external step is advisory and may be skipped).
- Full licence and attribution compliance for every third-party source, asset and dependency.
- Claim-level source traceability across all 650 documentation files.
- Real browser and screen-reader acceptance of the deployed website.
- WARENA clean-build and restore evidence; IKAI hardware measurements; GENJE work/rights records; NAKEBUSEN private operational controls.
- Gallery asset approval (the current repository tree contains no binary assets).

## 5. Next audit order

1. Verify GitHub rulesets/security settings with available read permissions; record inaccessible settings as UNKNOWN.
2. Review repository metadata and licensing decisions with explicit owner approval.
3. Inspect the highest-risk canonical documents and research source registers path-by-path.
4. Review workflow action pinning, dependency update configuration and permission minimisation.
5. Produce specialist acceptance matrices for WARENA, IKAI, GENJE, NAKEBUSEN and Gallery.
6. Complete Website #187 browser acceptance; do not close it based on Actions success alone.

**Status:** first tranche inspected and documented. This file does not claim full recursive audit completion, legal compliance, security assurance, research verification, product readiness or institutional ratification.


## 6. GitHub ruleset and protection read — 27 December 2026

The repository rulesets endpoint was readable for all eight repositories:

| Repository | Active repository rulesets | Directly observed rule content |
|---|---:|---|
| Website | 1 | `protect-main`, active on `refs/heads/main`; blocks branch deletion and non-fast-forward updates; repository-role bypass actor has `always` bypass mode. |
| FELOH Corpus | 1 | `protect-main`, active on `refs/heads/main`; blocks branch deletion and non-fast-forward updates; repository-role bypass actor has `always` bypass mode. |
| WARENA | 0 | No repository rulesets returned. |
| GENJE | 0 | No repository rulesets returned. |
| IKAI | 0 | No repository rulesets returned. |
| NAKEBUSEN | 0 | No repository rulesets returned. |
| Gallery | 0 | No repository rulesets returned. |
| Profile | 0 | No repository rulesets returned. |

The separate branch-protection endpoint returned HTTP 403 `Resource not accessible by integration`; therefore effective classic branch-protection settings, required status checks, review requirements and restrictions cannot be confirmed through this connection. Do not equate zero repository rulesets with proof that no organization-level or classic protection exists. Do not claim that the two active rulesets require pull requests or passing checks: their returned rule list contains only deletion and non-fast-forward restrictions. The `always` bypass entry is a material exception and should be reviewed by the repository owner.

**Recommended P1 action:** owner reviews and documents whether the intended protection baseline should require pull requests, approvals and successful CI checks; whether admin bypass is acceptable; and whether equivalent rules should apply to the six repositories with no repository-level ruleset. Any settings change must be made through an authorised GitHub administration route after explicit approval, not inferred or silently applied by this audit.


## 7. Post-merge account-wide checkpoint — 27 December 2026

A fresh read of all eight owned repositories' main branches and open pull-request collections was completed after PR #259 merged.

| Repository | Current main SHA | Open PRs returned | Main branch API protected | Embedded legacy protection / required checks |
|---|---|---:|---|---|
| Website | `4517ebf2ccc829afba31c749033f29886fe26af9` | 0 | true | enabled=false; required-check enforcement off; no contexts/checks returned |
| FELOH Corpus | `358e9c4e73f6ab0acc224adab78ca292d95b0106` | 0 | true | enabled=false; required-check enforcement off; no contexts/checks returned |
| NAKEBUSEN | `99695dc4746a35d575a212364ad69b77ae7ed56e` | 0 | false | enabled=false; required-check enforcement off; no contexts/checks returned |
| WARENA | `4582466945eaffd5edb9c3d28ba5d09c2968327b` | 0 | false | enabled=false; required-check enforcement off; no contexts/checks returned |
| IKAI | `7230f72036a20ef9a0431a85d6b452cb743929b3` | 0 | false | enabled=false; required-check enforcement off; no contexts/checks returned |
| GENJE | `6540e1a0f9d14d860f441fb706ee226cdf68647d` | 0 | false | enabled=false; required-check enforcement off; no contexts/checks returned |
| Gallery | `34dec4708950912b1c2f0ea8dbb713465684ea4b` | 0 | false | enabled=false; required-check enforcement off; no contexts/checks returned |
| Profile | `a7bb3ec2fb19e0163d67f231faba5dfde3680c8e` | 0 | false | enabled=false; required-check enforcement off; no contexts/checks returned |

**Interpretation limit:** the branch-list response's top-level protected boolean and its embedded legacy protection object are not consistent for Website and Corpus. Those two repositories also have active repository rulesets documented in section 6. The embedded enabled=false and empty required-check fields must not be presented as a complete effective-protection verdict; rulesets and any organization-level controls must be evaluated separately. For the six repositories with protected=false and no repository-level rulesets returned, the available reads still do not prove the absence of organization-level policy. Effective review/check enforcement remains **UNKNOWN** until an authorised administration view confirms it.

### Main-branch workflow snapshot

| Repository | Latest observed workflow(s) for current main | Result |
|---|---|---|
| Website | Site checks #617; Static site validation #1737; GitHub Pages #1434 | All completed successfully |
| FELOH Corpus | Knowledge base validation #1121; Ecosystem link integrity #641 | #1121 passed; #641 was still in progress at the final poll |
| NAKEBUSEN | Validate repository baseline #275 | Passed |
| WARENA | Validate repository baseline #472 | Passed |
| IKAI | Validate and build IKAI portal #270 | Passed |
| GENJE | Validate repository baseline #281 | Passed |
| Gallery | Validate Gallery governance baseline #126 | Passed |
| Profile | Documentation link validation #78 | Passed |

These are workflow results, not full application, security, legal, research or operational certification. The Website Pages success confirms the deployment workflow, not human browser acceptance. Corpus link-integrity run #641 must be polled before it can be marked passed.

### Current disposition

- Eight owned repositories remain the account-owned scope; the two Guile repositories remain external engineering references.
- Zero open pull requests were returned across the eight owned repositories at this checkpoint.
- The next work is not another blanket merge: it is claim-level research provenance, specialist technical/operational acceptance, effective protection/security configuration review, and actual browser/device QA.
