# 🚕 GoodCabs — Ride-Hailing Analytics Dashboard

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Made with](https://img.shields.io/badge/made%20with-Power%20BI-F2C811?logo=powerbi&logoColor=black)
![Version](https://img.shields.io/badge/version-v1.0-success)

A 4-page Power BI executive dashboard built on Databricks Gold-layer data — designed for CEO, Operations, and QA personas with a focused dark-navy executive theme.

![Strategic Page](assets/strategic-page.png)

---

## The Problem

GoodCabs operates 10 Indian cities but leadership had no single view connecting revenue trajectory, operational risk, and service quality. Reports lived in spreadsheets, MoM trends were rebuilt manually, and at-risk cities were caught too late. This project consolidates the full operational picture into 4 persona-aligned pages.

---

## Headline Insights

- **Lucknow + Surat hold 47% of network risk**, while the other 8 cities sit at 5% — concentration, not contagion.
- **Whale segment (trips above P95 distance) contributes 12.1% of revenue from only 5% of trips** — long-distance pricing matters disproportionately.
- **Sentiment Gap of -0.24** (passengers harsher than drivers) flags a service-recovery opportunity invisible to either rating alone.
- **Cities Declining 2-Mo = 1** in the latest period, down from 3 — the early-warning system works.

---

## Dashboard Pages

| Page | Persona | Decision question |
|---|---|---|
| Home | All users | Where do I go? |
| Strategic | CEO | Direct the Market |
| Tactical | Operations Lead | Find the Leak |
| Quality | QA Supervisor | Run Operations |

Screenshots of all 4 pages live in [`assets/`](assets/).

---

## Architecture

~~~mermaid
flowchart LR
    A[Raw CSVs] -->|LakeFlow SDP| B[Bronze]
    B -->|DQ and Dedupe| C[Silver]
    C -->|Aggregate| D[Gold Tables]
    D -->|SQL Warehouse - Import| E[Power BI Semantic Model]
    E -->|55+ DAX Measures| F[4-Page Dashboard]
~~~

**Phase 1 (Bronze to Gold) owned by Mahmoud. Phase 2 (Semantic Model to Dashboard) owned by Ibrahim.**

---

## Data Model

~~~mermaid
erDiagram
    fact_trips ||--o{ Dim_Date : business_date
    fact_trips {
        date business_date
        string city_name
        decimal sales_amt
        decimal distance_kms
        int passenger_rating
        int driver_rating
        string passenger_category
        string Segment_Type
    }
    Dim_Date {
        date Date
        int Year
        string Quarter
        string MonthName
    }
~~~

Full column reference in [`data-model/schema-reference.md`](data-model/schema-reference.md).

---

## Tech Stack

| Layer | Tool | Owner |
|---|---|---|
| Storage | Databricks Delta Lake | Mahmoud |
| Pipeline | LakeFlow SDP | Mahmoud |
| Endpoint | Databricks SQL Warehouse | Mahmoud |
| Connection | Power BI Databricks connector (Import mode) | Ibrahim |
| Modeling | Power BI Desktop | Ibrahim |
| Measures | DAX (55+ measures in 11 folders) | Ibrahim |
| Tuning | DAX Studio + VertiPaq Analyzer | Ibrahim |

---

## What I Built (My Scope)

This was a 2-person ITI capstone. My specific contribution:

- Connected Power BI Desktop to the Databricks SQL Warehouse endpoint (Import mode).
- Built the semantic model: imported `fact_trips`, created `Dim_Date` as a calculated DAX table, set up `_Measures` host table.
- Authored 55+ DAX measures across 11 display folders.
- Designed 4 pages on a 1920x1080 canvas, each aligned to a single persona.
- Designed a dark-navy executive theme with second-encoded arrows (▲ good / ▼ bad / ● neutral) so meaning is reinforced beyond color alone.
- Tuned with DAX Studio + VertiPaq Analyzer.

What I did **not** do: the Databricks pipeline (Mahmoud's scope, credited above).

---

## Folder Map

~~~
goodcabs-analytics/
├── README.md
├── LICENSE
├── .gitignore
├── goodcabs-analytics.pbix       (Power BI dashboard file)
├── assets/                       (4 page screenshots)
├── dax-library/                  (full DAX measure library, 69 measures)
├── data-model/                   (semantic model docs)
└── data-engineering/             (upstream pipeline overview)
~~~

---

## How to Reproduce

1. Clone: `git clone https://github.com/IbrahimAbbas-spec/goodcabs-analytics.git`
2. Open `goodcabs-analytics.pbix` in Power BI Desktop.
3. Re-point the data source if needed: Transform data → Data source settings → Change source.
4. Refresh: Home ribbon → Refresh.
5. Present: View ribbon → Page view → Actual size, then walk Home → Strategic → Tactical → Quality.

If you do not have a Databricks workspace, the schema in [`data-model/schema-reference.md`](data-model/schema-reference.md) describes every column so you can mock the data locally.

---

## Team

| Member | Role | Scope |
|---|---|---|
| Ibrahim Abbas (me) | Analytics Engineer | Power BI semantic model, 55+ DAX measures, 4-page UX |
| Mahmoud Abdelrahman | Data Engineer | Databricks LakeFlow SDP pipeline, Bronze → Silver → Gold |

Special thanks to **Dr. Eman Raslan** for supervising the capstone and to the **Information Technology Institute (ITI)** for the Data Engineering Intensive scholarship.

---

## Author

**Ibrahim Abbas**
Junior Data Engineer · BI Analyst — graduating June 2026
Cairo, Egypt — open to commute (New Cairo, Maadi, Nasr City, Fifth Settlement)

- LinkedIn: https://linkedin.com/in/ibrahim-abbas-de-da-qa
- GitHub: https://github.com/IbrahimAbbas-spec
- Email: ibrahimabbas.contact@gmail.com
- Phone: +20 102 009 8562

**Available immediately after graduation (mid-June 2026)** for Junior Data Engineer / BI Analyst / Data Analyst / ETL Developer / Power BI Developer roles.