# Canonical Repository Identity, Reference and Reconciliation Policy

**Effective:** 29 December 2026  
**Status:** Owner-approved working standard  
**Scope:** All eight public repositories owned by `donfelohke`, their branches, public pages, documentation, metadata proposals, workflows, tests, research records and cross-repository integrations.

## 1. Governing rule

The exact current GitHub repository slug is the sole canonical repository identity and URL basis. Every repository directory, navigation item, link, badge, workflow reference, source citation, integration configuration and copy of the portfolio inventory must resolve to one of the eight names below.

A project, practice, brand, research programme, person or public-facing title may have its own display identity. It is not an alternative repository name. Never use a shortened project name as though it were a GitHub repository slug.

## 2. Canonical eight-repository register

| Exact repository | Project identity | Authoritative responsibility |
|---|---|---|
| `donfelohke` | F3L0H | Founder profile and portfolio orientation |
| `donfelohke.github.io` | FELOH Public Platform | Public website and audience routing |
| `Black-Afrika` | Black-Afrika | Research & Knowledge Preservation; Afrika-focused research, recovery, preservation and documentation; hosts the shared FELOH Corpus governance framework without replacing specialist authority |
| `NAKEBUSEN-The-Black-Pearl` | NAKEBUSEN — The Black Pearl | Loc-care enterprise, customer operations, service scope, prices and sole commercial transaction interface |
| `WARENA-Digital` | WARENA | Systems engineering, infrastructure, libre-first computing and reproducibility |
| `GENJE-Digital-Natives` | GENJE | Creative practice, sound, livecoding, movement, choreography and performance |
| `IKAI-Reflective-Computing` | IKAI | Reflective-computing research and integration studies |
| `Gallery` | Gallery | Creative-asset rights, consent, attribution, provenance and publication governance |

## 3. Identity boundaries

- **Repository slug:** exact GitHub name, case and punctuation preserved.
- **Project identity:** approved human-readable name used in titles and explanatory prose.
- **Practice/domain:** the work conducted by a project; it does not rename its repository.
- **Historical identifier:** an old repository slug, URL or proposed name retained only where necessary to explain provenance or a dated decision.

The short names NAKEBUSEN, WARENA, GENJE and IKAI remain valid project/practice identities. They must not be used as GitHub repository destinations. Black-Afrika is the Research & Knowledge Preservation practice. FELOH Corpus is the shared governance and knowledge-coordination framework housed in `Black-Afrika`; it is not a separate repository or alternate project title. Do not link to or describe a separate `feloh-corpus` repository. Do not propose renaming `Black-Afrika` to `FELOH-Corpus` in current navigation or metadata.

## 4. Canonical URL patterns

Use these destinations in all current material:

- Repository root: `https://github.com/donfelohke/<EXACT-REPOSITORY>`
- File: `https://github.com/donfelohke/<EXACT-REPOSITORY>/blob/main/<PATH>`
- Directory: `https://github.com/donfelohke/<EXACT-REPOSITORY>/tree/main/<PATH>`

Use the exact repository slug even when the visible link text is the project identity. Never depend on GitHub redirects as the canonical navigation mechanism.

## 5. Treatment of older material

Do not rewrite history or erase provenance. Dated snapshots, archived decisions, historical plans and migration records may retain the exact former identifier when the historical fact is relevant. Such occurrences must be visibly framed as historical and must not be copied into current navigation, metadata, live examples, workflows, tests or operational instructions.

Where an old record remains useful, add a current canonical destination and clarify that the old identifier is historical, superseded or a former proposal. Remove obsolete repository URLs from active content. Do not delete useful research or historical source records merely to make a text search appear clean.

## 6. Cross-repository authority and information flow

- `donfelohke.github.io` presents and routes; it does not supersede specialist sources.
- `Black-Afrika` carries the Afrika research, recovery, preservation and documentation programme and hosts the FELOH Corpus shared governance documentation for identity, terminology, evidence, research method and portfolio coordination; it does not absorb specialist ownership.
- `NAKEBUSEN-The-Black-Pearl` alone owns loc-care commercial facts and transactions. **ONLY NAKEBUSEN TRANSACTS.**
- `WARENA-Digital` owns engineering and infrastructure implementation/research records.
- `GENJE-Digital-Natives` owns creative practice and authorship records.
- `IKAI-Reflective-Computing` owns its research questions, protocols and evidence; it is not a released product or separate commercial channel.
- `Gallery` owns asset provenance, rights, consent and channel-specific publication decisions.
- `donfelohke` is the founder/profile orientation layer, not a competing source of specialist facts.

Mirrors and summaries must link to the authoritative record, state their scope and maturity, and be updated when the source changes. No copied value becomes authoritative merely through repetition.

## 7. Reconciliation checklist

Apply this policy to all copies and technical surfaces:

1. README headings and identity blocks; repository descriptions and topic proposals.
2. Profile README, public website pages, page navigation, footer, sitemap and structured data.
3. Documentation indexes, ecosystem maps, repository registers, architecture diagrams and dependency maps.
4. Research citations, source links, technical examples, install/run instructions and API/configuration examples.
5. GitHub Actions workflows, badges, release automation, issue/PR templates, CODEOWNERS and security/support instructions.
6. Tests, fixtures, snapshots, link-check rules, scripts and generated manifests.
7. Metadata, package/repository references, deployment settings and integration documentation.
8. Historical documents: preserve provenance, but label superseded identities and route readers to current canonical destinations.

Search all eight repositories for old slugs, old URLs, case variants, proposed repository names and stale references. Review each match in context: distinguish a genuine old repository identity from a valid project name, ordinary technical term, external project or historical statement. Do not perform blind global substitutions.

## 8. Acceptance and evidence

A reconciliation is complete only when:
- all eight exact repository names are represented consistently;
- current navigation and operational links use canonical destinations;
- no obsolete repository alias is presented as a live repository;
- project names remain correctly distinguished from repository slugs;
- historical records retain provenance without controlling current behavior;
- cross-repository responsibilities and source precedence agree;
- workflows, tests, pages and integrations pass their relevant checks;
- repository settings are read back after any settings mutation.

A README edit or merged pull request alone is not proof that every copy, workflow, external link, website deployment or GitHub setting is reconciled. Record checks actually run and all unresolved items explicitly.
