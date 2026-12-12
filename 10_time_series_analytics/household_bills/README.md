# Personalized Home Electricity price forecasting

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/open-access/personalized-home-electricity-price-forecasting) · [10.21227/349d-fz92](https://doi.org/10.21227/349d-fz92) · [Download instructions and references](source.md)

**Time series** · Beginner · XLSX

Monthly electricity bills in Pakistani rupees span two groups. The abstract reports 70 users but the sheet descriptions list 39 and 30. Verify household identities and dates before combining.

| Source-reported coverage | Features or structure |
| --- | --- |
| Two sheets, user count disputed | Unverified |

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

Open access · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Check the workbook for household identifiers and any additional notices before public release. [Review provenance and usage conditions](source.md).
