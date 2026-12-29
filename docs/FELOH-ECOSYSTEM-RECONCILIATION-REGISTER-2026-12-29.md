# FELOH Ecosystem Reconciliation Register — 29 December 2026

**Status:** ACTIVE RECONCILIATION REGISTER · NOT A DECLARATION OF COMPLETE AUDIT  
**Scope:** Eight public repositories and the public GitHub Pages experience  
**Authority:** FELOH Corpus shared standards; specialist repositories remain authoritative for their own work.  
**Review basis:** Default-branch repository metadata, root inventories, and current README opening sections inspected on 29 December 2026; website multi-page PR #385 and its Research Atlas inspected on the same date.

## 1. Executive disposition

The 29 December integration pass is merged across all eight repositories. The shared identity and practice boundaries are materially consistent in the current README openings. The ecosystem is **not yet fully reconciled**: GitHub repository descriptions/topics remain stale or absent; the multi-page website has been merged into `main`; the two stale FELOH Corpus URLs found in the Research Atlas were corrected before merge; and historical documentation and every individual About section have not yet received a complete line-by-line audit.

This register distinguishes verified work from remaining work. It must be updated as each follow-up is merged and independently checked.

## 2. Repository-by-repository review

| Repository | Current role and README assessment | Outstanding reconciliation |
|---|---|---|
| `donfelohke/donfelohke` | Founder profile. README identifies F3L0H, @donfelohke, #HisGenjeness, Grace · Grit · Glory, and routes to the public site and Research Atlas. | GitHub repository description/topics remain unapplied. Review older identity/portfolio documents for superseded wording and duplicate authority. |
| `donfelohke/donfelohke.github.io` | Public platform. README describes the customer-first NAKEBUSEN route and wider FELOH discovery experience. | PR #385 was merged as `7a24c76c53863e52a973c4cfcd64759def61bd09`. Verify the resulting Pages deployment and all seven public routes. |
| `donfelohke/NAKEBUSEN-The-Black-Pearl` | GRACE / ROOT. README states Eldoret as current operating base, Lodwar/Kanamkemer as provenance, published services and direct enquiry, and ONLY NAKEBUSEN TRANSACTS. | Repository description/topics remain stale. Reconcile all historical location, pricing, service and payment copy against the current business source before changing it. |
| `donfelohke/WARENA-Digital` | GRIT / CAPABILITY. README states WARENA's recursive acronym, engineering remit, executable demonstration boundary and NAKEBUSEN commercial boundary. | Repository description/topics remain stale. Review older service claims and engineering maturity records for deployment language that exceeds evidence. |
| `donfelohke/IKAI-Reflective-Computing` | Reflective-computing research. README explicitly states research/work-in-progress status, NAKEBUSEN + WARENA relationship, no independent business, and qualified Turkana naming context. | Repository description/topics remain stale. Review all older device, sensing, privacy and naming claims against current research status and evidence. |
| `donfelohke/GENJE-Digital-Natives` | GLORY / EXPRESSION. README describes Genge-rooted sound, livecoding, music, movement, choreography and embodied performance; distinguishes it from engineering and commerce. | Repository description/topics remain stale. Review older project names, creative claims, authorship and provenance. |
| `donfelohke/Black-Afrika` | README's primary identity is FELOH Corpus, the shared governance, evidence, terminology, provenance and navigation layer. | Repository slug remains `Black-Afrika`; do not silently rename. The proposed `FELOH-Corpus` rename requires a separate redirect/link impact check. Repository description/topics remain stale. |
| `donfelohke/Gallery` | Creative-asset governance. README correctly states that repository presence or merge does not grant publication approval. | Repository description/topics remain absent. Continue asset-manifest and approval-state review before any public media use. |

## 3. Verified cross-project rules

The current README openings support these shared boundaries:

