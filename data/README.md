# Data acquisition and preparation

**Start with [Download and access guide](DOWNLOAD_GUIDE.md).** It contains direct/alternative source links and the data readiness gate.


**Official dataset:** [ONS Consumer price inflation time series (MM23)](https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceindices)

Download 16 December 2026 edition CSV/XLSX (or previous edition via versions if updated). Use CPI index series for food groups and overall food; consult https://www.ons.gov.uk/economy/inflationandpriceindices/datasets/consumerpriceinflation for definitions.

**Required scope:** Jan 2024–Nov 2026 or latest common month through Nov 2026; CPI only; six nonoverlapping food groups (bread/cereals, meat, fish, milk/cheese/eggs, fruit, vegetables using actual series titles) plus overall food.

**Fields to locate:** series identifier/CDID; title; monthly period; CPI index; common index reference; series units. These are semantic labels unless literal column names are given; record the actual headings and source sheet in the manifest.

## Steps
1. Open publisher landing page, select the specified file and edition using its title; download locally.
2. Confirm the licence notice and read the publisher notes. Place only local unmodified files in raw/.
3. Fill [source manifest](metadata/SOURCE_MANIFEST.md) with source URL, edition, exact filename, sheet/table, actual field mapping, size, hash, acquisition date and licence.
4. Open preview; document grain, types, missingness, exclusions and units. Follow the approved scope and keep quality counts.
5. Save cleaned data locally in processed/; export summary and quality evidence to outputs/. Do not guess missing fields or substitute an unrelated dataset.

## Data governance
ONS Crown copyright / OGL 3.0; cite series identifiers, release and transformations. Do not commit downloaded raw data unless Mettelo has separately verified the file-level licence and permission. No personal data, scraping behind access controls or claimed client endorsement.

## Key validation
- Unique series-month
- positive indices
- no mixed measures
- exact lag dates
- five calculations checked by hand
- no multiplying rates by arbitrary weights.