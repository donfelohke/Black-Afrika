# Country Dossier Standard

**Scope:** 54 African UN member states, with a separate AU institutional roster and carefully differentiated political-status records.  
**Status:** Required schema; individual dossiers must be researched and verified independently.

## 1. Country dossier contents

Every country dossier follows the same minimum structure:

1. **Identity and status:** official names, capital(s), administrative divisions, independence/constitutional milestones, UN and AU membership, regional memberships, recognition and disputed-status notes.
2. **Geography:** location, borders, landforms, geology, climate, water systems, ecosystems, hazards and environmental change.
3. **People and society:** population estimates and census dates, demographic structure, migration, urbanisation, peoples, languages, religion and social organisation. Avoid treating ethnicity as fixed or exhaustive.
4. **Historical chronology:** deep-time and archaeological context; ancient and precolonial formations; trade and external connections; slave trades; colonial rule; resistance; independence; post-independence; contemporary developments.
5. **Intellectual and cultural life:** philosophy, oral traditions, literature, music, visual arts, architecture, craft, foodways, sport, media and cultural institutions.
6. **Constitution and governance:** constitutional text, state structure, executive, legislature, judiciary, elections, decentralisation, customary authorities, public administration and oversight.
7. **Law and rights:** legal system, rights framework, citizenship, land tenure, treaty obligations, court decisions and documented implementation gaps.
8. **Political economy:** national accounts, currency, central bank, public finance, taxation, debt, trade, investment, labour, poverty, inequality, ownership and informal economy.
9. **Productive systems:** agriculture, pastoralism, fisheries, manufacturing, services, minerals, energy, logistics, technology and value chains.
10. **Human development:** health, education, housing, water, sanitation, food security, social protection and relevant outcome data.
11. **Science and technology:** universities, research institutes, scientific output, engineering capability, digital infrastructure, innovation and technical constraints.
12. **Infrastructure and cities:** transport, ports, roads, rail, aviation, electricity, water, telecoms, housing and urban governance.
13. **Ecology and climate:** biodiversity, conservation, land and water governance, climate exposure, adaptation and environmental justice.
14. **Security and peace:** constitutional security architecture, conflict history, organised violence, peace processes, civilian protection, regional cooperation and human security. Research is descriptive and prevention-oriented.
15. **Foreign relations:** bilateral relations, treaties, diplomatic missions, AU/REC engagement, multilateral voting and negotiations, trade relationships and diaspora relations.
16. **Contemporary assessment:** achievements, structural constraints, policy debates, contested claims and clearly dated developments.
17. **Future scenarios:** alternative scenarios, assumptions, risks, distributional effects and capability requirements; not predictions presented as facts.
18. **Sources and research gaps:** primary-source register, scholarly bibliography, official datasets, oral-history protocols, claim ledger, unresolved questions and last-reviewed date.

## 2. Required metadata

Each dossier must include a stable entity identifier; preferred and alternate names with provenance; geographic scope and map source/date; data reference period and publication date for every indicator; source class [P], [S], [C] or [U] where applicable; claim status and confidence explanation; methodology, definitions, units and comparability caveats; reviewer and review date where known; version history and correction links; rights, consent and privacy restrictions.

## 3. Indicator rules

Never present a statistic without source, year, unit, definition and relevant methodology. Distinguish census counts from estimates, nominal from purchasing-power measures, current prices from constant prices, national from subnational averages, and official statistics from modelled estimates. Avoid ranking countries where indicator definitions or reference years are not comparable.

## 4. Political status and recognition

Keep separate fields for UN membership; AU membership; regional organisation membership; diplomatic recognition (including recognising state and date where material); effective administration/control where relevant and sourced; constitutional or territorial claims; disputed or unresolved status.

The AU has 55 member states; the United Nations has 54 African member states. The Sahrawi Arab Democratic Republic is an AU member and its international status and Western Sahara's territorial status are contested. It must not be silently omitted or represented as equivalent to a universally recognised UN member state. Verify current institutional records before publication.

## 5. Publication gate

A country dossier may be marked PUBLISHED only after core legal and constitutional sources are checked; major historical claims have source support and context; current indicators have dates, definitions and citations; foreign-relations and membership records are verified; contradictions and political-status sensitivities are disclosed; privacy, rights and community-knowledge requirements are reviewed; and a qualified subject reviewer has reviewed the draft.

## 6. Coverage register fields

| Field | Meaning |
|---|---|
| entity_id | Stable internal identifier |
| official_name | Official name and source |
| short_name | Preferred display name |
| entity_type | UN member state / AU member / territory / disputed entity / historical polity |
| un_membership | Yes/no and source |
| au_membership | Yes/no and source |
| regional_memberships | Dated membership records |
| dossier_status | Maturity state |
| last_reviewed | ISO date or UNKNOWN |
| primary_sources | Count or linked register |
| open_gaps | Explicit research gaps |

The register is a work tracker, not a political recognition instrument.
