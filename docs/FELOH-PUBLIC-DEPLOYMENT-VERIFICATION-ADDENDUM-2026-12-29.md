# FELOH Public Deployment Verification Addendum — 29 December 2026

**Status:** DEPLOYED · PARTIALLY LIVE-VERIFIED · REMAINING PUBLIC ROUTE QA OPEN  
**Scope:** `donfelohke.github.io` deployment after About correction PR #386  
**Canonical site:** https://donfelohke.github.io/

## 1. Deployment recovery

The GitHub Pages workflow run `52428254773` for commit `f683002f9133dcdb63e7ccda6f672253f71fd827` initially failed in `actions/checkout`. The failed validation job was rerun as attempt 2.

Attempt 2 completed successfully:
- Validation: success (checkout, Python setup and static-site validation).
- Build: success (Pages configuration, approved-file staging and artifact upload).
- Deploy: success (GitHub Pages deployment).

Workflow: https://github.com/donfelohke/donfelohke.github.io/actions/runs/52428254773

## 2. Artifact inspection

The deployed Pages artifact is `github-pages`, artifact ID `18105224028`, created 29 December 2026. Its SHA-256 digest is `b34a3642f5e8623fecfcaa6a2d5301008c602fff6eb166714b7612ea690ef83f`.

The downloaded artifact was inspected. It contains:
- Seven HTML routes: `index.html`, `about.html`, `nakebusen.html`, `practices.html`, `work.html`, `research.html`, `visit.html`.
- Three CSS assets under `assets/css/`.
- `robots.txt` and `sitemap.xml`.

The sitemap lists all seven routes. The deployed `about.html` contains the corrected role line: **F3L0H · Founder · CTO · Loctician · Creative Technologist**.

## 3. Public verification

The homepage was retrieved publicly and its current NAKEBUSEN service journey, prices, Eldoret location, payment safeguards, WARENA/GENJE practice descriptions and sole-transaction boundary were visible.

The Research Atlas was independently returned by web search with its current research programmes, records, lifecycle and evidence discipline. These two routes are publicly verified.

Direct public retrieval of `about.html`, `nakebusen.html`, `practices.html`, `work.html` and `visit.html` was not supported by the current web verification client. Their presence in the successful deployment artifact and sitemap is confirmed; their individual public rendering is **not** marked live-verified. Browser/mobile/keyboard QA remains open.

## 4. Remaining gates

- Verify each of the five remaining routes through a normal browser and complete mobile, desktop, keyboard, focus, contrast and zoom checks.
- Full Swahili parity across all seven routes remains outstanding; the homepage currently exposes the SW control.
- The current cross-repository audit is run `52442299718` (head commit `992b745890fdf613ce2ce4328350397daaea2697`). Canonical README identity checks, the active front-door/workflow destination scan and local Markdown/HTML/Org link checks have passed. The external URL advisory scan remains in progress; rendered IKAI portal-route validation is pending.
- Repository descriptions and topics remain unapplied. The connected GitHub integration exposes repository reads and content writes, but not repository-settings administration writes. The approved settings specification remains the application source.
- `Black-Afrika` is the owner-approved canonical repository slug for the FELOH Corpus project. No rename or replacement repository is proposed. Historical proposals to rename it are withdrawn and retained only as provenance.

## 5. Acceptance rule

A successful deployment proves that GitHub Pages accepted and published the artifact. It does not by itself prove every public route is retrievable, accessible, bilingual or visually correct. Keep deployment, artifact inspection, public route verification and human QA as separate statuses.

## 6. Latest website regression and deployment · 29 December 2026

After the seven-route canonical-link and image-free regression checks were added, the website commit `583036ccb7a99b58e2a7a486226c4f994b8466f4` passed all three workflow groups in run `52441688090`: Static site validation, Site checks and GitHub Pages build/deploy. The Pages artifact is `github-pages`, ID `18111296718`, size 37,564 bytes. The source workflow stages all root HTML routes and approved local CSS assets.

The new regression test checks each of the seven routes for canonical repository destinations, absence of image/SVG/iframe elements and absence of remote-font, CDN and tracking dependencies. The test suite and Pages deployment passed on the same commit. The homepage and Research Atlas were publicly retrieved after deployment; the verification client could not independently fetch `about.html`, `nakebusen.html`, `practices.html`, `work.html` or `visit.html`. Those routes are present in the successful artifact and sitemap, but individual browser rendering remains to be checked.

**Current website status:** source regression passed; Pages deployment passed; homepage and Research Atlas publicly verified; five route-level public checks and human browser/accessibility review remain open. The six secondary pages are still English-only; complete EN/SW parity is not claimed.
### Latest deployment read-back

The subsequent public-platform commit `ad723a1b52a5a69b5da28180e1e337f6feb81d1b` also passed Static site validation, Site checks and GitHub Pages in run `52442148967`. Its Pages artifact is `github-pages`, ID `18112375181`, size 37,565 bytes. This later run contains documentation-only changes relative to the site regression/deployment commit above; it reconfirms that the current `main` branch still builds and deploys successfully.