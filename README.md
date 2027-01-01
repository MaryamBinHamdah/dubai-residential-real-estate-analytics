<div align="center">

# 🏙️ Dubai Residential Real Estate & Yield Analytics

### Visual Intelligence · CDS 3543 Data Visualization for Decision Making

### Comparing sale prices, rental yields, comparable service charges, and permit context across Dubai communities

![Data Visualization](https://img.shields.io/badge/ANALYTICS-VISUAL%20ANALYTICS-6D28D9?style=for-the-badge)
![Pipeline](https://img.shields.io/badge/DATA%20WORKFLOW-ETL%20%26%20AGGREGATION-0891B2?style=for-the-badge)
![Deliverable](https://img.shields.io/badge/SCOPE-D1%20%2B%20D2%20%2B%20D3-16A34A?style=for-the-badge)

**A decision-support project that integrates DLD, RERA, and Dubai Municipality open datasets across three dashboards (Matplotlib/Seaborn, Plotly, and Bokeh) to help investors compare Dubai residential communities.**

[Project summary](#about-the-project) · [Data](#data-at-a-glance) · [Workflow](#project-workflow) · [Results](#key-findings) · [Dashboards](#dashboards-overview)

</div>

---

## About the project

This repository consolidates the CDS 3543 (Semester 202610) group submission for **Dubai Property Affordability and Location Accessibility** (Deliverables 1, 2, and 3). Because the source files do not share a single reliable property ID, core indicators are aggregated at the community level using a standardized uppercase `KEY`.

> **Decision question:** Which Dubai residential community offers the most balanced value for a real estate investor when sale price or rent is considered together with comparable service charges and available reported location information?

The analysis supports community-level shortlisting rather than individual property valuations. Gross rental yield (`gross_yield_pct`) is a gross ratio—**not net return after maintenance, vacancy, financing, or transaction fees**—and `SERVICE_COST_NUMERIC` serves as a comparable indicator rather than full ownership cost.

## Data at a glance

Five public open-government datasets (DLD, RERA, Dubai Municipality, and Dubai Data) were inspected, filtered, standardized, and integrated into a 299-key master reference and a 52-community analytical comparison table (Jan–Sep 2026 transactions/rents; permit series through 2026 as partial-year context).

<div align="center">
<table align="center">
<thead><tr><th align="center">Dataset / artifact</th><th align="center">Size or purpose</th></tr></thead>
<tbody>
<tr><td align="center">Transactions (<code>transactions-2026-09-30.csv</code>)</td><td align="center">165,057 raw → 130,932 prepared residential unit rows</td></tr>
<tr><td align="center">Rents (<code>rents-2026-09-30.csv</code>)</td><td align="center">5,203 raw → 3,251 prepared single-unit rental rows</td></tr>
<tr><td align="center">Service Charges (<code>oa_service_charges_*.json</code>)</td><td align="center">169,109 raw → 85,500 prepared non-negative rows</td></tr>
<tr><td align="center">Area Lookup (<code>lkp_areas_*.json</code>)</td><td align="center">301 raw → 299 unique standardized <code>KEY</code> baselines</td></tr>
<tr><td align="center">Building Permits (<code>Building_Permits_*.json</code>)</td><td align="center">7,000 raw → 1,750 prepared <code>Number</code> records</td></tr>
<tr><td align="center">Validation &amp; summary logs</td><td align="center"><code>community_indicators.csv</code>, <code>D2_validation_summary.csv</code>, <code>D2_cleaning_integration_log.csv</code></td></tr>
</tbody></table>
</div>

Sale prices per m² across the 52 matched communities are strongly right-skewed (**skewness = 3.55**; mean **26,076.04 AED/m²** vs. median **20,618.31 AED/m²**). Because of this skew, medians and IQR are used as primary benchmarks alongside retained upper-tail luxury outliers.

## Project workflow

1. **Proposal & design (D1):** Defined stakeholders, design requirements, accessibility safeguards, and five visualization concepts.
2. **Data preparation & integration (D2):** Executed [`DD2/D2_Finall.ipynb`](DD2/D2_Finall.ipynb) to validate types, remove exact duplicates, filter `ACTUAL_AREA > 20` and positive values, standardize `KEY`, and export `community_indicators.csv` plus validation logs.
3. **Reshaping & feature engineering (D3):** Inner-joined deduplicated area names with transaction medians across 52 communities, left-joined rent and service-charge medians, median-imputed remaining nulls, and engineered `gross_yield_pct`, `sc_to_rent_pct`, `diff_from_median`, and `yield_band` (`Low`, `Medium`, `High`).
4. **Diagnostics:** Checked skewness (`3.55`) and IQR fences (`IQR = 13,283.16`, upper fence `48,930.02 AED/m²`), retaining 3 valid high-value outliers (`Island 2`, `Jumeirah Second`, and `Trade Center Second`).
5. **Dashboards & reporting:** Built and reconciled three complementary views in [`D3/DELIVRABLE3.ipynb`](D3/DELIVRABLE3.ipynb) and documented findings, trade-offs, and code in the final report and technical appendix.

## Key findings

Metrics below summarize the **52 matched communities** in the D3 analytical table and the wider market indicators reported in the dashboards.

| Metric / benchmark | Value | Notes |
|---|---:|---|
| Median sale price | **20,618.31 AED/m²** | Mean: 26,076.04 AED/m² (skewness 3.55) |
| Median annual rent | **886.36 AED/m²** | Top rates led by Zaabeel First (2,429.63 AED/m²) |
| Median gross yield | **4.78%** | Peaks in Al Qusais Industrial Fourth (12.19%) |
| Retained sale outliers | **3 areas** | Island 2, Jumeirah Second, Trade Center Second |
| Headline dashboard totals | **130,932 tx / 347,153 permits** | 2026 permit figures are partial-year |

High sale prices do not automatically produce high gross yields: luxury areas sit at the top of the price distribution, while yield leaders appear in lower-entry-price communities.

## Dashboards overview

- **Dashboard 1 (Matplotlib & Seaborn):** Static `2×3` market overview across 52 matched areas with KPI header, dashed median lines, a `yield_band` boxplot, and outlier annotations.
- **Dashboard 2 (Plotly):** Colorblind-accessible (`Okabe-Ito`) overview combining five headline KPIs with six coordinated charts, shape redundancy, and hover tooltips.
- **Dashboard 3 (Bokeh):** Interactive `3×2` dashboard exported to [`D3/Dubai_Real_Estate_Dashboard.html`](D3/Dubai_Real_Estate_Dashboard.html) with `HoverTool` inspection, formatted axes, and median benchmarks.

## Repository layout

```text
.
├── D3/
│   ├── DELIVRABLE3.ipynb                 # D3 reshaping, diagnostics & dashboard notebook
│   ├── Dubai_Real_Estate_Dashboard.html  # Exported interactive Bokeh dashboard
│   ├── prepared_area_lookup.csv
│   ├── prepared_permits.csv
│   ├── prepared_rents.csv
│   ├── prepared_service_charges.csv
│   └── prepared_transactions.csv
├── DD2/
│   ├── D2_Finall.ipynb                   # D2 cleaning, validation & left-join pipeline
│   ├── community_indicators.csv          # 299-key integrated community table
│   ├── D2_cleaning_integration_log.csv
│   ├── D2_prepared_summary_statistics.csv
│   ├── D2_validation_summary.csv
│   ├── preliminary_permits.png
│   ├── preliminary_transactions.png
│   └── ...                               # Raw JSON/CSV extracts & prepared files
├── GG3-D3,1,2 Final Report.docx
├── README.md
└── TECHNICAL_APPENDIX.docx

```

## Business use and limitations

Use community medians, `gross_yield_pct`, `sc_to_rent_pct`, and `yield_band` for initial screening, then verify unit-level fees, occupancy, financing, and exact locations before investing. Unmatched community keys (73 transaction keys and 101 service-charge keys in D2 validation), unverified service-charge temporal units, reported-only location fields, and partial-year 2026 permit coverage limit causal or unit-level claims.

## Team

| Member | Student ID / GitHub | Main contribution |
|---|---|---|
| Maryam Ali Bin Hamdah | H00535836 · [@MaryamBinHamdah](https://github.com/MaryamBinHamdah) | D1 proposal/designs (Sections 1 & 3); D2 written sections (1 & 3); D3 reshaping/merging, missing-value check, feature engineering & binning, and Dashboard 1 (Matplotlib/Seaborn) plus findings/limitations. |
| Nourah Abdulla | H00535834 · [@NourahAlghfeli](https://github.com/NourahAlghfeli) | D1 accessibility constraints (Section 2); D2 source register, data dictionary, and integration/aggregation workflow (Sections 2 & 5); D3 loading/filtering/aggregation, Executive Summary/D2 traceability, and Dashboard 2 (Plotly). |
| Amna Khalid Al Ali | H00495490 | D1 design rationale (Section 4); D2 validation, cleaning/outlier documentation, and readiness checks (Sections 4 & 6); D3 Dashboard 3 (Bokeh), findings, recommendations, and limitations. |

## AI use statement

Gemini and Copilot were used to support coding, debugging, documentation drafting, and code organization where permitted. The team reviewed and tested the AI-assisted work and checked all reported results, metrics, and project decisions before including them in the repository.

## License and attribution

The team’s original code is licensed under the [MIT License](LICENSE). Open-government datasets from Dubai Land Department (DLD), RERA, Dubai Municipality, and Dubai Data remain subject to their respective portals, licences, and reuse terms.

<div align="center">

*CDS 3543 · Dubai residential real estate visualization project*

</div>
