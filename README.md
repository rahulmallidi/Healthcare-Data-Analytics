# Healthcare Operations Analytics (SQL + Power BI)

I built this project as an end-to-end healthcare analytics case study focused on business and operations decision-making.  
It combines data quality validation, SQL-based analysis, KPI development, and dashboard reporting.

The dataset is synthetic and used only for analytical practice. No real patient data is included.

![Healthcare Dashboard](docs/dashboard_preview.png)

## Why This Project Matters

Healthcare organizations need reliable reporting to answer questions such as:

- Are admission patterns changing over time?
- Which cost drivers should finance teams monitor?
- Is payer mix stable or shifting?
- Are utilization indicators (length of stay, facility concentration) within expected ranges?

The repository shows how I convert raw records into decision-ready information for leadership, operations, and finance stakeholders.

## Executive Summary (Non-Technical)

After cleaning 55,500 raw records, 54,860 valid and unique records were analyzed.  
Results show a highly balanced population and stable billing trends, with no major spikes by condition, insurance provider, or admission type.

Most notable outcome: hospital activity is fragmented across many facilities, which suggests monitoring should prioritize utilization concentration and outlier detection rather than a small set of dominant hospitals.

## Results and Metrics

### Data Quality and Processing

- Raw records: **55,500**
- Final cleaned records: **54,860**
- Negative billing records removed: **108** (0.19%)
- Duplicate record groups found: **534** groups (exact duplicates)
- NULL values in checked fields: **none**
- Admission coverage period: **May 2019 to May 2024**

### Core KPIs

- Total billing amount: **$1.404B**
- Average billing per admission: **$25,594.63**
- Average patient age: **51.53 years**
- Average length of stay: **15.51 days**
- Length of stay range: **1 to 30 days**
- Unique hospitals in dataset: **39,815**
- Average admissions per hospital: **1.38**

### Business Interpretation

- **Cost stability:** average billing remains in a narrow band (~$25.4K to $25.7K yearly for full years).
- **Operational balance:** emergency, urgent, and elective admissions are close to one-third each.
- **Payer balance:** insurance distribution is near-even across major providers (~20% each).
- **Utilization pattern:** most hospitals appear only once or a few times, indicating a long-tail distribution.

## Scope and Assumptions

- This is a **descriptive analytics** project, not a predictive model.
- All records come from a **synthetic dataset**, so findings are for methodology demonstration.
- Metrics should be interpreted as examples of **decision-support reporting design**, not clinical conclusions.
- Analysis is scoped to fields available in the dataset (demographics, admissions, billing, payer, and outcomes labels).

## Systems Analyst Lens

This project demonstrates systems analyst capabilities across the full reporting lifecycle:

- **Requirement framing:** I translated broad healthcare questions into measurable KPIs.
- **Data governance mindset:** I validated record quality before analysis.
- **Process design:** I structured the SQL workflow into quality, cleaning, analysis, and reporting layers.
- **Stakeholder communication:** I translated technical findings into business-impact statements.
- **Decision support:** I highlighted metrics useful for operations planning, finance monitoring, and trend tracking.

## Business Questions Answered

This project is structured to answer practical stakeholder questions:

- How stable are admission volumes across months and years?
- Are cost patterns consistent across medical conditions?
- Is payer mix changing in ways that affect revenue planning?
- Which utilization indicators (length of stay, facility concentration) require monitoring?
- What KPI set is suitable for an executive-level healthcare operations dashboard?

## Analytical Workflow

1. **Data ingestion:** load synthetic healthcare records.
2. **Validation checks:** profile counts, date ranges, data types, categories, nulls, negatives, and duplicates.
3. **Data cleaning:** remove invalid billing entries and exact duplicates.
4. **Exploratory analysis:** evaluate demographics, conditions, admissions, utilization, insurance, billing, and outcomes.
5. **KPI layer:** define reusable KPI queries for dashboarding.
6. **Visualization:** publish interactive Power BI views for non-technical consumption.

## Dashboard Coverage

The Power BI deliverable includes:

- Total admissions and billing KPIs
- Admission-type distribution
- Medical-condition and test-result distributions
- Insurance mix
- Facility activity view
- Trend analysis (monthly and yearly admissions and billing)

Artifacts are in `powerbi/Healthcare_Analysis.pbix` and `powerbi/DAX Queries.dax`.

## Repository Structure

```text
Healthcare-Data-Analytics/
├── data/
│   ├── raw/
│   │   └── healthcare.csv
│   └── clean/
│       └── healthcare_cleaned.csv
├── docs/
│   ├── dashboard_preview.png
│   └── findings.md
├── kaggle/
│   └── healthcare-data-analysis-using-sql.ipynb
├── powerbi/
│   ├── Healthcare_Analysis.pbix
│   └── DAX Queries.dax
├── sql/
│   ├── 01_data_quality/
│   ├── 02_cleaning/
│   ├── 03_analysis/
│   └── 04_dashboard/
└── README.md
```

## Reproduce the Analysis

1. Load `data/raw/healthcare.csv` into BigQuery table `healthcare`.
2. Run SQL scripts in order:
   - `sql/01_data_quality/`
   - `sql/02_cleaning/create_healthcare_cleaned.sql`
   - `sql/03_analysis/`
   - `sql/04_dashboard/`
3. Use outputs to populate visuals in `powerbi/Healthcare_Analysis.pbix`.

## External References

- Dataset: [Healthcare Dataset on Kaggle](https://www.kaggle.com/datasets/prasad22/healthcare-dataset)

## Suggested Interview Positioning

If you are applying for systems analyst roles, this project can be presented as:

- A reporting-system design exercise from raw inputs to stakeholder-ready outputs.
- A practical example of translating business questions into data checks and KPIs.
- A demonstration of balancing technical depth (SQL quality pipeline) with business clarity (dashboard storytelling).

## Resume-Ready Outcomes

- Built a SQL quality-control and analytics workflow across **55K+ healthcare records**.
- Produced a reusable KPI layer for dashboard reporting in Power BI.
- Converted technical query outputs into plain-language insights for mixed audiences.
- Documented assumptions, process flow, and metric logic for auditability and handoff.
