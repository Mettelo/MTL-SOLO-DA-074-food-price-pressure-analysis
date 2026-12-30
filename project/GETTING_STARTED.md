# Getting started — guided walkthrough

## Day 1: establish your workspace and decision
Read the [business case](BUSINESS_CONTEXT.md) and [brief](PROJECT_BRIEF.md). Create a delivery repository and clone it using GitHub Desktop or `git clone <your-delivery-repo-url>`. Copy the master templates without overwriting your existing work. Write one sentence answering what decision your analyst will support.

**Official dataset:** [ONS Consumer price inflation time series (MM23)](https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceindices)

Download 16 December 2026 edition CSV/XLSX (or previous edition via versions if updated). Use CPI index series for food groups and overall food; consult https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceinflation for definitions.

**Required scope:** Jan 2024–Nov 2026 or latest common month through Nov 2026; CPI only; six nonoverlapping food groups (bread/cereals, meat, fish, milk/cheese/eggs, fruit, vegetables using actual series titles) plus overall food.

**Fields to locate:** series identifier/CDID; title; monthly period; CPI index; common index reference; series units. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

Save the files locally in `data/raw/`. Open a small preview first; do not try to load a huge file into a spreadsheet. Record filename, URL, release, date acquired, original column headings, unit, and licence in [source manifest](../data/metadata/SOURCE_MANIFEST.md). If a source is revised, select the specified edition or document the replacement and compare scope before continuing.

## Days 2–3: profile and prepare
Use Excel/LibreOffice or Python. Read publisher notes, inspect rows, identify header/footer and total rows (for published tables), create a field mapping for series identifier/CDID; title; monthly period; CPI index; common index reference; series units. Record the row grain and choose exactly the stated cohort. Keep the raw source unchanged and separate from your cleaned working table. Create a quality table with original, eligible, excluded and missing counts; for published tables count source cells/rows, not respondents.

## Days 4–5: compute your metrics
1. Choose series by exact CPI index titles (not CPIH, RPI or annual rates).
2. Keep monthly observations only. Normalize dates and numeric values, require exactly 12-month lag, not row offset if gaps. Compute rates using same series.
3. Distinguish slowing inflation from falling prices. Compare latest common month, chart annual rate trend..

Pause and calculate one metric manually before charting. Illustrative: index 120 vs 100 twelve months earlier gives 20% inflation; not a £20 price increase. Work from the actual data rather than the example.

## Day 6: build the charts
Trend lines for six categories and a latest-month gap bar chart; include overall food benchmark. Export the table to `outputs/food_inflation.csv` with columns series_id,category,month,index_value,prior_year_index,annual_pct,overall_food_pct,gap_pp. Provide titles, units, dates, denominator and labels; avoid visual ranking of suppressed/unsupported cells. A dashboard is optional; a clearly labelled editable analytical report is sufficient.

## Day 7: validate
1. Unique series-month.
2. positive indices.
3. no mixed measures.
4. exact lag dates.
5. five calculations checked by hand.
6. no multiplying rates by arbitrary weights..

Complete [validation log](../docs/03-validation/test_results.csv) with actual and expected results. Re-run your calculations starting from the acquired files. If a required source is blocked, preserve the error and notify the reviewer rather than switching datasets without agreement.

## Days 8–10: communicate and submit
Three categories for additional household information, with observed rate and period; do not treat index as pounds, personal inflation or contribution to total inflation without weights.

For each finding state measure, period, comparison, source row/table, caveat and next step. Finish the [submission template](../submission/FINAL_SUBMISSION.md) and tag your final work. Ask a reviewer to reproduce one result from the instructions.

## Troubleshooting
- Blank or suppressed values are not zero: leave null and report exclusions.
- If a workbook has merged headings, inspect the table notes, then select the actual header row; do not import summary totals as detail.
- If totals disagree, check dimensions, duplicate keys, units, missingness and publisher rounding before presenting a result.
- If required denominators are unavailable, use the bounded fallback in the brief, and describe conclusions that are not supported.
- For Excel alternatives use [LibreOffice Calc](https://www.libreoffice.org/discover/calc/); for Python use [pandas IO](https://pandas.pydata.org/docs/user_guide/io.html), for SQL see [DuckDB import](https://duckdb.org/docs/stable/data/overview).