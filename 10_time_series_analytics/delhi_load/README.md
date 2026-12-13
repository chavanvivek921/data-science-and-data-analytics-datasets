# Multi-Year Hourly Electricity Demand and Weather Dataset for Probabilistic Load Forecasting and Energy Management in Delhi India

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/multi-year-hourly-electricity-demand-and-weather-dataset-probabilistic-load-forecasting) · [10.21227/wrt1-g704](https://doi.org/10.21227/wrt1-g704) · [Download instructions and references](source.md)

**Time series** · Advanced · CSV

Delhi load and weather observations span January 2018 to March 2025. Demand forecasting requires weather information available at prediction time.

| File coverage | Features or structure |
| --- | --- |
| 60,593 rows | 10 columns |

Use datetime for the hourly index and load as the measured response.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Timestamp | hour |
| Electricity load | number |
| Air temperature | number |
| Humidity | number |
| Wind speed | number |

## Practice project

**When does a weekly baseline miss peak demand?**

Track peak load and mean absolute forecast error.

- **Python** — Audit timestamp gaps and compare 24-hour and 168-hour lag forecasts on a rolling holdout.
- **SQL** — Join each observation to the same hour seven days earlier using timestamps.
- **Power BI** — Hourly demand heatmap and peak forecast errors. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
