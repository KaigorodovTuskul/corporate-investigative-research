---
name: corporate-investigative-research
description: "Conduct evidence-led investigations of companies, owners, executives and business groups using current multilingual sources, corporate records, financial reporting, relationship mapping and clearly separated hypotheses."
---

# Corporate Investigative Research

Use this skill when the user asks to reconstruct a company, organization, business group or public business-person story: ownership, transactions, assets, management, financial condition, affiliates, relationships, scandals, rumors or investment risks. Treat relocation, sanctions, lawsuits and other dimensions as case-specific questions, not mandatory topics.

## Operating rules

1. Fix the as-of date, period, entities and jurisdictions before searching. Treat a parent, operating subsidiary, buyer and asset as separate legal objects.
2. Search in the languages that match the case. Always search Russian and English unless the user explicitly narrows the scope. Build an optional language set per case from the jurisdictions, people, regulators, suppliers and counterparties: for example Kazakh, Chinese, Japanese, French, Arabic or another relevant language. Do not search every optional language by default.
3. Start with primary sources: company disclosures, audited/IFRS and local statutory reporting, stock-exchange filings, sanctions notices, official registries, regulator decisions, court files, lender/project documents and beneficial-owner records. Use reputable media to reconstruct chronology and motives.
4. Maintain a source ledger. Every important claim needs a URL, publication date, source class and a short limitation. Prefer one primary source plus one independent confirmation for material ownership, transaction and financial claims.
5. Preserve reproducibility. Record the access date, the exact document/page or quoted field used, and whether the source was directly read, dynamically rendered, paywalled, archived or only discovered through a search result. Never present an inaccessible or unopened source as if its contents were verified.
6. Label evidence: `A` primary/official, `B` reputable secondary, `C` industry/aggregator, `D` forum/Telegram/blog. Do not promote a D-signal to fact without an A/B document.
7. Keep a separate hypothesis register for rumors, suspected related-party transactions, hidden control, asset stripping, political links and unexplained price/valuation gaps. Phrase these as questions to verify, never as accusations.
8. Reconstruct transactions as a chain: announcement → regulatory/sanctions constraint → legal mechanism → closing → cash/debt/dividend flows → ownership and governance after closing → operational consequences.
9. Separate “control”, “ownership”, “commercial relationship”, “financing”, “common director” and “geographic coincidence”. A historical bank relationship does not prove current control by the bank's parent group.
10. Keep financial perimeters separate. Do not add pre-sale group figures to post-sale successor figures. Distinguish IFRS, local statutory reporting, management/non-IFRS metrics, discontinued operations and unaudited operating releases.
11. Build a relationship graph when people, entities or institutions materially affect the case. Use nodes for people, companies, state bodies, banks, courts and assets; label every edge with the relationship type (family, common business, employment, ownership, appointment, financing, litigation, media allegation or other), direction, date and source ID. Separate established edges from inferred and unverified edges with a legend.
12. Add a public photograph to a person node only when a relevant, legally usable public image is found and its source can be cited. If no reliable image is found, use a neutral no-photo node. Never infer identity from a visually similar image and never include private addresses, private contact details or other unnecessary sensitive data.
13. If a map materially helps, produce a clearly labelled geographic map from open data and approximate coordinates. If a relationship or event structure helps, produce a deterministic SVG/PNG diagram; do not use an AI-generated image where exact topology or labels matter.
14. Maintain an adverse-event register for signals involving possible asset stripping, tax avoidance/evasion, fraud, market abuse, minority-shareholder harm, sanctions circumvention, corruption, administrative influence, law-enforcement links, court disputes, scandals, suspicious deaths, suicides or accidents. Include a signal only with a traceable source and a reason it is relevant; label it as fact, allegation, lead or hypothesis and state the document needed to verify or refute it.
15. Do not convert a weak signal into an accusation. For allegations involving named people, use neutral wording, preserve the presumption that the claim is unproven, include the source date and limitations, and distinguish a family/business association from wrongdoing.

## Investigation workflow

- Before searching, create `research/case-brief.md` from [references/case-brief-template.md](references/case-brief-template.md). Record the target, aliases, legal entities, period, jurisdictions, mandatory Russian/English lanes, optional languages, user-supplied sources, privacy boundaries and requested deliverable. Do not silently expand the case beyond this brief.
- Create `research/source-ledger.md`, `research/timeline.md`, `research/entity-register.md`, `research/hypothesis-register.md`, `research/gap-list.md` and a short synthesis before drafting the final document. Create `research/visual-sources.md` when photos, maps or diagrams are used.
- Use [references/research-pack.md](references/research-pack.md) for the minimum schemas of the entity, hypothesis, gap and visual-source registers; keep the source ledger and timeline in the same evidence-first style.
- Search official and independent sources in waves: entity/transaction names and aliases; registry and ownership; financials; sanctions/regulation; assets and licenses; people and affiliations; rumors and social channels. Search legal identifiers, transliterations, former names and local-language spellings to reduce namesake errors.
- At each major section, record what is established, what is inferred, what is unknown and what document would close the gap.
- Treat the investigation dimensions as a case matrix. Select only the relevant dimensions for the entity and user question; do not mechanically repeat a relocation, sanctions, mining or political-links section in every case.
- For a Russian/Central Asian mining case, use company IR and AIFC/AIX materials, Russian corporate disclosures and EGRUL/FNS-derived data, EBRD/project documents, ACRA/NRA ratings, Kommersant, RBC, Forbes, Interfax, RIA, Smart-Lab and Telegram as appropriate. Treat Smart-Lab/Telegram as leads.
- Include only the visual and analytical components that materially clarify the case. When relevant, include a “who wins / who loses / why” table, a governance/ownership diagram, a person-and-affiliation graph, an asset map, financial tables for each perimeter and an adverse-event/risk/hypothesis register.

## Deliverable

For a DOCX deliverable, read the local AEB/GOST profile and use the `docx` skill. Use A4, margins 30/15/20/20 mm, Times New Roman 11 pt, justified text, dynamic page numbers starting on page 2, an automatic table of contents, repeated table headers, visible light borders and clickable source links. Render through Word/LibreOffice and visually inspect the title page, TOC, tables, figures, source appendix and last page. For every inserted figure, compare source and embedded aspect ratios; inspect the full-resolution figure and its rendered DOCX page. Check that labels fit their nodes, edges do not cross text/photos, maps have a legend and readable country/place labels, and the last page has no accidental blank page.

## Visualisation routing

- Use a map only when geography changes the analysis. Use open geographic data, approximate coordinates and a visible disclaimer; distinguish countries, cities, assets and projects with a legend. Do not imply a license boundary or exact site location from approximate points.
- Use Mermaid or another deterministic SVG/PNG renderer for exact relationship, ownership and event topology. Prefer manual routing or a layout with collision avoidance when labels, photographs or evidence tags are present.
- Use image-generation tools only for illustrative, non-evidentiary artwork. Never generate a person's likeness, a document, a map, a corporate logo or an investigative diagram when factual topology or identity matters.
- Keep a source ID beside every non-obvious edge or image in the visual-sources register or figure caption. A photo source proves provenance of the image, not the person's role or relationship.

Read [references/source-map.md](references/source-map.md) when building a source plan or investigating ownership/financial/sanctions questions. It contains a reusable source-routing and verification checklist.
