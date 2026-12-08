# EDA Summary

## Data Source

- File: `data/online_retail_II.csv`
- Size: 1,067,371 rows and 8 columns
- Date range: 2009-12-01 07:45:00 to 2011-12-09 12:50:00
- Invalid invoice dates after conversion: 0

## Local Ingestion Check

- Created `data/sample/online_retail_II_sample_1000.csv` from the first 1,000 source rows.
- Loaded the sample into an in-memory SQLite table named `retail_raw`; all 1,000 rows were loaded.
- SQLite column types: `TEXT` for Invoice, StockCode, Description, InvoiceDate, Customer ID, and Country; `INTEGER` for Quantity; `REAL` for Price.
- This check confirms local CSV loading, row count, and inferred SQLite schema. It does not cover checksum-based reload behavior or Snowflake ingestion.

## Data Quality Findings

| Check | Result |
|---|---:|
| Missing Description | 4,382 rows |
| Missing Customer ID | 243,007 rows |
| Invoices starting with `C` | 19,494 rows; 8,292 distinct invoices |
| Negative Quantity | 22,950 rows; 3,457 rows have an Invoice not starting with `C` |
| Price equal to zero | 6,202 rows |
| Negative Price | 5 rows; all have an Invoice starting with `A` |
| Invoices starting with `A` | 6 rows, described as `Adjust bad debt` |
| Exact duplicate rows | 34,335 repeated rows, excluding each first occurrence |
| Country is `Unspecified` | 756 rows |

## StockCode Findings

- There are 5,305 distinct StockCodes; 1,232 have multiple Descriptions.
- There are 173 groups of StockCodes that differ only by letter case.
- There are 1,480 StockCodes with a numeric part followed by a letter suffix; 421 numeric bases have multiple suffix variants.
- The following service or special StockCodes were checked:

| StockCode | Row count |
|---|---:|
| POST | 2,122 |
| D | 177 |
| M | 1,421 |
| BANK CHARGES | 102 |
| TEST001 | 15 |
| DOT | 1,446 |
| AMAZONFEE | 43 |
| ADJUST | 67 |

## Customer ID Findings

- Pandas reads the column as `float64`.
- There are 824,364 non-missing values and 5,942 distinct Customer IDs.
- No Customer IDs have a fractional part; sample values are displayed as `13085.0`.
