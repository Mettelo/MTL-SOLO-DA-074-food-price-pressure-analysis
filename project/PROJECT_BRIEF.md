# Project brief — MTL-SOLO-DA-074

## Objective
Which food categories show the largest twelve-month index increases and warrant targeted budgeting information?

## Scope and data
**Official dataset:** [ONS Consumer price inflation time series (MM23)](https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceindices)

Download 16 December 2026 edition CSV/XLSX (or previous edition via versions if updated). Use CPI index series for food groups and overall food; consult https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceinflation for definitions.

**Required scope:** Jan 2024–Nov 2026 or latest common month through Nov 2026; CPI only; six nonoverlapping food groups (bread/cereals, meat, fish, milk/cheese/eggs, fruit, vegetables using actual series titles) plus overall food.

**Fields to locate:** series identifier/CDID; title; monthly period; CPI index; common index reference; series units. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Business questions
1. Which groups have the highest annual inflation in the latest common month?
2. Which show sustained increases?
3. Which differ from the overall food benchmark?

## Required output grain
`food_inflation.csv`: series_id,category,month,index_value,prior_year_index,annual_pct,overall_food_pct,gap_pp. Use one row per explicitly defined comparison group/period; add source sheet or record reference where needed. Include missingness and count reconciliation in a separate quality output.

## Analytical workflow
1. Choose series by exact CPI index titles (not CPIH, RPI or annual rates).
2. Keep monthly observations only. Normalize dates and numeric values, require exactly 12-month lag, not row offset if gaps. Compute rates using same series.
3. Distinguish slowing inflation from falling prices. Compare latest common month, chart annual rate trend..

## Metrics
- 12-month inflation (%) = (index_t/index_t-12 −1)×100
- month-on-month (%) = (index_t/index_t-1 −1)×100
- gap (pp) from overall food inflation

## Required visualisations and decision
Trend lines for six categories and a latest-month gap bar chart; include overall food benchmark.

Three categories for additional household information, with observed rate and period; do not treat index as pounds, personal inflation or contribution to total inflation without weights.

## Out of scope
Production deployment, predictive modelling, collecting personal records, expanding to additional years without a documented need, or claiming causation. Jan 2024–Nov 2026 or latest common month through Nov 2026; CPI only; six nonoverlapping food groups (bread/cereals, meat, fish, milk/cheese/eggs, fruit, vegetables using actual series titles) plus overall food.

See [deliverables](DELIVERABLES.md) and [acceptance](ACCEPTANCE_CRITERIA.md).