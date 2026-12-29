# FELOH Ecosystem Reconciliation Audit — 29 December 2026

**Status:** Active reconciliation checkpoint; not an exhaustive certification.  
**Scope:** Eight canonical repositories, README identity boundaries, seven website route sources, current public homepage and research page, metadata authority, and cross-practice transaction boundaries.  
**Audit principle:** Report only what was inspected. A successful source read is not proof of deployment, browser behaviour, accessibility conformance or every linked destination.

## Executive result

The eight canonical repositories were retrieved from the connected GitHub account. All eight are public, unarchived and use `main` as their default branch. All eight README files were fetched and inspected for their canonical identity block, role and ecosystem relationships.

The website's seven route source files were fetched from `main`: `index.html`, `about.html`, `nakebusen.html`, `practices.html`, `work.html`, `research.html` and `visit.html`. The live homepage and live research page were also fetched successfully during this audit.

**Result:** The architecture and repository identity model are materially aligned. The work is not fully reconciled. The largest known public-release gap is full-site English/Kiswahili parity. Repository-level About/topic/homepage/profile settings and complete rendered-browser acceptance also remain outstanding.

## Canonical repository inventory

| Repository | Canonical identity | Function |
|---|---|---|
| `donfelohke/donfelohke` | F3L0H | Founder identity, authorship and portfolio orientation |
| `donfelohke/donfelohke.github.io` | FELOH Public Platform | Seven-route public website |
| `donfelohke/NAKEBUSEN-The-Black-Pearl` | NAKEBUSEN — The Black Pearl | GRACE; loc-care enterprise and sole commercial transaction interface |
| `donfelohke/WARENA-Digital` | WARENA | GRIT; systems engineering and infrastructure |
| `donfelohke/GENJE-Digital-Natives` | GENJE Digital Natives | GLORY; Genge-rooted creative expression |
| `donfelohke/IKAI-Reflective-Computing` | IKAI | Reflective-computing research and integration studies |
| `donfelohke/Black-Afrika` | FELOH Corpus / Black-Afrika | Shared identity, governance, research methods, terminology, evidence and provenance |
| `donfelohke/Gallery` | Gallery | Asset rights, consent, attribution, provenance and publication governance |

All eight were observed as public, unarchived repositories on `main`. The connector confirmed administrative access. No repository rename was made or recommended.

## Canonical relationship and authority

- **GRACE = NAKEBUSEN.** NAKEBUSEN is the current commercial enterprise and sole transaction interface.
- **GRIT = WARENA.** WARENA is systems capability and engineering practice; it does not create a second checkout.
- **GLORY = GENJE / GENJENESS.** GENJE is creative expression, not a separate commercial transaction surface.
- **IKAI** investigates reflective-computing and integration questions; it remains research / work in progress unless a specific record proves otherwise.
- **FELOH Corpus**, housed in `Black-Afrika`, governs shared terminology, evidence, research methods, cross-project navigation and portfolio-level provenance. Specialist repositories remain authoritative for their own domain facts.
- **Gallery** governs asset rights, consent, provenance and channel-specific publication approval. It is not a public asset CDN.
- **FELOH / F3L0H** is the human founder and author connecting the practices, not a fourth practice.

The inspected README identity blocks consistently distinguish repository slugs from project identities. In particular, `Black-Afrika` is the repository slug and FELOH Corpus is its project identity; do not create or link to a fictitious `feloh-corpus` repository.

## Repository README inspection

All eight README files were fetched from their default branches. The canonical identity blocks, specialist role boundaries and links to the cross-repository identity policy were present. Specialist READMEs also state their local authority and the commercial boundary.

The five specialist/Corpus About baselines (NAKEBUSEN, WARENA, GENJE, IKAI and Black-Afrika) are recorded in their README files as canonical GitHub About descriptions. This inspection confirms the README baselines, not a fresh independent read-back of each GitHub repository Description field.

## Website source audit

### Routes fetched

| Route | Source read | EN/SW toggle and translated strings | Image/SVG elements |
|---|---:|---:|---:|
| `index.html` | Yes | Yes | 0 |
| `about.html` | Yes | No | 0 |
| `nakebusen.html` | Yes | No | 0 |
| `practices.html` | Yes | No | 0 |
| `work.html` | Yes | No | 0 |
| `research.html` | Yes | No | 0 |
| `visit.html` | Yes | No | 0 |

All seven source files use `lang="en-KE"`. The homepage contains the language control and reviewed Kiswahili strings. The six subpages remain English-only. Do not describe the complete site as bilingual until those six routes have been translated and reviewed by a competent Kiswahili editor.

