# Kenya–Africa–Global Relations Registers and Metadata Standard

**Programme:** KNO-PROG-002  
**Status:** DATA DESIGN / PROPOSED SCHEMA  
**Date:** 30 December 2026

## 1. Purpose

Provide interoperable, traceable registers for countries, institutions, treaties, diplomatic events, claims, sources, datasets and publications. Extend existing Corpus registers where possible; do not create competing duplicate authorities.

## 2. Register inventory

| Register | Content |
|---|---|
| Country and political-entity register | Names, identifiers, recognition/status notes, source dates |
| Institution register | Mandate, legal basis, membership, organs, location and official sources |
| Regional membership register | Organisation, country, membership dates, status and source |
| Treaty and agreement register | Instrument identity, parties, type, legal status, dates and source |
| Bilateral relationship register | Kenya–partner relationship dossiers |
| G2G programme register | Responsible agencies, financing, milestones, implementation and outcomes |
| Diplomatic event register | Visits, summits, consultations, communiqués and follow-up |
| AU/REC decision register | Decision text, authority, addressees, implementation and review |
| Claim register | Bounded factual propositions and evidence |
| Source register | Provenance, source type, date, retrieval and rights |
| Dataset register | Producer, definitions, period, units, licence and limitations |
| Publication register | Scholarly/public edition, version, review and status |
| Research-gap register | Unanswered questions, missing evidence and next action |

## 3. Identifier convention

Use stable identifiers:
- Programme: KNO-PROG-###
- Research project: KNO-RES-###
- Country: KNO-COUNTRY-###
- Institution: KNO-INST-###
- Organisation/REC: KNO-ORG-###
- Treaty/instrument: KNO-TREATY-###
- Diplomatic event: KNO-EVENT-###
- Constitutional record: KNO-CON-###
- Source: KNO-SRC-###
- Claim: KNO-CLM-###
- Dataset: KNO-DATA-###
- Publication: KNO-PUB-###

Do not reuse IDs after deletion or supersession. Preserve redirects and supersession relationships.

## 4. Minimum metadata example

```yaml
id: KNO-TREATY-001
title: "Official instrument title"
parties: []
instrument_type: "treaty | protocol | MOU | communiqué | other"
legal_status: "proposed | signed | ratified | in_force | expired | disputed | unknown"
dates:
  announced: null
  signed: null
  ratified: null
  entered_into_force: null
  amended: null
  expired: null
responsible_institutions: []
scope: ""
financial_commitments: []
implementation_stage: "unassessed"
beneficiaries_and_affected_groups: []
sources: []
claims: []
limitations: []
last_verified: null
review_status: "not_reviewed"
```

This is a schema example, not a real treaty record. Use ISO 8601 dates, ISO 3166 country codes where appropriate, controlled vocabularies and explicit null/unknown values. Never invent a missing date, value or legal status.

## 5. Relationship graph

Connect records rather than copying them:
- country ↔ institution membership;
- country ↔ bilateral relationship;
- parties ↔ treaty/instrument;
- treaty ↔ responsible institution and implementation project;
- diplomatic event ↔ statement and resulting commitments;
- commitment ↔ financing, procurement and delivery evidence;
- claim ↔ supporting and contradicting sources;
- dataset ↔ published analysis;
- scholarly publication ↔ accessible public edition.

## 6. Data integrity and rights

- Preserve source URL, issuing body, title, publication date, retrieval date and archive location.
- Record licence and reuse conditions; public access is not automatically permission to republish.
- Do not commit confidential diplomatic, personal, security-sensitive or community-restricted information to public repositories.
- Store only safe metadata or public-source references where underlying material is restricted.
- Use checksums for frozen primary-source files.
- Record corrections and supersession; do not erase historical records.
- Validate unique IDs, required fields, links, date formats and controlled vocabularies automatically.

## 7. Review and publication

Registers are research infrastructure, not proof of completeness. Each record must state its maturity, evidence status, last verification date and limitations. Human legal, historical, statistical and community review remains necessary for substantive conclusions.


### Identifier namespace reconciliation — 30 December 2026

The Corpus-wide `docs/source-register.md` and `docs/claim-register.md` are the canonical source and claim authorities. Their established dated IDs (for example, `SRC-KNO-YYYYMMDD-###` and `CLM-KNO-YYYYMMDD-###`) are retained for KNO records. Do not create parallel `KNO-SRC-###` or `KNO-CLM-###` records for the same sources or claims. The `KNO-SRC` / `KNO-CLM` forms in the initial identifier list are reserved and should not be minted unless a future governance decision explicitly changes the Corpus-wide register convention. Record-level identifiers such as `KNO-RES`, `KNO-INST`, `KNO-TREATY`, `KNO-EVENT` and `KNO-DATA` remain governed by this programme schema.
