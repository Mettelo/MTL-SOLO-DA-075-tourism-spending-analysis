# Local build guide

Recommended route: Excel/LibreOffice or Python.

### Spreadsheet route (where suitable)
Download source; open in Excel or free LibreOffice Calc; make separate Raw, Mapping, Clean, Metrics and Checks tabs; filter the approved cohort; use named ranges/pivots or SUMIFS/COUNTIFS, calculated columns and explicit denominators. Save editable workbook to analysis/. Export CSV and PDF. For Parquet or large sources, use SQL first and import only the aggregate CSV.

### Python route
Install Python 3.11+ if needed; create virtual environment `python -m venv .venv`; activate on Windows `.venv\Scripts\activate` or macOS/Linux `source .venv/bin/activate`; `python -m pip install pandas openpyxl odfpy pyarrow matplotlib duckdb jupyter`. Use `pandas.read_excel(..., sheet_name=..., header=...)` (inspect header first) or `read_csv`, or DuckDB read_parquet. Record installed versions. Save notebook or script with relative file paths and execution order; avoid loading unnecessarily large inputs.

### SQL route
Use free DuckDB locally (CLI or Python package). Import appropriate CSV/Parquet with verified types; for XLSX/ODS export the selected table to CSV first while preserving the original. WHERE-filter scope before aggregating; use NULLIF for zero denominators. Export comparable grain to CSV. See https://duckdb.org/docs/stable/data/overview .

### Required steps
1. Extract comparable country rows and units (thousands/millions).
2. Normalize to visits and GBP.
3. Retain suppressed values null. Join spend and visits only on country/year/base, compare totals if appropriate. Compute unit costs and shares within selected cohort.
4. Rank both and compare. Avoid interpreting visits as unique people..

### Reproduce
Record exact command or workbook refresh sequence, source filenames, selected sheet/headers, environment, expected output paths and reconciled row count. A second person should be able to regenerate `outputs/market_summary.csv` without guessing.