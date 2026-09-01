# RFSD: Russian Financial Statements Database

Use `irlspbru/RFSD` on Hugging Face for Russian legal-entity financial history, peer screening, non-filing checks and anomaly discovery when those questions are material. It is open, year-partitioned Parquet data derived from official Rosstat and Federal Tax Service sources.

## Required workflow

1. Open the current dataset card and changelog. Record the RFSD semantic version, immutable Hugging Face revision SHA, covered years, access date and CC BY 4.0 attribution. Do not assume the version or period from this file.
2. Resolve each entity by INN and OGRN from a registry or filing. Never match by company name alone.
3. Query only required years, identifiers and columns. Use `RFSD/year=YYYY/part-0.parquet`; do not download the full multi-gigabyte dataset for a single-company check.
4. Record filters and inspect `eligible`, `filed`, `financial`, `simplified`, `articulated`, `totals_adjustment`, `outlier` and `imputed` alongside every financial result.
5. Confirm line definitions, units and form changes against the dataset dictionary and the Russian accounting form effective for that year. From 2025, form changes can move concepts between line codes; do not splice incompatible lines into a trend without reconciliation.
6. Reconcile material values to GIR BO/FNS or the filed statement and explain differences. Keep RFSD separate from audited IFRS, management metrics and consolidated group reporting.

When local Python parquet tooling is already available, one bounded retrieval pattern is:

```python
from huggingface_hub import hf_hub_download
import pyarrow.parquet as pq

path = hf_hub_download(
    repo_id="irlspbru/RFSD",
    repo_type="dataset",
    filename=f"RFSD/year={year}/part-0.parquet",
    revision=revision_sha,
)
rows = pq.read_table(
    path,
    columns=["inn", "ogrn", "line_1600", "line_2110", "line_2400",
             "filed", "imputed", "articulated", "totals_adjustment", "outlier"],
    filters=[("inn", "in", target_inns)],
)
```

Use available native dataset tools instead when they can project and filter the remote partition without a full download. Do not add dependencies merely for a one-row lookup if the dataset viewer or an existing parquet engine suffices.

## Interpretation limits

- RFSD contains annual unconsolidated Russian Accounting Standards data for legal entities, not a corporate group's IFRS perimeter.
- Missing, non-filed and imputed observations are analytically different. Null is not zero, and `imputed=1` must remain visible.
- `outlier=0` does not guarantee economic plausibility; run ratio, scale and year-on-year checks and inspect contradictions.
- Registration geocoding is not an operating-asset location. Respect `geocoding_quality` and never infer a plant, licence or business presence from coordinates alone.
- Industry and peer screens require stable OKVED treatment, comparable entity perimeters and controls for inactive, financial, simplified and non-filing firms.
- RFSD can generate a lead; it cannot establish beneficial ownership, related-party status, fraud, asset stripping or hidden control without independent records.

## Citation

Cite the pinned Hugging Face dataset revision and Bondarkov, Ledenev and Skougarevskiy, “Russian Financial Statements Database,” *Scientific Data* 12 (2025), DOI `10.1038/s41597-025-05150-1`.
