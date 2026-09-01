---
name: corporate-investigative-research
description: "Conduct evidence-led investigations of companies, owners, executives and business groups using current multilingual sources, corporate records, financial reporting, relationship mapping and clearly separated hypotheses."
---

# Corporate Investigative Research

Use this skill when the user asks to reconstruct a company, organization, business group or public business-person story: ownership, transactions, assets, management, financial condition, affiliates, relationships, scandals, rumors or investment risks. Treat relocation, sanctions, lawsuits and other dimensions as case-specific questions, not mandatory topics.

## Operating rules

1. Fix the as-of date, period, entities and jurisdictions before searching. Treat a parent, operating subsidiary, buyer and asset as separate legal objects.
2. Search in the languages that match the case. Use English for cross-border coverage and the official/local languages of each material jurisdiction; use Russian when the entity, owner, asset, counterparty, regulator or source base makes it relevant. Do not search languages that cannot change the answer.
3. Start with primary sources: company disclosures, audited/IFRS and local statutory reporting, stock-exchange filings, sanctions notices, official registries, regulator decisions, court files, lender/project documents and beneficial-owner records. Use reputable media to reconstruct chronology and motives.
4. Maintain a source ledger for substantial work. Every important claim needs a URL, publication date, source class and a short limitation. Prefer one primary source plus one genuinely independent confirmation for material ownership, transaction and financial claims; syndicated copies of one source count once.
5. Preserve reproducibility. Record the access date, exact document/page or field, dataset or filing version, and whether the source was directly read, dynamically rendered, paywalled, archived or only discovered through a search result. Preserve an archive URL or file hash when lawful and useful. Never present an inaccessible or unopened source as verified.
6. Label evidence: `A` primary/official, `B` reputable secondary, `C` industry/aggregator, `D` forum/Telegram/blog. Do not promote a D-signal to fact without an A/B document.
   Source class measures provenance, not truth. Rate conclusion confidence as `high`, `moderate`, `low` or `unresolved` from independence, identity match, as-of fit, directness and contradictions.
7. Keep a separate hypothesis register for rumors, suspected related-party transactions, hidden control, asset stripping, political links and unexplained price/valuation gaps. Phrase these as questions to verify, never as accusations.
8. Reconstruct transactions as a chain: announcement → regulatory/sanctions constraint → legal mechanism → closing → cash/debt/dividend flows → ownership and governance after closing → operational consequences.
9. Separate “control”, “ownership”, “commercial relationship”, “financing”, “common director” and “geographic coincidence”. A historical bank relationship does not prove current control by the bank's parent group.
10. Keep financial perimeters separate. Do not add pre-sale group figures to post-sale successor figures. Distinguish IFRS, local statutory reporting, management/non-IFRS metrics, discontinued operations and unaudited operating releases.
11. For Russian legal-entity financials, read `references/rfsd.md` and use RFSD when it can test the question. Before querying, establish the target entity's registration region for the relevant date; then filter server-side by region and INN/OGRN, pin the dataset revision, and keep RFSD's unconsolidated RAS perimeter separate from group IFRS and management reporting.
12. Build a relationship graph only when people, entities or institutions materially affect the case. Use nodes for people, companies, state bodies, banks, courts and assets; label every edge with relationship type, direction, effective dates and source ID. Separate established, inferred and unverified edges with a legend.
13. Add a public photograph only when the user requests it or it materially resolves identity in a visual. Use a legally reusable, cited image or a neutral no-photo node. Never infer identity from visual similarity and never include private addresses, private contacts or unnecessary sensitive data.
14. If a map materially helps, produce a clearly labelled geographic map from open data and approximate coordinates. If a relationship or event structure helps, produce a deterministic SVG/PNG diagram; do not use an AI-generated image where exact topology or labels matter.
15. Maintain an adverse-event register only for material, sourced signals involving misconduct, sanctions, litigation, governance, minority-holder harm, unexplained asset or cash movements, or other events that can change the decision. Label each item as fact, allegation, lead or hypothesis and state the evidence needed to verify or refute it.
16. Do not convert a weak signal into an accusation. For allegations involving named people, use neutral wording, preserve the presumption that the claim is unproven, include the source date and limitations, and distinguish association from wrongdoing.

