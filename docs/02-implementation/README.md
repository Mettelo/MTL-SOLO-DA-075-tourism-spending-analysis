# Implementation notes

Record actual source mapping, transformations and calculations in implementation.md.

1. Extract comparable country rows and units (thousands/millions).
2. Normalize to visits and GBP.
3. Retain suppressed values null. Join spend and visits only on country/year/base, compare totals if appropriate. Compute unit costs and shares within selected cohort.
4. Rank both and compare. Avoid interpreting visits as unique people..

Paste reproducible commands/formulas, input/output counts, exclusions and metric units. Link the runnable analysis.