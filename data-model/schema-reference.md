# Data Model Reference

## Overview

The semantic model imports 1 fact table from the Databricks Gold layer (`fact_trips`) and adds 2 model-time tables: `Dim_Date` (calculated DAX) and `_Measures` (empty host for 69 DAX measures).

~~~mermaid
erDiagram
    fact_trips ||--o{ Dim_Date : business_date
~~~

## Tables

### `fact_trips` (imported from Databricks Gold)

The single fact table. One row per trip.

| Column | Type | Source | Description |
|---|---|---|---|
| `business_date` | DATE | LakeFlow Silver | Trip date (no time component) |
| `city_id` | STRING | Bronze (RTO code) | RTO code (e.g. `GJ02` for Vadodara) |
| `city_name` | STRING | Bronze | One of 10 cities |
| `sales_amt` | DECIMAL | Bronze | Trip revenue in INR |
| `distance_kms` | DECIMAL | Bronze | Trip distance in kilometers |
| `distance_kms (bins)` | STRING | Power BI binning | Auto-bins: 0–5, 5–10, 10–20, 20–50, 50+ |
| `passenger_rating` | INT | Bronze | 1–10 scale |
| `driver_rating` | INT | Bronze | 1–10 scale |
| `passenger_category` | STRING | Silver enrichment | `new` or `repeated` |
| `Segment_Type` | STRING | Silver enrichment | `Typical` or `Whale` (distance > P95) |

**Cities (10):** Lucknow, Surat, Jaipur, Kochi, Chandigarh, Indore, Visakhapatnam, Vadodara, Coimbatore, Mysore.

### `Dim_Date` (calculated DAX)

Standard date dimension calculated at model time from `fact_trips`.

~~~dax
Dim_Date =
ADDCOLUMNS(
    CALENDAR(MIN('fact_trips'[business_date]), MAX('fact_trips'[business_date])),
    "Year", YEAR([Date]),
    "Quarter", "Q" & QUARTER([Date]),
    "MonthName", FORMAT([Date], "MMM"),
    "Year Quarter", YEAR([Date]) & "/Q" & QUARTER([Date]),
    "Year Month", YEAR([Date]) * 100 + MONTH([Date])
)
~~~

### `_Measures` (host table)

Empty table that hosts all 69 DAX measures organized into 11 display folders. See [`dax-library/all-measures.dax`](../dax-library/all-measures.dax).

### `_Meta` (housekeeping)

Single-row table with model metadata.

~~~dax
_Meta = ROW("LastRefresh", NOW())
~~~

## Relationships

| From | To | Cardinality | Direction |
|---|---|---|---|
| `fact_trips[business_date]` | `Dim_Date[Date]` | Many-to-One | Single |

## Date window

The model covers **August 2025 through December 2025** (5 months).

## Sample data

See [`sample-fact-trips.csv`](sample-fact-trips.csv) for 10 sample rows you can use to mock the model locally without Databricks access.