## Investigation workflow

- Before substantial research, create or fill `research/case-brief.md` from [references/case-brief-template.md](references/case-brief-template.md). Record target entities and identifiers, period, jurisdictions, relevant languages, user-supplied sources, privacy boundaries and deliverable. Do not silently expand the case.
- Scale the research pack to the decision. A rapid check may keep sources and gaps inline; standard or deep work should use the relevant schemas in [references/research-pack.md](references/research-pack.md). Create a visual-source register only when visuals are used.
- Search official and independent sources in waves: entity/transaction names and aliases; registry and ownership; financials; sanctions/regulation; assets and licenses; people and affiliations; rumors and social channels. Search legal identifiers, transliterations, former names and local-language spellings to reduce namesake errors.
- At each major section, record what is established, what is inferred, what is unknown and what document would close the gap.
- Treat the investigation dimensions as a case matrix. Select only the relevant dimensions for the entity and user question; do not mechanically repeat a relocation, sanctions, mining or political-links section in every case.
- Include only the visual and analytical components that materially clarify the case. When relevant, include a “who wins / who loses / why” table, a governance/ownership diagram, a person-and-affiliation graph, an asset map, financial tables for each perimeter and an adverse-event/risk/hypothesis register.

## Institutional controls

- Use public, licensed, user-provided, or otherwise authorized information. Do not solicit trade secrets or material non-public information. Quarantine and escalate potentially confidential or price-sensitive inputs before continuing.
- Respect privacy, data-protection law, sanctions, court restrictions, source terms and information barriers. Minimize personal data and exclude private addresses, contacts, credentials, family details and health information unless lawfully public and strictly material.
- Separate internal/user evidence from publishable public evidence. Do not contact subjects, counterparties, employers, regulators or other third parties, or make external disclosures, without explicit authorization.
- Require legal/compliance and qualified human review before publishing allegations, making client or investment decisions, filing regulatory material, or taking action against a named person or entity.

## Deliverable

For a DOCX deliverable, use the `docx` skill and the user's house template. Apply AEB/GOST formatting only when requested. Render and visually inspect the title page, contents, tables, figures, source appendix and last page. Check figure aspect ratios, labels, legends, links, repeated headers, page numbers and accidental blank pages.

## Visualisation routing

- Use a map only when geography changes the analysis. Use open geographic data, approximate coordinates and a visible disclaimer; distinguish countries, cities, assets and projects with a legend. Do not imply a license boundary or exact site location from approximate points.
- Use Mermaid or another deterministic SVG/PNG renderer for exact relationship, ownership and event topology. Prefer manual routing or a layout with collision avoidance when labels, photographs or evidence tags are present.
- Use image-generation tools only for illustrative, non-evidentiary artwork. Never generate a person's likeness, a document, a map, a corporate logo or an investigative diagram when factual topology or identity matters.
- Keep a source ID beside every non-obvious edge or image in the visual-sources register or figure caption. A photo source proves provenance of the image, not the person's role or relationship.

Read [references/source-map.md](references/source-map.md) when building a source plan or investigating ownership/financial/sanctions questions. It contains a reusable source-routing and verification checklist.

## Completion gate

Before delivery verify that legal identities and as-of dates are resolved; ownership, control, governance, financing and commercial links remain distinct; material claims have traceable evidence and limitations; financial perimeters and accounting bases are not mixed; RFSD records, when used, were region-routed before retrieval, revision-pinned and labeled as unconsolidated RAS; contradictory evidence and unresolved gaps are visible; personal or restricted information was minimized or escalated; and allegations received appropriate human/legal review for the intended use.
