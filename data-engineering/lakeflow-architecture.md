# Data Engineering — LakeFlow Architecture (Phase 1)

> **Scope note:** Phase 1 (Bronze → Gold pipeline) was owned by **Mahmoud Abdelrahman**. This document summarizes the upstream architecture so reviewers can see the full data path. Phase 2 (semantic model + dashboard) is documented in [`../data-model/schema-reference.md`](../data-model/schema-reference.md) and [`../dax-library/all-measures.dax`](../dax-library/all-measures.dax).

## Platform

| Component | Choice |
|---|---|
| Cloud | Databricks Free Edition |
| Storage format | Delta Lake |
| Pipeline framework | LakeFlow Spark Declarative Pipelines (SDP) |
| Catalog | `transportation` |
| Schemas | `bronze`, `silver`, `gold` |
| Pipeline name | `transportation_pipeline` |
| Serving endpoint | Databricks SQL Warehouse |

## Pipeline flow

~~~mermaid
flowchart LR
    A[Raw CSVs] -->|Auto Loader| B[Bronze<br/>raw ingest]
    B -->|DQ rules<br/>type casts<br/>dedupe| C[Silver<br/>cleansed]
    C -->|Enrich + aggregate| D[Gold<br/>star schema]
    D -->|SQL Warehouse| E[Power BI Import]
~~~

## Bronze layer

Raw ingestion from CSV sources. One-to-one with source files, no transformation.

- Table: `bronze.raw_trips`
- Auto-Loader incremental ingest
- Schema inference on first load, schema enforcement after

## Silver layer

Cleansed, deduplicated, and type-cast.

- Table: `silver.clean_trips`
- **Data quality rules (LakeFlow expectations):**
  - `passenger_rating BETWEEN 1 AND 10` — drop violations
  - `driver_rating BETWEEN 1 AND 10` — drop violations
  - `sales_amt > 0` — drop violations
  - `business_date IS NOT NULL` — drop violations
- Type casts: `sales_amt` → DECIMAL(10,2), `business_date` → DATE
- Dedupe by `(trip_id)`

## Gold layer (consumed by Power BI)

Star schema with 1 fact table and 3 dimensions.

| Table | Type | Grain |
|---|---|---|
| `gold.fact_trips` | Fact | 1 row per trip |
| `gold.dim_city` | Dimension | 1 row per city (10 rows) |
| `gold.dim_date` | Dimension | 1 row per calendar date |
| `gold.dim_target` | Dimension | Monthly KPI targets per city |

### Enrichment logic added in Gold

- `Segment_Type` — flagged as `Whale` if `distance_kms > PERCENTILE(distance_kms, 0.95)` per city, else `Typical`
- `passenger_category` — `new` on first occurrence per passenger, `repeated` on subsequent

### City coverage (10 cities with RTO codes)

| City | RTO code |
|---|---|
| Lucknow | UP32 |
| Surat | GJ05 |
| Jaipur | RJ14 |
| Kochi | KL07 |
| Chandigarh | CH01 |
| Indore | MP09 |
| Visakhapatnam | AP31 |
| Vadodara | GJ02 |
| Coimbatore | TN38 |
| Mysore | KA09 |

## Serving

The Gold layer is exposed via a Databricks SQL Warehouse endpoint. Power BI Desktop connects with the official Databricks connector in **Import mode** (not DirectQuery), refreshing on demand during development.

## Notes for reviewers

- This is a self-contained learning project on the Codebasics public dataset, not a production pipeline.
- Free Edition limits (cluster auto-termination, compute caps) shaped some design choices toward Import mode rather than DirectQuery.
- The Power BI semantic model only references Gold tables — no direct dependency on Bronze/Silver internals.