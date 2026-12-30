# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Units verified and converted | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | joins one-to-one | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | positive denominator | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | cohort shares sum to 100% within rounding | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | check five workbook cells | Record actual value, expected condition and evidence; pass/fail/blocked |
| T6 | omit unreliable estimates. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `country,year,visits,spend_gbp,spend_per_visit_gbp,selected_spend_share_pct,nights_per_visit` (unsupported optional values null with reason). |
| A4 | Two rankings or scatter plot of visits vs spend per visit with readable labels; show unit conventions. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three market research priorities, factor supporting each, seasonality/uncertainty caveat and proposed pilot evidence; no inference of campaign ROI or profit. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.