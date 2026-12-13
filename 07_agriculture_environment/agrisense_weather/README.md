# AgriSense DataHub: A Multi-Station Agro-Weather Dataset from 25 Indian Stations Across 18 States for Crop Stress Risk Analysis.

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/agrisense-datahub-multi-station-agro-weather-dataset-25-indian-stations-across-18-states) · [10.21227/3z1c-6k42](https://doi.org/10.21227/3z1c-6k42) · [Download instructions and references](source.md)

**Agriculture and environment** · Intermediate · CSV

Five-minute weather readings across 18 Indian states include soil and crop tags. The source describes a 30-day collection window.

| File coverage | Features or structure |
| --- | --- |
| 130,615 rows | 19 columns |

The description estimates 230,000 records. Use the delivered row count for coverage analysis.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Station | key |
| Crop | category |
| Soil | category |
| Temperature | number |
| Humidity | number |
| Rainfall | number |
| Wind | number |

## Practice project

**Which stations have the most missing five-minute intervals?**

Track coverage percentage and daily temperature range.

- **Python** — Build a complete five-minute time grid for each station and locate gaps.
- **SQL** — Use a station-day CTE to compare observed and expected intervals.
- **Power BI** — Coverage heatmap with crop and soil filters. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
