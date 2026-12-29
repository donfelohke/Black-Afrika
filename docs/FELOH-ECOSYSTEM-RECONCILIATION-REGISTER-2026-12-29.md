# FELOH Ecosystem Reconciliation Register — 29 December 2026

**Status:** ACTIVE RECONCILIATION REGISTER · NOT A DECLARATION OF COMPLETE AUDIT  
**Scope:** Eight public repositories and the public GitHub Pages experience  
**Authority:** FELOH Corpus shared standards; specialist repositories remain authoritative for their own work.  
**Review basis:** Default-branch repository metadata, root inventories, and current README opening sections inspected on 29 December 2026; website multi-page PR #385 and its Research Atlas inspected on the same date.

## 1. Executive disposition

The 29 December integration pass is merged across all eight repositories. The shared identity and practice boundaries are materially consistent in the current README openings. The multi-page website has been merged into `main`, and its GitHub Pages build/deploy workflow completed successfully. However, a post-deployment fetch still returned the prior homepage snapshot, while the new routes were not accessible to the web verification client; CDN propagation or public-route availability therefore remains unverified. The Research Atlas now has expanded output and contribution sections, and its obsolete Corpus links were corrected. IKAI's canonical cross-repository links and naming-context corrections were merged. The ecosystem is **not yet fully reconciled**: GitHub repository descriptions/topics remain stale or absent, the profile documentation index has a pending link-correction PR, and historical documentation and every individual About section have not yet received a complete line-by-line audit.

This register distinguishes verified work from remaining work. It must be updated as each follow-up is merged and independently checked.

## 2. Repository-by-repository review

| Repository | Current role and README assessment | Outstanding reconciliation |
|---|---|---|
| `donfelohke/donfelohke` | Founder profile. README identifies F3L0H, @donfelohke, #HisGenjeness, Grace · Grit · Glory, and routes to the public site and Research Atlas. | PR #75 merged as `8c01d5520796af0ff76ed4a108ba0e72455d4dcc`, updating the documentation index's old repository links. GitHub repository description/topics remain unapplied. Review older identity/portfolio documents for superseded wording and duplicate authority. |
| `donfelohke/donfelohke.github.io` | Public platform. README describes the customer-first NAKEBUSEN route and wider FELOH discovery experience. | PR #385 merged as `7a24c76c53863e52a973c4cfcd64759def61bd09`; GitHub Pages build and deploy run `52426990082` succeeded. Public verification client still returns the previous homepage and cannot access the six additional route URLs; confirm propagation and all seven routes independently. |
| `donfelohke/NAKEBUSEN-The-Black-Pearl` | GRACE / ROOT. README states Eldoret as current operating base, Lodwar/Kanamkemer as provenance, published services and direct enquiry, and ONLY NAKEBUSEN TRANSACTS. | Repository description/topics remain stale. Reconcile all historical location, pricing, service and payment copy against the current business source before changing it. |
| `donfelohke/WARENA-Digital` | GRIT / CAPABILITY. README states WARENA's recursive acronym, engineering remit, executable demonstration boundary and NAKEBUSEN commercial boundary. | Repository description/topics remain stale. Review older service claims and engineering maturity records for deployment language that exceeds evidence. |
| `donfelohke/IKAI-Reflective-Computing` | Reflective-computing research. README explicitly states research/work-in-progress status, NAKEBUSEN + WARENA relationship, no independent business, and qualified Turkana naming context. | PR #96 merged as `c6f1878344624357655cd4bd09c44fc35222d235`: active docs, knowledge-base index and wiki references now use current repository slugs; founder-provided naming context is qualified. Further historical source and evidence audit remains open. Repository description/topics remain stale. |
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

The About page's Open Graph title was inconsistent with its document title; the merged follow-up aligns it to “About FELOH · F3L0H”. The Research Atlas now has explicit research-output types and contribution/review guidance. The website Pages workflow run `52426990082` completed with successful validation, build, artifact upload and deploy steps; however, public retrieval of the new routes is still inconclusive and is not marked live-verified.

Merged PR: https://github.com/donfelohke/donfelohke.github.io/pull/385  
Merge commit: `7a24c76c53863e52a973c4cfcd64759def61bd09`  
IKAI link reconciliation: https://github.com/donfelohke/IKAI-Reflective-Computing/pull/96 (merged)  
Profile documentation link reconciliation: https://github.com/donfelohke/donfelohke/pull/75 (merged; `8c01d5520796af0ff76ed4a108ba0e72455d4dcc`)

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
| P0 | Verify merged multi-page Pages deployment | GitHub Pages build/deploy succeeded; confirm CDN propagation and that all seven public routes and local assets return the new content. |
| P0 | Check obsolete Corpus URL across all public pages and repositories | Research Atlas links are corrected; broader link inventory must confirm no remaining stale `feloh-corpus` slug references. |
| P1 | Apply eight repository descriptions and differentiated topics | GitHub settings read-back exactly matches approved descriptions and topics. |
| P1 | Audit every About section and repository documentation index | Inventory records each occurrence, disposition and source of authority; profile index PR #75 is checked/merged; all remaining obsolete claims corrected through focused PRs. |
| P1 | Reconcile historical and current material | No unresolved conflict in identity, service scope, location, commercial boundary, technical maturity, research status or provenance. |
| P1 | Complete public-page QA | Mobile/desktop, keyboard, focus, contrast, 200% zoom, reduced motion, canonical metadata, sitemap, internal links and published content checked. |
| P2 | Decide whether to rename `Black-Afrika` to `FELOH-Corpus` | Owner decision, link inventory, redirect behaviour and all references verified before any rename. |
| P2 | Publish final ecosystem state report | Every item marked merged, deployed, live-verified, pending, blocked or deliberately deferred with evidence. |

## 7. Audit limitations

This is a bounded reconciliation snapshot, not a claim that every file has been read. The inspection covered repository metadata, root inventories, README opening sections, all eight portfolio operating guides, all eight documentation indexes, the current metadata proposal, the website multi-page PR, the Research Atlas, IKAI's active knowledge-base/governance links and relevant workflow state. It did not exhaustively read every historical document, every About heading, every issue, every workflow, every branch or every archived source. GitHub code search results were not complete across all eight repositories. Such items remain open until individually inventoried and checked.

## 8. Current pull-request state

A live open-PR search across the eight repositories returned **zero open pull requests** after merges of website PR #385, Corpus PR #268, IKAI PR #96 and profile PR #75. This is a point-in-time status, not a guarantee that new PRs will not appear.

## 9. Completion rule

“Up to date” means more than a recent commit. A repository or public page is complete only when its canonical content, metadata, links, evidence, project maturity, publishing state and public presentation have been checked against the current FELOH standards. A passing CI run is necessary evidence, not a substitute for content review or live verification.
