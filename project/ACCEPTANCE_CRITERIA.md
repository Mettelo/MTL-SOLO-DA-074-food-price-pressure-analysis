# Acceptance criteria

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | Unique series-month | Record actual value, expected condition and evidence; pass/fail/blocked |
| T2 | positive indices | Record actual value, expected condition and evidence; pass/fail/blocked |
| T3 | no mixed measures | Record actual value, expected condition and evidence; pass/fail/blocked |
| T4 | exact lag dates | Record actual value, expected condition and evidence; pass/fail/blocked |
| T5 | five calculations checked by hand | Record actual value, expected condition and evidence; pass/fail/blocked |
| T6 | no multiplying rates by arbitrary weights. | Record actual value, expected condition and evidence; pass/fail/blocked |

| Gate | Pass condition |
|---|---|
| A1 | Approved public source edition and licence notice recorded; real data, no fabricated rows. |
| A2 | Exact cohort and field mappings documented; analysis reruns from original data and yields the same summary. |
| A3 | Required summary CSV includes `series_id,category,month,index_value,prior_year_index,annual_pct,overall_food_pct,gap_pp` (unsupported optional values null with reason). |
| A4 | Trend lines for six categories and a latest-month gap bar chart; include overall food benchmark. Report figures agree with summary; charts label scope, periods and measures. |
| A5 | Three categories for additional household information, with observed rate and period; do not treat index as pounds, personal inflation or contribution to total inflation without weights. |
| A6 | Final submission and contribution disclosure complete; no raw or personal data published without permission. |

Failed material gates prevent sign-off. Blocked tests must state why; revise or constrain conclusion accordingly. Do not mark tests as passed in advance.