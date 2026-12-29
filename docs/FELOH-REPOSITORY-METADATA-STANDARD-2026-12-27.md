# FELOH Repository Metadata Standard — 27 December 2026

> **SUPERSEDED 29 DECEMBER 2026:** This 27 December proposal is retained for decision history only. Its suggested rename of `Black-Afrika` to `FELOH-Corpus` is withdrawn. The canonical repository remains `Black-Afrika`; FELOH Corpus is the project identity. Use [the current 29 December metadata standard](FELOH-REPOSITORY-METADATA-STANDARD-2026-12-29.md) and [canonical identity policy](REPOSITORY-IDENTITY-AND-CANONICAL-REFERENCE-POLICY-2026-12-29.md) for all current names, links and metadata. Do not apply this superseded proposal.

**Status:** OWNER-APPROVED METADATA PROPOSALS · NOT YET APPLIED TO GITHUB SETTINGS  
**Scope:** Eight public repositories owned by `donfelohke`  
**Authority:** Repository-specific README and specialist records remain authoritative. This file is an application specification, not a replacement for them.

## Rules

- Descriptions state what each repository actually contains; they do not advertise unreleased services or imply completed work.
- Topics are lowercase GitHub topic slugs, limited to relevant, repository-specific concepts.
- Shared ecosystem terms may recur where they genuinely apply; specialist topics should remain differentiated.
- **ONLY NAKEBUSEN TRANSACTS** remains the commercial boundary.
- Maturity terms remain explicit: research is not a product; a proposal is not implementation; a commit is not deployment; a passing build is not runtime validation.
- The profile is the orientation layer. Do not create another identity-continuity document.
- These descriptions and topic sets are proposals for the repository settings fields. They do not change README authority or project maturity.

## Proposed descriptions and topics

### 1. `donfelohke/donfelohke` — Founder profile

**Description:** Founder profile and portfolio orientation for FELOH, connecting NAKEBUSEN, WARENA, IKAI and GENJE.

**Topics:** `github-profile`, `founder`, `portfolio`, `personal-portfolio`, `feloh`, `don-feloh`

### 2. `donfelohke/donfelohke.github.io` — Public platform

**Description:** Static, text-first public platform for FELOH, its practices, research and the NAKEBUSEN customer journey.

**Topics:** `github-pages`, `static-site`, `html`, `css`, `accessibility`, `portfolio`, `editorial-design`, `kenya`

### 3. `donfelohke/NAKEBUSEN-The-Black-Pearl` — GRACE / ROOT

**Description:** Loc care and dreadlock services in Eldoret, Kenya. GRACE / ROOT; the FELOH ecosystem's sole commercial transaction interface.

**Topics:** `loc-care`, `dreadlocks`, `sisterlocks`, `haircare`, `eldoret`, `kenya`, `beauty`, `small-business`

### 4. `donfelohke/WARENA-Digital` — GRIT / CAPABILITY

**Description:** Libre-first systems engineering and infrastructure research: GNU/Linux, Guix, reproducibility, local-first and sovereign computing.

**Topics:** `systems-engineering`, `gnu-linux`, `guix`, `free-software`, `reproducible-builds`, `local-first`, `offline-first`, `digital-sovereignty`, `infrastructure`

### 5. `donfelohke/IKAI-Reflective-Computing` — Reflective-computing research

**Description:** Reflective-computing research on human-centred, privacy-preserving interfaces integrating NAKEBUSEN practice and WARENA capability.

**Topics:** `reflective-computing`, `human-computer-interaction`, `privacy`, `local-first`, `optical-computing`, `research`, `human-centered-design`

### 6. `donfelohke/GENJE-Digital-Natives` — GLORY / EXPRESSION

**Description:** Genge-rooted creative practice across sound, livecoding, music, movement, choreography and embodied performance.

**Topics:** `genge`, `livecoding`, `algorave`, `creative-coding`, `music`, `movement`, `choreography`, `performance`, `creative-practice`

### 7. `donfelohke/Black-Afrika` — FELOH Corpus (repository name requires reconciliation)

**Description:** FELOH Corpus — shared identity, governance, research, terminology, evidence, provenance and cross-project navigation; specialist repositories retain authority.

**Identity note:** The README's primary identity is FELOH Corpus while the GitHub repository slug remains `Black-Afrika`. The recommended canonical repository name is `FELOH-Corpus` (subject to owner approval in GitHub repository settings and link/redirect verification). Until an actual rename is confirmed, use the existing `Black-Afrika` URL in links and state the mismatch openly.

**Topics:** `research-governance`, `african-research`, `evidence`, `provenance`, `documentation`, `knowledge-commons`, `governance`, `research-methodology`

### 8. `donfelohke/Gallery` — Asset governance

**Description:** Creative-asset governance for provenance, rights, consent, attribution, integrity and human-approved publication.

**Topics:** `digital-asset-management`, `asset-provenance`, `copyright`, `consent`, `licensing`, `creative-assets`, `governance`

## Application and verification

GitHub applies repository descriptions through the repository update endpoint and topics through the replace-all-topics endpoint. Both require repository **Administration: write** permission. The connected GitHub integration available for this execution exposes repository reads and content writes, but does not expose either repository-settings mutation. Therefore the metadata proposals are recorded here but have **not** been applied.

Before application, retrieve each repository's current topic set and merge deliberately rather than silently replacing useful existing topics. After application, re-read all eight repository objects and topic endpoints, then compare the saved values with this specification.

Official API documentation:
- https://docs.github.com/en/rest/repos/repos#update-a-repository
- https://docs.github.com/en/rest/repos/repos#replace-all-repository-topics

## Acceptance

- Eight repositories are covered exactly once.
- Each description is substantive and within GitHub's description limit.
- Topic sets are lowercase, relevant and differentiated.
- No README content, project status or specialist authority is changed by metadata application.
- Actual settings are marked applied only after GitHub confirms and a read-back verifies them.
