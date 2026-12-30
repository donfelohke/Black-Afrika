# Standards, Licensing and Engineering Quality Framework

**Status:** Proposed programme baseline. Specialist repositories must validate applicability and preserve upstream requirements.  
**Version:** 1.0 · 30 December 2026

## 1. Licensing hierarchy

Apply rights at artefact level and only where the contributor or rights holder can grant them.

| Artefact | Programme baseline | Conditions |
|---|---|---|
| First-party controlled software | **GPL-3.0-only** | Canonical FELOH choice; preserve existing repository licence and rights history; no automatic relicensing |
| Network-facing software | AGPL-3.0-or-later only by explicit work-level decision | Do not silently replace GPL-3.0-only |
| Manuals / substantial technical documentation | GFDL-1.3-or-later | Confirm suitability, invariant sections and third-party permissions |
| Research/policy publications | CC-BY-SA-4.0 where appropriate | Exclude or separately clear third-party material and restricted content |
| Hardware design files | Explicit CERN-OHL-S-2.0 or other justified hardware licence | Separate source files, documentation and product safety obligations |
| Datasets | Case-specific rights and data governance | Database rights, privacy, consent, cultural/community rights and provenance |
| Model weights / AI artefacts | Explicit model terms and provenance | Training data rights, evaluation, restrictions and downstream obligations |
| Music, choreography, recordings and visual works | Rights-holder-specific licence/permission | Copyright, performer rights, samples, consent and context |
| Trademarks and names | Separate brand policy | No implied endorsement or licence |
| Personal, confidential or restricted data | Not publicly licensed by default | Lawful basis, purpose, access, retention and deletion controls |

Third-party code, data, models, samples and assets retain their original terms. A repository-level LICENSE does not automatically license every file. Do not assert that GPL grants rights in data or trademarks.

## 2. Copyleft compliance

- Preserve copyright notices and licence texts.
- Record SPDX identifiers where appropriate and maintain third-party notices.
- Check compatibility before combining code or distributing binaries.
- Identify modifications and source correspondence obligations.
- Assess distribution and conveyance facts; do not assume every hosted service triggers GPL source obligations.
- Assess AGPL network interaction only where an AGPL-covered work is deliberately selected.
- No blanket contributor licence agreement, copyright assignment or waiver without explicit institutional decision.
- Do not claim licence compliance until file inventory, provenance, notices and dependency obligations have been reviewed.

## 3. Documentation and research integrity

Use GFDL-1.3-or-later for suitable manuals, not as a blanket licence for participant testimony, personal data, photographs, maps, proprietary standards or third-party research. Research citations must be traceable. Preserve source snapshots where lawful; record source date, access date, author, methodology and uncertainty. Distinguish fact, sourced claim, interpretation, proposal, experiment, implementation, validation and deployment.

## 4. Coding standards

| Technology | Baseline quality checks |
|---|---|
| Python | PEP 8 / PEP 257; Ruff; pytest; type checks where useful |
| Rust | rustfmt; Clippy; Cargo test; safe Rust by default |
| Shell | POSIX portability where required; explicit Bash when used; ShellCheck; shfmt |
| HTML | HTML conformance, semantic elements, WCAG 2.2 AA target and link validation |
| CSS | Valid CSS, responsive behaviour, reduced-motion support and maintainable tokens |
| JavaScript | Explicit browser support, linting, tests, no unnecessary runtime dependencies |
| YAML / GitHub Actions | Schema/syntax validation, least privilege, reviewed actions, full-SHA pinning where feasible |
| Guix / Nix | Pinned inputs, declared channels/lock files, reproducible build attempts and documented differences |
| Data pipelines | Schema validation, provenance, deterministic transformations where feasible and privacy controls |
| ML experiments | Dataset/model versioning, baselines, seeds where applicable, metrics, compute/network/energy and threat model |

Do not impose irrelevant language-specific tools on a repository. Use the native toolchain and record the exact version and command.

## 5. Engineering and safety standards

Identify the applicable national laws, regulator requirements and adopted technical standards before design. For electrical systems, competent licensed professionals must determine applicable wiring, protection, earthing, fire, grid interconnection, battery and commissioning standards. This framework is not a substitute for engineering codes or statutory approvals.

For communications, establish spectrum, equipment conformity, operator and service licensing. For nuclear policy, use competent statutory institutions and recognised international safeguards/safety frameworks; no programme document confers nuclear regulatory authority. For data, map applicable data protection and cybersecurity law. For web/application security, use OWASP ASVS as a risk-based verification reference; for secure development, use NIST SSDF as a lifecycle reference. For accessibility, target WCAG 2.2 AA where applicable.

## 6. Reproducible engineering

Record:
- source repository, commit and release;
- operating system, hardware and firmware;
- toolchain and dependency versions;
- configuration, environment and build inputs;
- data/model versions and rights;
- commands, test results and logs;
- power, compute, storage and network measurements;
- known deviations and limitations;
- rollback, backup and recovery procedure.

A declared environment is not proof of reproducibility. Independent repetition and comparison are required.

## 7. CI/CD controls

For code-bearing projects, configure relevant licence, format, lint, test, type, build, dependency, secret, documentation and security checks. Workflows must use least privilege, avoid untrusted PR code in privileged contexts, pin third-party actions where feasible and avoid committing secrets. Record the actual workflow run and commit. Do not claim branch protection, required reviews or security features without checking settings.

## 8. Standards register

Use authoritative, current references and record version/date at the point of adoption:
- GNU GPL 3.0: https://www.gnu.org/licenses/gpl-3.0.html
- GNU AGPL 3.0: https://www.gnu.org/licenses/agpl-3.0.html
- GNU FDL 1.3: https://www.gnu.org/licenses/fdl-1.3.html
- SPDX licence list: https://spdx.org/licenses/
- REUSE specification: https://reuse.software/spec/
- Python PEP 8 / 257: https://peps.python.org/pep-0008/ and https://peps.python.org/pep-0257/
- Rust style: https://doc.rust-lang.org/style-guide/
- ShellCheck: https://www.shellcheck.net/
- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- OWASP ASVS: https://owasp.org/www-project-application-security-verification-standard/
- NIST SSDF: https://csrc.nist.gov/Projects/ssdf
- Flower documentation: https://flower.ai/docs/

## 9. Adoption rule

Each specialist repository records its selected tools, versions, validation commands, scope and evidence in its own governance/adoption files. Shared programme standards do not certify implementation until the corresponding checks have been executed and recorded.
