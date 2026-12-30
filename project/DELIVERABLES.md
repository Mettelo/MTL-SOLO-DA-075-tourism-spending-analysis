# Deliverables — International Tourism Spending Analysis

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/market_summary.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: country,year,visits,spend_gbp,spend_per_visit_gbp,selected_spend_share_pct,nights_per_visit. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Two rankings or scatter plot of visits vs spend per visit with readable labels; show unit conventions. |
| D4 | `docs/03-validation/test_results.csv` | All 6 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three market research priorities, factor supporting each, seasonality/uncertainty caveat and proposed pilot evidence; no inference of campaign ROI or profit. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## Required content of decision pack
One-page executive summary (decision, key evidence, scope); 2–4 labelled charts with units and source; table of priority actions (group, actual result, comparison, owner, next step, measurement and limitation); methods/quality appendix. An editable workbook/script/notebook and exported CSV are required; screenshots alone do not count. Make the number of recommendations match supported evidence, not a quota achieved by inventing findings.

## Evidence standard
- spend per visit = total spend (£) / visits
- visit count
- spend share within selected countries
- average nights per visit if matching

Every number in the report must be traceable to the summary table. Reviewer must be able to locate the original source cell/row and reproduce the formula. Keep raw files local.