The source scan found no `img` or `svg` elements and no external font/CDN references in these seven route files. The homepage contains two script elements; the six subpages contain none. This is a source-level check, not a runtime, privacy or security certification.

The inspected routes share the site identity and navigation structure and include the five-action dock. The public homepage and Research Atlas were fetched from the live public URL during this audit. This confirms those two public routes were reachable and returned content at audit time; it does not certify every route, viewport, browser, or the latest commit's deployment.

### Customer and commercial integrity

The live homepage displays the three approved NAKEBUSEN service prices:
- Retouch & Styling — KES 700
- Sisterlocs Retie — KES 1,500
- Artificial Locs Installation — KES 3,500

It states that enquiries are not bookings, scope and total must be agreed, additional work needs approval, and NAKEBUSEN confirms appointments directly. The current public homepage also displays the owner-approved M-PESA merchant and Till details and instructs customers to verify the recipient and amount before authorising payment. Those details must remain NAKEBUSEN-only and must not be copied into WARENA, GENJE, research or general support flows.

The current live homepage distinguishes the Eldoret operating location from the Kanamkemer/Lodwar provenance and explicitly says the exact entrance is not independently verified. Preserve this distinction.

### Copy correction committed

A source-level ambiguity was found in the homepage's WARENA and GENJE contact calls to action. They could be read as invitations to procure separate commercial services, despite the wider rule that only NAKEBUSEN transacts.

The homepage copy has now been tightened:
- WARENA CTA: **Discuss a WARENA technical collaboration**
- GENJE CTA: **Discuss a GENJE creative collaboration**
- Supporting note: the contact routes are for non-financial collaboration only; neither practice offers a separate commercial service, rate card, availability promise or payment route.

