# Household Food Price Pressure Analysis

**MTL-SOLO-DA-074 · Mettelo Solo Project · Data Analytics · Beginner–Intermediate · 7–10 days (15–25 hours) · One participant**

## 1. What you are building

An advice service wants to understand which staple food categories have become more expensive over the last year, but raw index values are not directly comparable as prices.

**Decision owner:** Consumer research analyst at a household-support charity at a fictional organisation.

**Commissioned decision:** Which food categories show the largest twelve-month index increases and warrant targeted budgeting information?

This is a simulated professional engagement using public data, not a real client commission. No paid tools, AI model or team is required. You are responsible for analysis, validation and recommendations; no production deployment.

## 2. Start here: get the data

**Download first:** [Data download and access guide](data/DOWNLOAD_GUIDE.md) — direct file links, alternate publisher routes, exact file choices, large-file handling and first data check.

- [ONS MM23 CSV (current release)](https://www.ons.gov.uk/file?uri=%2Feconomy%2Finflationandpriceindices%2Fdatasets%2Fconsumerpriceindices%2Fcurrent%2Fmm23.csv)
- [ONS MM23 XLSX (current release)](https://www.ons.gov.uk/file?uri=%2Feconomy%2Finflationandpriceindices%2Fdatasets%2Fconsumerpriceindices%2Fcurrent%2Fmm23.xlsx)



**Official dataset:** [ONS Consumer price inflation time series (MM23)](https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceindices)

Download 16 December 2026 edition CSV/XLSX (or previous edition via versions if updated). Use CPI index series for food groups and overall food; consult https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceinflation for definitions.

**Required scope:** Jan 2024–Nov 2026 or latest common month through Nov 2026; CPI only; six nonoverlapping food groups (bread/cereals, meat, fish, milk/cheese/eggs, fruit, vegetables using actual series titles) plus overall food.

**Fields to locate:** series identifier/CDID; title; monthly period; CPI index; common index reference; series units. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

**Licence and attribution:** ONS Crown copyright / OGL 3.0; cite series identifiers, release and transformations. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

Read [data guidance](data/README.md) and [Getting started](project/GETTING_STARTED.md). Raw files are not included in this master repository.

## 3. Questions your work must answer

1. Which groups have the highest annual inflation in the latest common month?
2. Which show sustained increases?
3. Which differ from the overall food benchmark?

## 4. How to complete it

1. Choose series by exact CPI index titles (not CPIH, RPI or annual rates).
2. Keep monthly observations only. Normalize dates and numeric values, require exactly 12-month lag, not row offset if gaps. Compute rates using same series.
3. Distinguish slowing inflation from falling prices. Compare latest common month, chart annual rate trend..

**First checkpoint:** A populated source manifest, a small filtered preview with field mapping and a manually calculated metric from the approved data. Tools: Excel/LibreOffice or Python. See [local setup](project/LOCAL_BUILD_GUIDE.md).

## 5. What you must submit

| ID | Artifact | Required evidence |
|---|---|---|
| D1 | `data/metadata/SOURCE_MANIFEST.md`, `docs/01-discovery/requirements.md` | Exact files, source dates, scope, unit, cohort inclusion/exclusion, field mapping, licence, business question and stakeholder. |
| D2 | `analysis/analysis.sql`, `analysis/analysis.ipynb` or `analysis/analysis.xlsx` | Editable, repeatable preparation and calculation; retain raw data unmodified; document excluded and missing records. |
| D3 | `outputs/food_inflation.csv`, `outputs/data_quality.csv`, `outputs/report.pdf` or editable report | Summary columns: series_id,category,month,index_value,prior_year_index,annual_pct,overall_food_pct,gap_pp. Quality table: check, input count, retained count, excluded/missing count, reason, unit. Trend lines for six categories and a latest-month gap bar chart; include overall food benchmark. |
| D4 | `docs/03-validation/test_results.csv` | All 6 scenario-specific tests recorded with actual/expected, evidence and disposition. At least five traceable source spot checks; resolve material failures or explicitly block affected conclusions. |
| D5 | `docs/04-handover/recommendation.md` | Three categories for additional household information, with observed rate and period; do not treat index as pounds, personal inflation or contribution to total inflation without weights. Each recommendation links to a figure/table, scope, proposed next step, owner and measure to evaluate. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Exact commit/tag, artifact links, reproduction instructions, limitations, assistance disclosure. |

## 6. How you know you have finished

- 12-month inflation (%) = (index_t/index_t-12 −1)×100
- month-on-month (%) = (index_t/index_t-1 −1)×100
- gap (pp) from overall food inflation

- Unique series-month.
- positive indices.
- no mixed measures.
- exact lag dates.
- five calculations checked by hand.
- no multiplying rates by arbitrary weights..

**Example (invented solely to demonstrate calculation):** Illustrative: index 120 vs 100 twelve months earlier gives 20% inflation; not a £20 price increase.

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

Create a personal delivery repository named `MTL-SOLO-DA-074-<your-handle>` or the assigned Mettelo repository. Follow the [contribution standard](CONTRIBUTIONS.md). Invite the designated reviewer if required; do not publish restricted materials. Tag your reviewed commit `v1.0-mettelo-submission` and submit the URL. Do not submit work to this master challenge repository.

---
**Mettelo — Built for What's Next**
