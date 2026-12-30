# Project brief — MTL-SOLO-DA-075

## Objective
Which three overseas residence markets merit further promotion research, considering visit volume and spending per visit?

## Scope and data
**Official dataset:** [ONS Estimates of overseas residents’ visits and spending](https://www.ons.gov.uk/peoplepopulationandcommunity/leisureandtourism/datasets/estimatesofoverseasresidentsvisitsandspendingintheuk)

Download 2025 annual edition (16 Oct 2026) XLSX; use published visits, spend and nights by country/area of residence where present. Use definitions and quality notes linked from the dataset.

**Required scope:** 2025 UK inbound visits by country of residence, choose 10 explicitly named countries with matched visits and spend, exclude totals/areas. Use purpose only if same denominator/table coverage.

**Fields to locate:** country of residence; period; visits; spending; nights (if matching); publication units; estimate flags. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which markets rank highest for total spend and spend per visit?
2. Which rankings diverge?
3. Which three warrant promotion research rather than a direct budget commitment?

## Required output grain
`market_summary.csv`: country,year,visits,spend_gbp,spend_per_visit_gbp,selected_spend_share_pct,nights_per_visit. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Extract comparable country rows and units (thousands/millions).
2. Normalize to visits and GBP.
3. Retain suppressed values null. Join spend and visits only on country/year/base, compare totals if appropriate. Compute unit costs and shares within selected cohort.
4. Rank both and compare. Avoid interpreting visits as unique people..

## Metrics
- spend per visit = total spend (£) / visits
- visit count
- spend share within selected countries
- average nights per visit if matching

## Required visualisations and decision
Two rankings or scatter plot of visits vs spend per visit with readable labels; show unit conventions.

Three market research priorities, factor supporting each, seasonality/uncertainty caveat and proposed pilot evidence; no inference of campaign ROI or profit.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. 2025 UK inbound visits by country of residence, choose 10 explicitly named countries with matched visits and spend, exclude totals/areas. Use purpose only if same denominator/table coverage.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).