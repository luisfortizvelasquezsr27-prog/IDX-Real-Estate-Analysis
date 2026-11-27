# IDX Real Estate Analysis

**Data Analyst Internship · IDX Exchange · Weeks 1–7**

An analysis of residential listings and closed sales from the February–May 2026 CRMLS source files. The notebooks turn monthly exports into market metrics for comparing sale prices, time on market, and brokerage activity.

`Python` · `pandas` · `Jupyter` · `GeoPandas`

## Project workflow

```mermaid
flowchart LR
    A[Monthly CRMLS exports] --> B[Residential listings and sales]
    B --> C[Exploration and FRED mortgage rates]
    C --> D[Quality checks and cleaning]
    D --> E[Market metrics and school districts]
    E --> F[Full flagged and filtered datasets]
```

## Notebook guide

| Week | Notebook | What it produces |
| --- | --- | --- |
| 1 | [Load the MLS data](data_loading.ipynb) | Combined residential listings and sold CSVs from the monthly exports |
| 2–3 | [Explore the data and add mortgage rates](week_2_3_analysis.ipynb) | Missing-value reports, distribution plots, and monthly 30-year fixed mortgage rates joined to both datasets |
| 4 | [Audit data quality](week_04_data_quality.ipynb) | Type-conversion reports and flags for invalid values, reversed dates, and implausible coordinates |
| 5 | [Clean the data](week_05_cleaning.ipynb) | Deduplicated listings and sales with invalid measurements set to missing and the original flags retained |
| 6 | [Build market metrics](week_06_market_metrics.ipynb) | Sale-to-original-list ratios, price per square foot, transaction timelines, school districts, and segment summaries |
| 7 | [Measure the effect of outlier filtering](week_07_outlier_analysis.ipynb) | Full flagged and filtered CSVs, IQR thresholds, and before-and-after median comparisons |

## What changed after filtering?

The Week 7 comparison starts with cleaned records and applies business rules and 1.5× IQR fences. The full flagged exports let readers review which records the filter excluded.

| Sample | Records before | Records retained | Median days on market |
| --- | ---: | ---: | ---: |
| Closed sales | 48,867 | 40,372 | 17 → 14 days |
| Listings | 88,648 | 81,013 | 19 → 17 days |

Median close price moved from **$830,000 to $800,000** in the filtered sales sample. This measures the effect of filtering the same records.

## Run locally

1. Install the Python packages in your notebook environment.

   ```bash
   python -m pip install jupyter pandas numpy matplotlib geopandas pyogrio
   ```

2. Put your CRMLS exports in the repository root using the names `CRMLSListing*.csv` and `CRMLSSold*.csv`. The repo contains the notebooks. The MLS CSVs are supplied separately.
3. Download the school district boundary GeoJSON and save it in the repository root as `California_School_District_Areas_2024-25.geojson`. [California Department of Education boundary data](https://publish.data.ca.gov/dataset/california-school-district-areas-2024-25)
4. Launch Jupyter from the repository root and run the notebooks in the order shown above. Weeks 2–3 fetch the national 30-year fixed mortgage series and average the weekly observations by month. [FRED MORTGAGE30US](https://fred.stlouisfed.org/series/MORTGAGE30US)

Weeks 1–3 write their working CSVs to the repository root. Weeks 4–7 write audits, cleaned data, segment summaries, and filtered exports to `week_4_7_outputs/`.
