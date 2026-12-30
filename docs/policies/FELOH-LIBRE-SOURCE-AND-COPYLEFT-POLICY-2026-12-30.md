# FELOH Libre-Source and Copyleft Policy

**Date:** 2026-12-30  
**Scope:** FELOH's five canonical repositories  
**Status:** Owner-directed policy baseline for repository review; does not amend the FELOH Charter or transfer copyright. The existing adopted Software Freedom and GPL Governance Decision remains authoritative for software.  
**Canonical repositories:** Black-Afrika; WARENA-Digital; GENJE-Digital-Natives; IKAI-Reflective-Computing; NAKEBUSEN-The-Black-Pearl.

## 1. Policy objective

Grant the public meaningful freedoms to use, study, modify and share the original works FELOH contributors are authorised to license. Preserve the rights already granted by upstream authors and contributors. Do not treat a repository-level licence file as proof that every file, asset, dataset, recording, brand element or contribution has the same licence.

This policy separates software copyleft from documentation copyleft and from rights that cannot be granted by the repository owner alone.

## 2. Default licence matrix

| Work class | Default for new first-party work | Application rule |
|---|---|---|
| Software source, scripts, build tooling and software modifications controlled by the licensor | GNU GPL-3.0-only | Retain the existing adopted GPL governance decision. Use only where the licensor has authority. |
| Long-form manuals, tutorials, reference manuals, technical guides and substantial instructional documentation | GNU FDL-1.3-or-later | Apply an explicit notice to each document or clearly defined documentation collection, after confirming all relevant rights. |
| Short notices, small reference cards, metadata and brief factual descriptions | No automatic GFDL requirement | Use a proportionate rights notice or leave the rights status explicit; do not impose a large-document licence mechanically. |
| Code examples embedded in documentation | GNU GPL-3.0-only for the code, where controlled | State the software licence separately; documentation licence does not replace the code licence. |
| Third-party code, documentation, data and media | Original upstream licence | Preserve upstream notices and provenance; do not relicense. |
| Music, samples, performances, photographs, video, illustrations and other creative assets | Asset-specific grant | Record authorship, consent, source, permitted uses and distribution terms separately. |
| Research datasets, oral histories, cultural knowledge and participant contributions | Case-specific rights and consent | Do not assume copyright ownership, public-domain status, community authority or permission to redistribute. |
| Trademarks, names, logos, trade dress and brand assets | Not granted by GPL or GFDL | Preserve separate trademark and brand permissions. |
| Customer information, private communications and confidential material | Not licensed for public reuse | Exclude from public repositories unless specifically authorised and lawfully minimised. |

## 3. Software: GPL-3.0-only

The adopted FELOH software governance decision (2026-11-29) sets GPL-3.0-only as the default for newly authored software where the copyright holder has authority to choose. This policy does not change that decision to GPL-3.0-or-later.

The identical root `LICENSE` text currently present in the five repositories is the GNU GPL version 3 text. Its presence alone does not establish that every repository file is covered by GPL. The exact grant must be established through the applicable copyright-holder notice, file/component scope, repository policy and provenance.

Required practice:
- Preserve the full GPLv3 text and upstream notices.
- Use SPDX identifier `GPL-3.0-only` only where the work is actually offered under that exact grant.
- Do not infer an “or later” option from the generic GPL text or from the presence of the licence file.
- Record copyright holders and contributor authority; do not assume repository control equals copyright ownership.
- Preserve third-party component licences and assess compatibility before combining or distributing works.
- Provide Corresponding Source and required installation/build information where GPLv3 requires it.
- Do not imply that private use, network operation alone, or an unrelated programme's communication automatically triggers GPL distribution obligations.

## 4. Documentation: GNU FDL-1.3-or-later

