# Medicare Claims Lakehouse (Databricks)

A learning project that builds a Bronze / Silver / Gold claims warehouse on Databricks
using CMS synthetic Medicare data. It applies payer-data experience (claims, eligibility,
reconciliation) to Databricks, PySpark and Delta Lake.

## Data

CMS 2008-2010 Data Entrepreneurs' Synthetic Public Use File (DE-SynPUF), Sample 1.
The data is synthetic: it contains no real patient information.

- Source: [CMS DE-SynPUF Sample 1](https://www.cms.gov/Research-Statistics-Data-and-Systems/Downloadable-Public-Use-Files/SynPUFs/DESample01)
- Column definitions: [DE 1.0 Codebook](https://www.cms.gov/files/document/de-10-codebook.pdf-0)

The CSV files are not stored in this repo. Download them from CMS and upload them to a
Unity Catalog volume (`/Volumes/workspace/claims_bronze/raw_files/`).

## Architecture

| Layer | Schema | Purpose |
|---|---|---|
| Bronze | `claims_bronze` | Raw files loaded as-is (all columns as text), plus source file name and load time |
| Silver | `claims_silver` | Typed, cleaned, and conformed tables, including member history (SCD Type 2) |
| Gold | `claims_gold` | Fact and dimension tables for reporting *(planned)* |

## Notebooks

| Notebook | What it does |
|---|---|
| `01_bronze_ingest` | Loads the 2008 and 2009 beneficiary files and the inpatient claims file into Bronze tables. 
| `02_exploration` |T-SQL patterns in PySpark: casting, aggregation, window functions, joins, MERGE|


## Findings so far

- **Row counts:** `beneficiary_2008` has 116,352 rows; `inpatient_claims` has 66,773 rows.
- **Grain:** one row in the inpatient table is one *segment* of a claim, not one claim.
  `CLM_ID` + `SEGMENT` is the unique key, so `COUNT(*)` overstates the number of claims.
- **Referential integrity:** every claim's `DESYNPUF_ID` exists in the 2008 beneficiary file (0 orphans).
- **Multi-segment claims:** 68 claims have a second segment. Segment 2 has no claim dates, so it is treated as a continuation of the same stay, not a separate claim. Claim-level fields (dates, provider, payment) come from segment 1; diagnosis and procedure codes are combined from both segments. Segment 2 payment amounts are excluded from claim totals.
- **Member churn:** the 2009 beneficiary file has 114,538 members, all of whom appear in 2008.
  A simple MERGE keeps the 2008-only members as if they were current and overwrites history,
  which is why the Silver layer tracks member changes with SCD Type 2.

## Next steps

- [ ] Silver member history (SCD Type 2) and point-in-time joins
- [ ] Silver claims table at claim grain
- [ ] Data quality checks and reconciliation
- [ ] Gold star schema and a Power BI report
- [ ] Scheduled job and dbt models
