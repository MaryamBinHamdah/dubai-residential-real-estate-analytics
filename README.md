# Dubai Residential Real Estate & Building Permits (Deliverable 3 Package)

## Overview
This submission package covers our Deliverable 3 (CDS 3543, Week 14) analysis of Dubai's residential real estate market (Jan–Sep 2026) and building permit series, bringing together data manipulation, skewness/IQR diagnostics, and three visual views:
- **Dashboard 1:** Static 2x3 overview built with Matplotlib and Seaborn across 52 matched communities.
- **Dashboard 2:** Colorblind-accessible (Okabe-Ito) interactive Plotly overview featuring headline KPIs (`130,932` transactions and `347,153` permits) and six coordinated charts.
- **Dashboard 3:** Interactive 3x2 Bokeh dashboard with hover tooltips, median benchmarks, and cross-metric comparisons.

## Team Members & Contributions
- **Nourah Abdulla:** Data loading, data filtering, community-level `groupby` aggregation, Dashboard 2 (Plotly) development and visual refinement, and Executive Summary / Deliverable 2 summary and traceability contributions.
- **Amna Khalid Al Ali:** Dashboard 3 (Bokeh) development and refinement, plus Deliverable 3 findings and recommendations alignment.
- **Maryam Ali:** Analytical reshaping, merging, missing-value imputation, feature engineering and yield binning, diagnostic checks, and Dashboard 1 / technical appendix documentation.

## Folder & File Structure
- `README.md` — Quick-start guide, setup steps, run order, and scope notes.
- `Deliverable_3_Final_Report.docx` — Consolidated final report.
- `TECHNICAL_APPENDIX_FIXED.docx` — Source register, data dictionary, full Python code, reproducibility guide, and sanitized dataset sample.
- `data/` — Raw/prepared input files (`prepared_transactions.csv`, `prepared_rents.csv`, `prepared_service_charges.csv`, `prepared_permits.csv`, `prepared_area_lookup.csv`), processed outputs, and sanitized sample data.
- `scripts/` — End-to-end Python preparation, diagnostics, and dashboard generation code.
- `outputs/` — Generated charts and interactive HTML dashboards.

## Environment Setup
Requires **Python 3.10+** and `pandas`, `numpy`, `matplotlib`, `seaborn`, `plotly`, and `bokeh`.

python -m venv .venv
    source .venv/bin/activate        # Linux / macOS
    # .venv\Scripts\activate       # Windows PowerShell
    pip install pandas numpy matplotlib seaborn plotly bokeh

## How to Run the Workflow
1. Place the prepared CSV files in the working or `data/` directory and run `prepare_analytical_data()` to filter invalid/tiny records (`ACTUAL_AREA > 20` and positive values), aggregate medians by `KEY`, impute missing medians, and engineer `gross_yield_pct`, `sc_to_rent_pct`, `diff_from_median`, and `yield_band` (`Low`, `Medium`, `High`) across 52 matched communities.
2. Run `run_diagnostics(df)` to check medians, means, skewness (`3.55` on sale price/m²), and IQR fences while retaining valid luxury outlier areas (`Island 2`, `Jumeirah Second`, and `Trade Center Second`).
3. Run `build_dashboard_1()`, `build_dashboard_2_plotly()`, and `build_dashboard_3_bokeh()` to generate the dashboards and reconcile headline metrics (`130,932` transactions and `347,153` permits).

## Key Scope & Interpretation Notes
- **Medians & IQR Over Averages:** Sale prices per m² are right-skewed (`3.55`), so medians and IQR are used as primary benchmarks while keeping real luxury outliers rather than dropping them.
- **Community Level vs. Net Returns:** Results reflect community-level aggregations (`KEY`) and gross yield / service-charge indicators—they do not represent exact individual unit performance or full net ownership costs after maintenance, vacancy, and financing.
- **Partial-Year Permit Data:** Treat 2026 building permit figures as partial-year data up to November 2026.