# Download and access guide — MTL-SOLO-DA-074-food-price-pressure-analysis

Reviewed 30 December 2026. Start here **before writing any analysis or modelling code**. Use the approved dataset/edition and complete the main README's scope and deliverables; these are acquisition options, not new projects.

## Recommended approach

Choose CSV if using DuckDB/Python, XLSX for spreadsheet. Current links change after future release; use Previous versions on ONS page to get the 16 Dec 2026 edition where needed. Use CPI indices, not annual rate series or CPIH; a smaller equivalent detailed CPI workbook is acceptable only if same categories, indices, release and months are present. Inspect actual series codes and normalized monthly dates; check 12-month calculation for one category, not an entire 22 MB dataset in a browser.

## Download options

| Option | Clickable download or source | Type |
|---|---|---|
| 1 | [ONS MM23 CSV (current release)](https://www.ons.gov.uk/file?uri=%2Feconomy%2Finflationandpriceindices%2Fdatasets%2Fconsumerpriceindices%2Fcurrent%2Fmm23.csv) | File, export or API endpoint |
| 2 | [ONS MM23 XLSX (current release)](https://www.ons.gov.uk/file?uri=%2Feconomy%2Finflationandpriceindices%2Fdatasets%2Fconsumerpriceindices%2Fcurrent%2Fmm23.xlsx) | File, export or API endpoint |
| 3 | [ONS release selector and previous versions](https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceindices) | Navigation / alternative |
| 4 | [Smaller detailed CPI reference tables](https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceinflation) | File, export or API endpoint |

Use the file links rather than downloading the entire source repository. Alternatives are publisher sources or official catalogue routes for the **same data** unless the project already states a bounded fallback. They are not interchangeable editions. Do not obtain an unrelated dataset from an unverified repost. Source links/metadata were identified in the publisher listing or prior project source register; constructed ArcGIS exports and binary endpoints have not been end-to-end downloaded in this review. If a link fails, follow its publisher page, record the exact actual file and report unresolved failures. A web crawler being unable to read a binary is not proof it is unavailable in a browser.

## How to save a file (Windows, macOS, Linux)

1. Make `data/raw/` in your local project. Click a direct file link; if it opens a CSV/JSON in the browser, use Save As (not Save Webpage HTML). On GitHub file view use Download raw file; on Hugging Face use a /resolve/ link instead of the preview.
2. If the browser is unreliable, use terminal in repository root. Example (replace URL and extension with the required file; on Windows use curl.exe):

```sh
curl -L --fail --retry 3 -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"
```

For a partial **large** transfer, when server supports byte ranges, use the same URL and destination with `curl -L --fail --retry 3 -C - -o "data/raw/source-file.ext" "PASTE_EXACT_FILE_URL_HERE"`. If the server declines Range, retry from scratch; do not append mismatched editions. Check disk space before downloading or unzipping. Streaming/chunking is not a guarantee of reduced network traffic.
3. Confirm the file is not a login page or error HTML. A ZIP should open in an archive utility, ODS/XLSX in Calc/Excel, Parquet with DuckDB/pandas, CSV/JSON with a preview/parser. Record filename, observed size, acquisition date, source revision, hash and actual fields in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
4. Complete the **data readiness gate**: open at least five records or source cells; document grain, actual fields and units, scope, duplicate/missing/suppression checks and counts after filtering. If lookup or join needed, prove the actual key and compare row counts. Do not proceed or hand in a blank dashboard if required data cannot be acquired; inform the reviewer with URL/error and use only a documented equivalent alternative.

## Rights and access

Use [data guidance](README.md) and [source register](SOURCE_REGISTER.md) for licence/attribution. Keep raw source files in local working storage unless redistribution is permitted and approved. The acquisition guide is not a blanket licence or a promise every server is always online. Existing locally bundled archives should be checked against upstream licence and file contents before use. Do not claim a dataset was downloaded or validated until evidence exists.