- FELOH / F3L0H is the author and connecting identity, not a fourth practice.
- GRACE = NAKEBUSEN; GRIT = WARENA; GLORY = GENJE.
- IKAI is reflective-computing research integrating NAKEBUSEN human practice and WARENA capability; it is not a released product.
- **ONLY NAKEBUSEN TRANSACTS.** WARENA enables, IKAI researches, GENJE expresses.
- FELOH Corpus owns shared governance and cross-project standards; specialist repositories own specialist records.
- Gallery governs creative-asset rights, consent, attribution, provenance and publication approval.
- Proposed, researched, designed, prototyped, tested, deployed and established are distinct maturity states and must not be conflated.

## 4. Website and Research Atlas findings

The multi-page website proposal contains seven routes: Home, About, NAKEBUSEN, Practices, Work, Research and Visit. Its stated architecture preserves static HTML/CSS, no framework, no tracking, no remote font/CDN dependency, no decorative images, and NAKEBUSEN as the only transaction interface.

Review of `research.html` in PR #385 found two links using the obsolete repository URL `github.com/donfelohke/feloh-corpus`. Both were corrected to `github.com/donfelohke/Black-Afrika` before merge. The Research Atlas includes the three programmes, source-linked records, disciplines, repository authority, research lifecycle and evidence classes [S/P/C/U]. The merged follow-up adds explicit research-output types and contribution/review guidance, and regression assertions for those sections.

The About page's Open Graph title was inconsistent with its document title; the follow-up aligns it to “About FELOH · F3L0H”.

Merged PR: https://github.com/donfelohke/donfelohke.github.io/pull/385  
Merge commit: `7a24c76c53863e52a973c4cfcd64759def61bd09`

## 5. Repository metadata status

The existing metadata specification `docs/FELOH-REPOSITORY-METADATA-STANDARD-2026-12-27.md` contains eight proposed descriptions and topic sets. A live metadata read on 29 December confirmed:

- all eight repositories have empty topic lists;
- Gallery has no repository description;
- the public website repository has no repository description;
- the other six descriptions do not yet match the approved metadata proposals.

The connected GitHub integration used for this pass exposes repository reads and content writes but no repository-settings update or replace-topics action. Therefore descriptions and topics remain **proposed, not applied**. Do not mark this task complete until settings are applied through an authorised GitHub settings interface and re-read for verification.

## 6. Completion queue

| Priority | Work | Acceptance condition |
|---|---|---|
| P0 | Verify merged multi-page Pages deployment | All seven routes and local assets return successfully after the merge; deployment workflow and live content are confirmed. |
| P0 | Check obsolete Corpus URL across all public pages and repositories | Research Atlas links are corrected; broader link inventory must confirm no remaining stale `feloh-corpus` slug references. |
| P1 | Apply eight repository descriptions and differentiated topics | GitHub settings read-back exactly matches approved descriptions and topics. |
| P1 | Audit every About section and repository documentation index | Inventory records each occurrence, disposition and source of authority; obsolete claims corrected through focused PRs. |
| P1 | Reconcile historical and current material | No unresolved conflict in identity, service scope, location, commercial boundary, technical maturity, research status or provenance. |
| P1 | Complete public-page QA | Mobile/desktop, keyboard, focus, contrast, 200% zoom, reduced motion, canonical metadata, sitemap, internal links and published content checked. |
| P2 | Decide whether to rename `Black-Afrika` to `FELOH-Corpus` | Owner decision, link inventory, redirect behaviour and all references verified before any rename. |
| P2 | Publish final ecosystem state report | Every item marked merged, deployed, live-verified, pending, blocked or deliberately deferred with evidence. |

## 7. Audit limitations

This is a bounded reconciliation snapshot, not a claim that every file has been read. The inspection covered repository metadata, root inventories, README opening sections, the current metadata proposal, the website multi-page PR, the Research Atlas and relevant workflow state. It did not exhaustively read every historical document, every About heading, every issue, every workflow, every branch or every archived source. Such items remain open until individually inventoried and checked.

## 8. Completion rule

“Up to date” means more than a recent commit. A repository or public page is complete only when its canonical content, metadata, links, evidence, project maturity, publishing state and public presentation have been checked against the current FELOH standards. A passing CI run is necessary evidence, not a substitute for content review or live verification.
