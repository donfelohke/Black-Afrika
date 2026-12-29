# FELOH Ecosystem Identity & Documentation Reconciliation

**Date:** 29 December 2026  
**Status:** Proposed reconciliation register; seven documentation PRs are open and ready for review; the public website PR remains draft. None is merged.  
**Authority:** FELOH Corpus, repository `donfelohke/Black-Afrika`.  
**Scope:** Canonical identity surfaces, repository READMEs, documentation indexes, controlled dictionary mirrors and active public-website architecture records.

## 1. Canonical identity baseline

The five specialist repository identities are:

| Exact repository | Project identity | Canonical domain |
|---|---|---|
| `Black-Afrika` | Black-Afrika | Research & Knowledge Preservation |
| `WARENA-Digital` | WARENA | Engineering & Technology |
| `GENJE-Digital-Natives` | GENJE | Creative Expression |
| `IKAI-Reflective-Computing` | IKAI | Research & Experimentation |
| `NAKEBUSEN-The-Black-Pearl` | NAKEBUSEN — The Black Pearl | Commercial & Cultural Expression |

The wider architecture also includes supporting identities and functions:

- **FELOH / F3L0H:** overarching authorship and connecting identity.
- **FELOH Corpus:** shared cross-ecosystem governance and knowledge-coordination framework for identity, terminology, research methods, evidence, provenance and project navigation. Its canonical documentation is housed in Black-Afrika. It is not a separate repository or specialist practice.
- **Gallery:** asset provenance, rights, consent, attribution, integrity and publication governance.
- **donfelohke:** founder profile and portfolio orientation.
- **donfelohke.github.io:** public presentation and audience routing.

**GRACE = NAKEBUSEN · GRIT = WARENA · GLORY = GENJE.** This is the triadic expression of three practices, not the complete repository inventory.

**ONLY NAKEBUSEN TRANSACTS commercially.** Specialist repositories remain authoritative for their own facts, evidence and release status.

## 2. Reconciliation principles

1. Exact GitHub repository slugs remain unchanged and are the only canonical repository destinations.
2. Black-Afrika and FELOH Corpus are related but distinct: one is the research practice; the other is the shared governance framework housed there.
3. Repository identity blocks and current documentation indexes must reflect the five specialist repositories and the separate supporting functions.
4. Dated research, decision records and historical plans are not silently rewritten. Preserve their original context; add explicit supersession notes when an old statement could be mistaken for current policy.
5. GitHub About descriptions, topics and homepage fields are separate repository settings. A README edit does not mutate them.

## 3. Proposed changes by repository

All links below are open pull requests. The seven documentation PRs are ready for review; the website PR remains draft pending physical-device accessibility checks. None has been merged.

