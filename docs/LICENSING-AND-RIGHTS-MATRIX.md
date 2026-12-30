# FELOH Licensing & Rights Matrix

**Status:** Canonical policy baseline for new first-party work  
**Effective:** 2026-12-30  
**Scope:** Software, documentation, research artefacts, datasets, models, hardware materials, creative works and cultural knowledge across FELOH repositories.

## 1. Core rule

A repository-level LICENSE file is not a universal licence for every file, dependency, dataset, model, weight, image, recording, hardware design or cultural record inside it. Every artefact must have an identified rights basis, provenance and scope. Preserve upstream terms; do not relicense third-party material by implication.

## 2. First-party software

- Default for new first-party software source code: **GNU GPL-3.0-only**.
- Use the exact SPDX identifier `GPL-3.0-only` in package metadata, source headers and per-project licensing records where applicable.
- Do not use ambiguous `GPL-3.0` metadata when the intended grant is GPL version 3 only.
- Do not silently convert existing GPL-3.0-or-later grants or third-party code to GPL-3.0-only. Existing grants remain valid for their covered work unless a rights holder makes a lawful change.
- Keep copyright notices and required source, licence and modification notices intact.

## 3. Documentation and instructional works

- Default for substantial first-party manuals, instructional materials and reference documentation: **GNU Free Documentation License 1.3 or later** (`GFDL-1.3-or-later`).
- Short README files, code comments, API docs generated from source and mixed software/documentation artefacts may need a project-specific decision. State the licence in the file or directory when the repository-level default would be ambiguous.
- Documentation that is inseparable from software or distributed as source comments may follow the applicable software licence where that is the clear and intended arrangement.
- Do not apply GFDL to third-party excerpts without checking their licence and quotation rights.

## 4. Third-party code and dependencies

- Retain upstream licence, copyright and attribution notices.
- Record source URL, version or commit, retrieval date, local modifications and licence identifier.
- Check compatibility before combining or distributing.
- Do not copy code from incompatible, unknown or non-redistributable sources into first-party releases.
- Prefer upstream packages and maintained projects over reimplementation.

## 5. Data, research corpora and databases

No blanket GPL or GFDL grant is assumed for datasets. For each dataset, record:
- creator / source and provenance;
- collection method, date and geographic or cultural scope where appropriate;
- personal-data and privacy assessment;
- consent, lawful basis and community permissions where applicable;
- database rights, copyright, contractual terms and access restrictions;
- transformation history, quality limitations and retention rules;
- exact licence or access terms, including any non-commercial or share-alike conditions.

Where rights are unclear, keep the material private or restricted and mark it **UNVERIFIED — NOT FOR REDISTRIBUTION**.

## 6. Models, weights and machine-learning artefacts

Treat model architecture, source code, training data, checkpoints, weights, tokenizer files, evaluation sets and generated outputs as distinct artefacts. Record their individual sources, licences, acceptable-use conditions, provenance, training-data disclosures where available, evaluation limitations and redistribution rights. A GPL licence on a wrapper or repository does not relicense weights or training data.

Do not publish model weights or datasets where the redistribution right is unknown. Do not imply that a model is locally runnable, reproducible or independently auditable without test evidence.

## 7. Hardware, firmware and physical designs

Identify separately:
- CAD files, schematics, PCB layouts and mechanical drawings;
- firmware and host software;
- bills of materials and third-party component datasheets;
- patents, registered designs, safety certifications and trademarks.

Use a deliberate hardware licence for design files when appropriate; software GPL is not a substitute for a hardware-design licence. Preserve component-maker terms and safety notices. Do not claim certification or safe operation without evidence.

## 8. Creative works, media and cultural knowledge

Photographs, illustrations, logos, audio, video, performance recordings, choreography, writing, oral histories, traditional knowledge and community-held cultural materials require item-level provenance and rights review.

Before publication, record:
- creator and rights holder (if known);
- source and capture date;
- licence or permission scope;
- consent for identifiable people and sensitive contexts;
- cultural/community authority or protocol where applicable;
- attribution wording and restrictions;
- permitted media, territories, duration and withdrawal conditions.

**Gallery approval is a publication gate, not a licence.** Asset creation, possession, upload or inclusion in a manifest does not itself grant permission to publish. Do not publish unverified, private, sensitive or culturally restricted material.

## 9. Trademarks, names and identity

Copyright licences do not grant trademark rights. Names, logos, marks, domains, trade dress and identity elements require a separate policy. No software or documentation licence grants permission to imply endorsement, affiliation or official representation.

## 10. Repository implementation

Each specialist repository should maintain:
1. a clear repository-level licence for the dominant first-party work;
2. per-directory or per-file licence notes where mixed artefacts require them;
3. a third-party notices / dependency inventory;
4. an asset or dataset manifest where applicable;
5. provenance and permission records for non-code materials;
6. a release checklist that blocks publication when rights are unknown.

GitHub's detected licence metadata is a classification aid, not proof that every file shares the same licence. Verify the exact SPDX identifier in the actual licence text and project metadata.

## 11. Change control

This matrix is a policy baseline, not legal advice and not a retrospective grant of rights. Existing works retain their current valid grants. If a rights holder, contributor agreement, upstream licence or community protocol imposes a different condition, document the exception and resolve compatibility before distribution. Consult qualified counsel for material legal uncertainty.


## Copyleft application detail

For detailed GPL-3.0-only and GFDL-1.3-or-later application rules, explicit document notices, migration safeguards, contributor authority, third-party compatibility and release controls, see the [FELOH Libre-Source and Copyleft Policy](policies/FELOH-LIBRE-SOURCE-AND-COPYLEFT-POLICY-2026-12-30.md). The matrix above remains the broader artefact-level rights and provenance register; the copyleft policy supplies the detailed software/documentation implementation rules.