For new substantial first-party instructional and reference documentation, the preferred documentation copyleft is GNU Free Documentation License version 1.3 or (at the licensee's option) any later version published by the Free Software Foundation.

Use SPDX identifier `GFDL-1.3-or-later` only when the copyright holder has expressly granted that option. Place a clear notice in the document, naming the copyright holder and identifying the licence version. Include or link to the complete unmodified licence text in a durable, accessible location.

FELOH's default document configuration:
- No Invariant Sections.
- No Front-Cover Texts.
- No Back-Cover Texts.
- Preserve authorship, attribution and modification history.
- Identify the document's preferred source form where useful for modification and maintenance.
- Do not apply GFDL to third-party text, quoted material, datasets, images or contributions without the necessary rights.
- Do not assume that merging a document into a repository grants the repository owner authority to relicense it.

GFDL is a strong copyleft licence for manuals and other useful instructional/reference works. It permits commercial and non-commercial redistribution subject to its conditions. It is not a software licence and does not replace GPL for code.

## 5. Existing documents and migration

This policy is not a blanket retroactive relicensing notice.

Existing documents remain under their existing express licence, the rights granted by their authors, or an accurately recorded UNKNOWN status until authority and provenance are verified. A repository owner must not relicense contributor-authored or third-party work without permission or another valid legal basis.

Migration procedure:
1. Inventory documents and identify authors, contributors, source material and existing notices.
2. Separate first-party controlled material from third-party, quoted, participant and community-sourced material.
3. Confirm the licensor has authority to grant GFDL-1.3-or-later.
4. Apply the document notice only after that check.
5. Record the change in a dated migration register; do not rewrite historical provenance.
6. Where authority is uncertain, retain the existing status and mark it UNKNOWN / REVIEW REQUIRED.

## 6. Copyleft does not mean one licence for everything

GPL and GFDL serve different work classes. Neither automatically licenses every model weight, training dataset, AI output, hardware design, firmware component, database, recording, photograph, font, API, service or trademark in a project.

Assess these separately:
- Software and source code.
- Model architecture, inference/training code, weights and parameters.
- Training, evaluation and fine-tuning datasets.
- Documentation and research publications.
- Database structure and database contents.
- Hardware design files and physical products.
- Audio, video, visual art, performances and samples.
- User submissions, personal data, oral histories and culturally governed knowledge.
- Service terms, hosted access and external APIs.

Record provenance, permission, licence, consent, restrictions and preferred modification form for each relevant artefact. A GPL wrapper does not automatically relicense a model or service it calls. A GFDL manual does not automatically relicense embedded code or third-party illustrations.

## 7. Specialist repository boundaries

- **Black-Afrika:** shared FELOH identity, research methods, knowledge preservation, evidence, provenance and governance. Documentation licensing must respect source communities, oral-history consent, translation and culturally governed knowledge.
- **WARENA-Digital:** engineering, software, infrastructure, systems documentation and technical research. GPL-3.0-only is the software default; GFDL-1.3-or-later is the substantial documentation default where rights are controlled.
- **GENJE-Digital-Natives:** creative expression, computational art, sound, movement and performance. GPL applies to controlled software; GFDL may apply to substantial instructional/reference texts. Music, samples, performances and audiovisual works require asset-specific rights and consent.
- **IKAI-Reflective-Computing:** research and experimentation. Separate software, research text, participant contributions, sensor data, imagery and third-party research material; privacy and participant authority remain controlling.
- **NAKEBUSEN-The-Black-Pearl:** commercial and cultural expression. GPL applies only to software actually granted under it; GFDL may apply to controlled manuals/reference works. Customer records, service materials, brand assets, photographs and cultural content are not automatically open-licensed. ONLY NAKEBUSEN TRANSACTS.

## 8. Contributor and release controls

Before accepting or publishing a contribution:
- Identify author(s), copyright holder(s) and contribution provenance.
- Confirm the contributor is authorised to grant the stated licence.
- Record the exact SPDX expression at file or component scope.
- Preserve third-party copyright and licence notices.
- Obtain consent and document permitted uses for recordings, images, performances, oral histories and participant material.
- Keep customer, personal and confidential information out of public commits.
- Separate software licensing from brand, privacy, data, cultural and contractual permissions.
- Review combined-work and dependency compatibility before distribution.
- Mark unknown rights explicitly; do not infer permission from public availability.

No blanket CLA, copyright assignment or transfer of contributor ownership is created by this policy. Any such mechanism requires a separate, explicit governance decision and informed agreement.

## 9. Repository implementation status

This document establishes the common policy baseline and repository-level navigation. It does not certify that every file has been audited, that every document has been relicensed, that all contributors have granted rights, or that every release is compliant.

The five repository pull requests are reviewable implementation proposals. Existing root `LICENSE` files are preserved. File-level migration and rights verification remain a separate, staged task.

## 10. Authoritative references

- [GNU General Public License version 3](https://www.gnu.org/licenses/gpl-3.0.html)
- [GNU Free Documentation License version 1.3](https://www.gnu.org/licenses/fdl-1.3.html)
- [GNU licence recommendations](https://www.gnu.org/licenses/license-recommendations.html)
- [GNU GPL FAQ](https://www.gnu.org/licenses/gpl-faq.html)
- [SPDX: GPL-3.0-only](https://spdx.org/licenses/GPL-3.0-only.html)
- [SPDX: GFDL-1.3-or-later](https://spdx.org/licenses/GFDL-1.3-or-later.html)

**Governing principle:** License what the rights-holder controls. Preserve what upstream grants. Ask before relicensing. Keep cultural authority, consent and human dignity outside assumptions made by a software licence.
