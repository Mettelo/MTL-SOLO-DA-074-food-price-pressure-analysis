# Implementation notes

Record actual source mapping, transformations and calculations in implementation.md.

1. Choose series by exact CPI index titles (not CPIH, RPI or annual rates).
2. Keep monthly observations only. Normalize dates and numeric values, require exactly 12-month lag, not row offset if gaps. Compute rates using same series.
3. Distinguish slowing inflation from falling prices. Compare latest common month, chart annual rate trend..

Paste reproducible commands/formulas, input/output counts, exclusions and metric units. Link the runnable analysis.