| Repository | Draft PR | Scope |
|---|---|---|
| Black-Afrika | [#281](https://github.com/donfelohke/Black-Afrika/pull/281) | README, canonical dictionary, metadata standard, identity/reference policy and documentation index |
| F3L0H profile (`donfelohke`) | [#83](https://github.com/donfelohke/donfelohke/pull/83) | README and documentation index |
| NAKEBUSEN | [#99](https://github.com/donfelohke/NAKEBUSEN-The-Black-Pearl/pull/99) | README and documentation index |
| WARENA-Digital | [#138](https://github.com/donfelohke/WARENA-Digital/pull/138) | README and documentation index |
| GENJE-Digital-Natives | [#99](https://github.com/donfelohke/GENJE-Digital-Natives/pull/99) | README and documentation index |
| IKAI-Reflective-Computing | [#103](https://github.com/donfelohke/IKAI-Reflective-Computing/pull/103) | README, documentation index and controlled canonical-dictionary mirror |
| Gallery | [#68](https://github.com/donfelohke/Gallery/pull/68) | README and documentation index |
| FELOH public website | [#399](https://github.com/donfelohke/donfelohke.github.io/pull/399) | Website refinement, controlled dictionary mirror, ecosystem map, repository plan, final website proposal and page-by-page editorial blueprint |

## 4. Validation

At the latest checked commits:

- Black-Afrika documentation validation and ecosystem-link integrity: **passed**.
- F3L0H profile documentation-link validation: **passed**.
- NAKEBUSEN repository baseline validation: **passed**.
- WARENA repository baseline validation: **passed**.
- GENJE repository baseline validation: **passed**.
- IKAI validation and portal build: **passed**.
- Gallery governance baseline validation: **passed**.
- Website static-site validation, site checks and the GitHub Pages PR workflow: **passed** on the latest recorded website head. The PR workflow builds a review artifact; it does not deploy the production site.
- The latest Black-Afrika audit-report/index commit completed both documentation-validation and ecosystem-link-integrity workflows successfully. Recheck this latest report-only commit before merge.

These workflow results validate the repository-specific automated checks. They do not constitute a human editorial approval, full documentation proofread, real-device accessibility sign-off or production deployment.

## 5. Historical material and remaining audit boundaries

Older dated records may still contain combined labels such as “Black-Afrika / FELOH Corpus”, or earlier functional mappings. Retain such wording only where it accurately describes a historical snapshot. It must not be copied into current identity blocks, metadata, navigation, operating instructions or new documentation.

The work above reconciles the current READMEs, documentation indexes, canonical dictionary copies and the active website architecture records identified in this audit. It is a targeted cross-repository reconciliation, not a claim that every historical Markdown file has been line-by-line rewritten or that every external link in every repository has been manually opened.

## 6. GitHub settings still requiring owner-side action

The last verified repository metadata read-back recorded:

- Five specialist repository About descriptions already match their approved values.
- The profile description differs from its proposal.
- The public website and Gallery About descriptions are absent.
- All eight topic sets and homepage fields were empty.
- The connected GitHub integration did not expose repository Administration settings writes.

No GitHub settings mutation is claimed here. Apply any approved description, topics or homepage values through an authorized GitHub settings interface, then read them back.

## 7. Release discipline

Keep all draft PRs open for review. Do not merge them as a batch without checking each repository's current head, checks, diff and local consequences. The public website remains unchanged until its PR is merged and a successful deployment is verified independently.


## 6. Correction pass · 29 December 2026

A deeper review of the proposed reconciliation PRs identified and corrected several inconsistencies before merge:

- The canonical domain-statement inventory is **five**, not four. Black-Afrika is now explicitly statement 01, followed by WARENA, GENJE, IKAI and NAKEBUSEN.
- **GENJE ZA WARENA** is the preferred expression; **GENJE WORKS** is retired and must not be described as preferred.
- WARENA spelling guidance now explicitly identifies **Warna** as a misspelling.
- The metadata standard now lists five domain statements.
- The audit found two existing local dictionary copies at the same path (IKAI and the public website), not seven. Both were replaced from the corrected Black-Afrika master and checked for substantive equality. The other five repositories do not contain that dictionary at the same path.
- The homepage repository directory now has Kiswahili translations for all nine entries. Regression tests cover those translations and the custom 404 page.
- The architecture documentation now accurately records browser-local `localStorage` language preference persistence.
- The independent-work support panel now distinguishes voluntary support from NAKEBUSEN service transactions. It explicitly warns against using NAKEBUSEN Till 3511456 for independent-work contributions. A separate recipient and payment destination remain unverified and must be confirmed before a payment CTA or instructions can be published.

The Black-Afrika and IKAI correction commits passed their repository workflows. The website's latest recorded Site checks, Static site validation and GitHub Pages PR build all passed on head `14c2a29f6c64db5dc53ea85cbc91366adf2fcf08`; the PR build produced a review artifact and did not deploy. Physical-device and assistive-technology acceptance remains outstanding. The latest Black-Afrika report update still requires its own workflow read-back. No PR was merged, and no production deployment was performed.
