# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [ONS Estimates of overseas residents’ visits and spending](https://www.ons.gov.uk/peoplepopulationandcommunity/leisureandtourism/datasets/estimatesofoverseasresidentsvisitsandspendingintheuk)

Download 2025 annual edition (16 Oct 2026) XLSX; use published visits, spend and nights by country/area of residence where present. Use definitions and quality notes linked from the dataset.

**Required scope:** 2025 UK inbound visits by country of residence, choose 10 explicitly named countries with matched visits and spend, exclude totals/areas. Use purpose only if same denominator/table coverage.

**Fields to locate:** country of residence; period; visits; spending; nights (if matching); publication units; estimate flags. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for country of residence; period; visits; spending; nights (if matching); publication units; estimate flags. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Extract comparable country rows and units (thousands/millions).
2. Normalize to visits and GBP.
3. Retain suppressed values null. Join spend and visits only on country/year/base, compare totals if appropriate. Compute unit costs and shares within selected cohort.
4. Rank both and compare. Avoid interpreting visits as unique people..

Pause and calculate one metric manually before charting. Illustrative: £12 million / 60,000 visits = £200 per visit. Work from the actual data rather than the example.

## Day 6: build the charts
Two rankings or scatter plot of visits vs spend per visit with readable labels; show unit conventions. Export the table to `outputs/market_summary.csv` with columns country,year,visits,spend_gbp,spend_per_visit_gbp,selected_spend_share_pct,nights_per_visit. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Units verified and converted.
2. joins one-to-one.
3. positive denominator.
4. cohort shares sum to 100% within rounding.
5. check five workbook cells.
6. omit unreliable estimates..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three market research priorities, factor supporting each, seasonality/uncertainty caveat and proposed pilot evidence; no inference of campaign ROI or profit.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).