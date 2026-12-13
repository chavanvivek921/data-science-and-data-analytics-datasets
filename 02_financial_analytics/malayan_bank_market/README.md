# Integrated Financial Dataset for Malayan Banking Berhad Stock Prediction

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/integrated-financial-dataset-malayan-banking-berhad-stock-prediction) · [10.21227/yq4t-mn93](https://doi.org/10.21227/yq4t-mn93) · [Download instructions and references](source.md)

**Finance** · Advanced · CSV

Daily Malayan Banking Berhad market observations are aligned with Malaysian macroeconomic series. Check release dates before treating indicators as available to a forecast.

| File coverage | Features or structure |
| --- | --- |
| 7,336 rows | 11 columns |

Use Date as the time axis and verify trading-day alignment.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| date | day |
| Adjusted Close | price |
| Volume | count |
| GDP | constant MYR |
| Inflation Rate | percent |
| OPR | rate |

## Practice project

**How does realized volatility vary across interest-rate periods?**

Track rolling return volatility and peak-to-trough drawdown.

- **Python** — Backtest with chronological splits and delay indicators to their publication dates.
- **SQL** — Use a running maximum of adjusted close to compute drawdown.
- **Power BI** — Price and drawdown timeline with rate changes. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
