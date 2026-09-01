# Corporate Investigative Research

An evidence-led Codex skill for investigating companies, owners, executives and business groups.

It helps structure current multilingual research across corporate records, registries, financial reporting, transactions, sanctions, courts, media, relationship networks and public allegations. Facts, allegations, leads and hypotheses remain explicitly separated.

## What it produces

- a defined case brief and research scope;
- a source ledger with source class, date and limitations;
- a chronological event timeline;
- separate ownership, control, financing and affiliation analysis;
- financial tables with clearly separated reporting perimeters;
- revision-pinned RFSD analysis for Russian legal entities when relevant;
- relationship graphs for people, entities, institutions and assets;
- maps when geography materially affects the analysis;
- hypothesis, adverse-event, risk and unresolved-gap registers;
- a citation-ready DOCX report when a Word deliverable is requested.

## Core principles

- Search languages follow the material jurisdictions and source base; Russian is used when relevant rather than by default for every case.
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
   |- rfsd.md
   |- research-pack.md
   `- source-map.md
```

## Installation

On macOS/Linux:

```bash
git clone https://github.com/KaigorodovTuskul/codex-skill-corporate-investigative-research.git ~/.agents/skills/corporate-investigative-research
```

On Windows PowerShell:

```powershell
git clone https://github.com/KaigorodovTuskul/codex-skill-corporate-investigative-research.git "$env:USERPROFILE\.agents\skills\corporate-investigative-research"
```

The skill is configured for automatic discovery and can also be invoked explicitly as:

```text
$corporate-investigative-research
```

## Scope and limitations

This skill provides a research workflow and evidence discipline. It does not guarantee access to paywalled, deleted or private material, and it does not turn an unverified signal into a fact. The researcher must record inaccessible sources and unresolved gaps instead of presenting them as verified evidence.

## License

No license has been assigned yet. Until one is added, the repository may be viewed but reuse is not automatically granted.
