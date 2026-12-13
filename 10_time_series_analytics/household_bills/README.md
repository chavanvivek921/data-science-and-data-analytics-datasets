# Personalized Home Electricity price forecasting

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/open-access/personalized-home-electricity-price-forecasting) · [10.21227/349d-fz92](https://doi.org/10.21227/349d-fz92) · [Download instructions and references](source.md)

**Time series** · Beginner · XLSX

Monthly electricity bills in Pakistani rupees span two groups. Check dates and unique identifiers before combining the two sheets.

| File coverage | Features or structure |
| --- | --- |
| 70 billing rows | 14 columns |

Sheet1 contains 40 rows of bills and Sheet2 contains 30. Each has 13 numeric monthly amounts and an account-like identifier. The source instructions describe 39 rows for Sheet1. Treat the workbook as private.

## Public practice table

[monthly_bills.csv](data/monthly_bills.csv) · 26 rows · Derived from the [credited source](source.md) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Each row summarizes one worksheet and month. We read columns B through N in calendar order from the two worksheets, omitting account identifiers. The count covers billing rows. Total, mean and median are in Pakistani rupees. Means are rounded to two decimals.

Plot the median by month for each cohort. Compare the two lines only where their dates overlap.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Household | key |
| Month | period |
| Bill | PKR amount |

## Practice project

**How stable are bills across adjacent months?**

Track median bill and median absolute monthly change.

- **Python** — Reshape the sheets to a long table and flag duplicated household-month pairs.
- **SQL** — Calculate monthly differences with LAG within each household and sheet.
- **Power BI** — Monthly bill trends with cohort filters. Include the observation count and active filters.

## License and access

Open access · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Only the derived table is included here. Keep the original private. [Review provenance and usage conditions](source.md).