Commit: `50c4622130b5ac55768a5e14f4c2b4ce51835377`  
File: [`index.html`](https://github.com/donfelohke/donfelohke.github.io/blob/50c4622130b5ac55768a5e14f4c2b4ce51835377/index.html)

No workflow run was returned for this exact commit at audit time. Do not infer Pages deployment success from the source commit.

## GitHub repository metadata

The metadata standard remains the authority for proposed repository About text, homepage URLs and topic sets. This audit did not independently re-read every GitHub Description, homepage URL, topic set, profile biography or pinned repository setting.

The connected GitHub toolset available in this workflow exposes repository reads and file writes, but no repository-administration write operation for Description, homepage URL or topics, and no profile/pinned-repository mutation. Those settings must not be reported as changed. The owner can apply them in GitHub repository/profile settings, or a future authorised integration can do so.

## Open release gates

1. **Complete EN/SW parity:** translate and review About, NAKEBUSEN, Practices, Work, Research and Visit; keep brand names and technical terms stable where translation would reduce precision.
2. **Rendered-browser acceptance:** test all seven routes on mobile and desktop, keyboard navigation, focus visibility, text scaling, contrast, reduced motion/transparency, sticky/floating navigation and actual call/WhatsApp/mail/map links.
3. **Deployment verification:** confirm a successful Pages workflow for the post-audit source commit and fetch all seven live URLs after deployment.
4. **Metadata application/read-back:** apply and verify repository Description, homepage URL and topics for all eight repositories; separately review profile biography, website field and pinned repositories.
5. **Link integrity:** run an exhaustive link-target check across all eight repositories, including relative links, GitHub file paths, issue references and external destinations. The present audit checked route source structure and selected live destinations, not every link.
6. **Historical-document disposition:** continue classifying older plans and conflicting copy as current, superseded, historical or rejected. Preserve dated records for provenance; do not let an archive silently become active guidance.
7. **Evidence and maturity review:** verify every public implementation, research, proposal and capability statement against its specialist source. Do not promote research plans into shipped products or capability lists into availability promises.
8. **Issue and branch governance:** refresh open issue/PR state and branch protection for all eight repositories. This audit did not certify current issue closure or branch-protection status.

## Acceptance rule

The ecosystem is ready to be called fully reconciled only when repository identities and settings are verified, all active copy agrees with specialist authority, all seven routes pass bilingual and browser acceptance, all links resolve, the latest deployment is verified, and historical conflicts have explicit dispositions.

**Current assessment:** architecture and core copy materially aligned; homepage collaboration language corrected; full-site bilingual parity, repository metadata read-back/application, exhaustive link review, rendered-browser acceptance and latest deployment verification remain open.

## Canonical dictionary established

The [FELOH Canonical Dictionary & Metadata Vocabulary](FELOH-CANONICAL-DICTIONARY-AND-METADATA-VOCABULARY-2026-12-29.md) is now the shared lexical and metadata contract. It defines:

- Exact repository slugs, project identities, ownership and authority boundaries.
- Eight canonical GitHub About descriptions and proposed repository topic vocabulary.
- FELOH / F3L0H, GRACE / NAKEBUSEN, GRIT / WARENA, GLORY / GENJE, IKAI, FELOH Corpus and Gallery.
- WARENA acronym and casing; GENJE preferred expression; heritage/linguistic uncertainty notes.
- Six copy-production disciplines and the cross-cutting Copy Research / Researchcopy role.
- Evidence classes, maturity labels, decision states, NAKEBUSEN commercial vocabulary and Gallery asset states.
- Source-of-truth precedence and a change-control protocol for future updates.

All eight repository READMEs now link to the same canonical dictionary. The repository metadata standard, ecosystem copy/design/technical alignment document, website proposal and both principal documentation indexes also point to it. The dictionary is centralized rather than copied in full into every repository; this avoids creating eight divergent glossaries. Specialist READMEs retain local facts and point to the central vocabulary.

A code search also surfaced dated historical website records containing older names, positioning or superseded route language. Those matches must be treated according to each document's explicit historical/superseded status, not silently treated as current identity. A complete historical-file disposition is still a separate release gate.


## Canonical dictionary replication — 29 December 2026

The complete canonical dictionary was replicated to the same path in all eight canonical repositories:

`docs/FELOH-CANONICAL-DICTIONARY-AND-METADATA-VOCABULARY-2026-12-29.md`

- `donfelohke` — `eeca95297044bc7a641c14d650f9c017de3999bc`
- `donfelohke.github.io` — `c166e819eb62b5c8255d71b891aa693ae8b53d9c`
- `NAKEBUSEN-The-Black-Pearl` — `6644292c6905fd78be64bcf3b8c05a22990d789f`
- `WARENA-Digital` — `ce5fe0438379a61f2a8b3a9e297fab0ec7335dd9`
- `GENJE-Digital-Natives` — `0e11ee5cd6da41d1fe77828b22f73cbbeeb2bd60`
- `IKAI-Reflective-Computing` — `ad3faf21b69ccabee50151289e36a028fa029f8e`
- `Black-Afrika` — canonical master, already present
- `Gallery` — `49ea330585a3c459944714ca01c40cd1f648f9d0`

The seven non-master README files now link to their local dictionary copy and to the Black-Afrika master. The Black-Afrika README continues to link to the canonical master. Read-back verification confirmed the dictionary file exists in all eight repositories and that all eight README files contain the local path and master reference.

The local copies are controlled mirrors, not independent authorities. Future dictionary changes must be made in Black-Afrika first, then propagated to all seven mirrors, with README/index links and hashes checked. A successful file read-back verifies presence and linkage; it does not by itself certify all other repository metadata settings or release gates.


## Owner-approved About copy and dictionary synchronisation · 29 December 2026

The owner reconfirmed the exact About description strings for Black-Afrika, WARENA-Digital, GENJE-Digital-Natives, IKAI-Reflective-Computing and NAKEBUSEN-The-Black-Pearl, explicitly requesting verbatim use. A content read-back confirmed each exact string appears in its repository README identity block and in the canonical dictionary. No copy edits were needed.

The seven local dictionary mirrors were then refreshed from the current Black-Afrika master. Each mirror contains the same substantive content as the master, with one local-copy authority line identifying it as a controlled mirror. The eight README files continue to link to their local dictionary path and the Black-Afrika master.

This is a repository-content reconciliation. GitHub repository About, homepage and Topics are separate settings and are not changed by README or dictionary commits. The connected GitHub toolset exposes no repository-settings mutation; do not report these settings as newly applied.

## Canonical identity documentation pass · 29 December 2026

The current canonical repository identity and public description have been propagated into the primary orientation documents of all eight repositories: each repository's `README.md`, `docs/README.md` and `docs/PROJECT-OVERVIEW-2026-12-29.md`. This is a 24-file documentation pass. Each repository block names its exact canonical slug, states its public identity, points to the FELOH public platform and links to this Corpus-maintained canonical dictionary.

The five owner-approved GitHub About descriptions for Black-Afrika, WARENA-Digital, GENJE-Digital-Natives, IKAI-Reflective-Computing and NAKEBUSEN-The-Black-Pearl are preserved verbatim. F3L0H, the FELOH Public Platform and Gallery are described by their distinct ecosystem functions; they are not forced into the five practice descriptions.

Historical research dossiers and dated audit records remain historical evidence. They are not silently rewritten or treated as current identity authority. The canonical identity blocks in the primary orientation documents supersede any conflicting legacy summary wording. This pass does not itself change GitHub repository Settings fields.
