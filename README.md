# International Tourism Spending Analysis

**MTL-SOLO-DA-075 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

A tourism promotion team must prioritise three overseas source markets and wishes to distinguish large visitor volumes from high spending per visit.

**Decision owner:** Destination marketing manager at a fictional organisation.

**Commissioned decision:** Which three overseas residence markets merit further promotion research, considering visit volume and spending per visit?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [2025 inbound visits and spend workbook (168.6 KB)](https://www.ons.gov.uk/file?uri=%2Fpeoplepopulationandcommunity%2Fleisureandtourism%2Fdatasets%2Festimatesofoverseasresidentsvisitsandspendingintheuk%2F2025%2Festimatesofoverseasresidentsvisitsandspending2025.xlsx)
- [ONS edition selector](https://www.ons.gov.uk/peoplepopulationandcommunity/leisureandtourism/datasets/estimatesofoverseasresidentsvisitsandspendingintheuk)



**Official dataset:** [ONS Estimates of overseas residents’ visits and spending](https://www.ons.gov.uk/peoplepopulationandcommunity/leisureandtourism/datasets/estimatesofoverseasresidentsvisitsandspendingintheuk)

Download 2025 annual edition (16 Oct 2026) XLSX; use published visits, spend and nights by country/area of residence where present. Use definitions and quality notes linked from the dataset.

**Required scope:** 2025 UK inbound visits by country of residence, choose 10 explicitly named countries with matched visits and spend, exclude totals/areas. Use purpose only if same denominator/table coverage.

**Fields to locate:** country of residence; period; visits; spending; nights (if matching); publication units; estimate flags. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** ONS Crown copyright / OGL 3.0; cite edition and tables; no claim of ONS endorsement. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which markets rank highest for total spend and spend per visit?
2. Which rankings diverge?
3. Which three warrant promotion research rather than a direct budget commitment?

## 4. How to complete it

1. Extract comparable country rows and units (thousands/millions).
2. Normalize to visits and GBP.
3. Retain suppressed values null. Join spend and visits only on country/year/base, compare totals if appropriate. Compute unit costs and shares within selected cohort.
4. Rank both and compare. Avoid interpreting visits as unique people..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/market_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: country,year,visits,spend_gbp,spend_per_visit_gbp,selected_spend_share_pct,nights_per_visit. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Two rankings or scatter plot of visits vs spend per visit with readable labels; show unit conventions. |
| D4 | `docs/03-validation/test_results.csv` | All 6 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three market research priorities, factor supporting each, seasonality/uncertainty caveat and proposed pilot evidence; no inference of campaign ROI or profit. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- spend per visit = total spend (£) / visits
- visit count
- spend share within selected countries
- average nights per visit if matching

- Units verified and converted.
- joins one-to-one.
- positive denominator.
- cohort shares sum to 100% within rounding.
- check five workbook cells.
- omit unreliable estimates..

**Example (invented solely to demonstrate calculation):** Illustrative: £12 million / 60,000 visits = £200 per visit.

Success means transparent, reproducible evidence, not a predetermined finding or achieved operational benefit. If a metric is unsupported, explain why and use the bounded fallback in the brief rather than fabricate results.

## 7. Detailed project pack

| Stage | Documents |
|---|---|
| Start | [Getting started](project/GETTING_STARTED.md) · [Business case](project/BUSINESS_CONTEXT.md) · [Project brief](project/PROJECT_BRIEF.md) |
| Data | [Data guide](data/README.md) · [Source register](data/SOURCE_REGISTER.md) · [Manifest](data/metadata/SOURCE_MANIFEST.md) |
| Build | [Build guide](project/LOCAL_BUILD_GUIDE.md) · [Deliverables](project/DELIVERABLES.md) · [Repository structure](project/REPOSITORY_STRUCTURE.md) |
| Review | [Acceptance criteria](project/ACCEPTANCE_CRITERIA.md) · [Success metrics](project/SUCCESS_METRICS.md) · [Rubric](project/ASSESSMENT_RUBRIC.md) · [Traceability](project/REQUIREMENTS_TRACEABILITY.md) |
| Submit | [Submission guide](submission/SUBMISSION_GUIDE.md) · [Final template](submission/FINAL_SUBMISSION.md) |

## 8. Submit your own work

Create a personal delivery repository named `MTL-SOLO-DA-075-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
