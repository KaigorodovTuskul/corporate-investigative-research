# Source routing and verification checklist

This is a cross-case routing guide, not a Polymetal-specific checklist. Jurisdictions, industries, languages and registries below are examples: select them from the case brief and add a focused country/industry source list only when the case requires it.

## Search lanes

| Question | First places to search | Verification target |
|---|---|---|
| Legal identity and current officers | Official corporate site, exchange disclosure, AIFC/UK/Russian/Kazakh registry, EGRUL/FNS-derived records | Registration number, status, address, CEO, board, authorized signatories, date of change |
| Ownership and beneficiaries | Company shareholder page, exchange notices, registry, annual report, sanctions/beneficial-owner statements, reputable business media | Direct owner, indirect owner, voting rights, treasury shares, free float, control rights, date of snapshot |
| Transaction chronology | Buyer/seller releases, board or special-committee documents, regulatory approvals, Reuters/RBC/Kommersant/Interfax/RIA | Announcement vs signing vs closing, consideration, debt/dividends, conditions, sanctions permissions |
| Financial condition | Audited IFRS, issuer report, local statutory accounts, bond reporting, rating agency, investor presentation, Cbonds/Smart-Lab as leads | Reporting perimeter, currency, audited status, continuing/discontinued operations, cash/debt, related-party balances |
| Russian legal-entity financials and peers | RFSD on Hugging Face, then GIR BO/FNS and filed statements for confirmation | INN/OGRN, pinned dataset revision, RAS unconsolidated perimeter, filing/imputation/outlier flags, period and units |
| Assets and licenses | Company assets page, annual report, regulator/license register, EBRD/project documents, regional authorities | Legal holder of license, reserve/resource basis, stage, production, end date, JV percentage |
| Sanctions and regulation | OFAC/EU/UK/Kazakh/Russian official notices, company legal analysis, court/permit documents | Exact entity and date, blocked/non-blocked status, general license, operational consequence |
| People and relationships | Board biographies, corporate registries, prior filings, official appointments, high-quality profiles | Same person vs namesake, role dates, common employer, ownership vs friendship inference |
| Rumors and suspicious signals | Smart-Lab, Telegram, forums, blogs, local media | Primary document, court case, registry entry, financial statement or a clearly unresolved status |
| Chinese-language monitoring | Chinese finance/mining media, SMM, EastMoney and local-language searches for company/investor/project names | Independent translation, date, whether it adds evidence or only repeats the English/Russian release |

## Minimum claim record

For each material claim, record:

`claim` · `entity/perimeter` · `as-of date` · `source URL` · `source class A/B/C/D` · `publication date` · `direct quote or numeric field` · `limitation` · `status: fact / inference / hypothesis / unresolved`.

## Financial separation

Use separate columns or tables for:

- the pre-transaction consolidated group;
- the continuing successor after a sale or demerger;
- the discontinued operation;
- the acquired buyer/operating company;
- local statutory accounts versus IFRS and management metrics.

Do not treat enterprise value, equity consideration, debt assumption, dividends and cash received as the same number. Reconcile them explicitly.

RFSD is a screening and analytical source, not proof of group financials, ownership or wrongdoing. Read [rfsd.md](rfsd.md) before using it.

## Relationship language

Use precise labels:

- `ownership/control` — a documented share, voting right or legal control;
- `financing` — lender, borrower, guarantee or project finance;
- `commercial` — supply, tolling, refining, offtake or customer relationship;
- `governance` — director, officer, committee or appointment;
- `historical` — ended relationship with a date;
- `hypothesis` — a lead requiring primary verification.

Avoid writing “connected to” without specifying which label is meant.

## Cross-case traps to check

1. A company can change its domicile, name or registration number without moving every asset, subsidiary or operation.
2. A sale price reported in media may include debt repayment, assumed liabilities, dividends, earn-outs or non-cash consideration.
3. A new national or institutional shareholder may be an anchor investor without owning or controlling the whole company.
4. A bank's historical role does not establish a current link to its parent industrial group.
5. A successor may still depend on a sold asset, supplier, processor, license or cross-border route.
6. A rating is evidence about creditworthiness, not a substitute for ownership, valuation or proof of wrongdoing.
7. Social-media claims about loans, cash extraction, tax avoidance or hidden control need the underlying filing, court record, registry entry or counterparty identity.
8. A shared address, director, adviser, surname or photograph is a lead for checking, not proof of affiliation or family connection.
9. A current legal entity can inherit historical liabilities, while a similarly named entity can be unrelated; verify registration numbers and succession records.

## Optional source modules

Choose only what the case brief calls for:

- mining and licenses: geological regulator, license register, technical report, environmental permit, project lender;
- public-company finance: exchange filings, audited statements, bond documents, rating agency, registrar and shareholder notices;
- private-company ownership: corporate registry, beneficial-owner filings, court records, insolvency materials and transaction documents;
- public-person investigation: official biographies, appointments, company records, court files and reputable profile reporting;
- country/language module: local-language registries, regulators, courts and high-quality local media, with independent translation and the original URL preserved.
