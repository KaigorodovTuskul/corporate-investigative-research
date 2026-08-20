# Corporate Investigative Research

An evidence-led Codex skill for investigating companies, owners, executives and business groups.

It helps structure current multilingual research across corporate records, registries, financial reporting, transactions, sanctions, courts, media, relationship networks and public allegations. Facts, allegations, leads and hypotheses remain explicitly separated.

## What it produces

- a defined case brief and research scope;
- a source ledger with source class, date and limitations;
- a chronological event timeline;
- separate ownership, control, financing and affiliation analysis;
- financial tables with clearly separated reporting perimeters;
- relationship graphs for people, entities, institutions and assets;
- maps when geography materially affects the analysis;
- hypothesis, adverse-event, risk and unresolved-gap registers;
- a citation-ready DOCX report when a Word deliverable is requested.

## Core principles

- Russian and English searches are always used unless the user narrows the scope; other languages are selected case by case.
- Primary sources are preferred for ownership, transactions, financials, sanctions, courts and governance.
- Reputable media and industry sources reconstruct chronology and context; forums and social channels are treated as leads.
- Every material claim must be traceable to a source and carry its limitations.
- A relationship, family connection, shared address or historical financing link is not treated as proof of control or wrongdoing.
- Unverified allegations are written neutrally and remain labeled as allegations, leads or hypotheses.
- Public photographs identify image provenance only; they do not prove a person's role or relationship.

## Structure

```text
.
|- SKILL.md
|- agents/
|  `- openai.yaml
`- references/
   |- case-brief-template.md
   |- research-pack.md
   `- source-map.md
```

## Installation

Copy or clone this directory into the Codex skills directory:

```text
Windows: %USERPROFILE%\.codex\skills\corporate-investigative-research
macOS/Linux: ~/.codex/skills/corporate-investigative-research
```

The skill is configured for automatic discovery and can also be invoked explicitly as:

```text
$corporate-investigative-research
```

## Scope and limitations

This skill provides a research workflow and evidence discipline. It does not guarantee access to paywalled, deleted or private material, and it does not turn an unverified signal into a fact. The researcher must record inaccessible sources and unresolved gaps instead of presenting them as verified evidence.

## License

No license has been assigned yet. Until one is added, the repository may be viewed but reuse is not automatically granted.
