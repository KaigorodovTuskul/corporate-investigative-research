# RFSD: Russian Financial Statements Database

Use `irlspbru/RFSD` on Hugging Face for Russian legal-entity financial history, peer screening, non-filing checks and anomaly discovery when those questions are material. It is open, year-partitioned Parquet data derived from official Rosstat and Federal Tax Service sources. The repository has yearly files, not downloadable regional shards.

## Required workflow

1. Open the current dataset card and changelog. Record the RFSD semantic version, immutable Hugging Face revision SHA, covered years, access date and CC BY 4.0 attribution. Do not assume the version or period from this file.
2. Resolve each entity by INN and OGRN from a registry or filing. Determine its registration region and `region_taxcode` for the relevant as-of date before touching RFSD; do not infer current region only from the first digits of INN. For a group, build the region set from the legal entities in scope rather than using only the parent's region.
3. Use a server-side SQL, Data Studio or API query that supports row filtering and column projection. Apply predicates in this scope: `region_taxcode` or `region` → INN/OGRN → required years; select only required financial lines and quality flags. Export only the filtered result.
4. Never call an all-dataset loader, clone the data repository, or download all yearly files for a company investigation. Because RFSD is partitioned by year rather than region, downloading `RFSD/year=YYYY/part-0.parquet` still downloads every region for that year. If server-side regional filtering is unavailable, use the dataset viewer or GIR BO/FNS for the target company instead of falling back to the full archive.
5. Record region, region code, identifiers, years, selected columns and query method. Inspect `eligible`, `filed`, `financial`, `simplified`, `articulated`, `totals_adjustment`, `outlier` and `imputed` alongside every financial result.
6. Confirm line definitions, units and form changes against the dataset dictionary and the Russian accounting form effective for that year. From 2025, form changes can move concepts between line codes; do not splice incompatible lines into a trend without reconciliation.
7. Reconcile material values to GIR BO/FNS or the filed statement and explain differences. Keep RFSD separate from audited IFRS, management metrics and consolidated group reporting.

Minimum query contract:

```sql
SELECT inn, ogrn, region_taxcode, <required financial lines>,
       filed, imputed, articulated, totals_adjustment, outlier
FROM <RFSD year partition(s) in scope>
WHERE region_taxcode IN (<target region codes>)
  AND inn IN (<target INNs>);
```

Run this contract only through a remote query path that filters before download. The SQL is a scope invariant, not a requirement to install a particular database package.

## Interpretation limits

- RFSD contains annual unconsolidated Russian Accounting Standards data for legal entities, not a corporate group's IFRS perimeter.
- Missing, non-filed and imputed observations are analytically different. Null is not zero, and `imputed=1` must remain visible.
- `outlier=0` does not guarantee economic plausibility; run ratio, scale and year-on-year checks and inspect contradictions.
- Registration geocoding is not an operating-asset location. Respect `geocoding_quality` and never infer a plant, licence or business presence from coordinates alone.
- Industry and peer screens require stable OKVED treatment, comparable entity perimeters and controls for inactive, financial, simplified and non-filing firms.
- RFSD can generate a lead; it cannot establish beneficial ownership, related-party status, fraud, asset stripping or hidden control without independent records.

## Citation

Cite the pinned Hugging Face dataset revision and Bondarkov, Ledenev and Skougarevskiy, “Russian Financial Statements Database,” *Scientific Data* 12 (2025), DOI `10.1038/s41597-025-05150-1`.
