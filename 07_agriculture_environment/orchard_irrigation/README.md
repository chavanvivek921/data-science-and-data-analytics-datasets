# WAPPFRUIT—An Automatic System for Drip Irrigation in Orchards Based on Real-Time Soil Matric Potential Data

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/wappfruit-automatic-system-drip-irrigation-orchards-based-real-time-soil-matric-potential) · [10.21227/dh6s-m723](https://doi.org/10.21227/dh6s-m723) · [Download instructions and references](source.md)

**Agriculture and environment** · Intermediate · CSV, XLSX and PDF

WAPPFRUIT monitored orchard conditions during an observation campaign and an irrigation trial. Compare experimental and conventional sites within matching periods.

| File coverage | Features or structure |
| --- | --- |
| 32 CSV and 24 XLSX files | Multiple tables |

Read the included PDF documentation before combining station tables.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Site | category |
| Season | year |
| Matric potential | soil water measure |
| Fruit measurement | number |

## Practice project

**How does soil water availability change across sites during the trial?**

Track median matric potential and days below a documented threshold.

- **Python** — Align sampling dates and plot paired differences across sites.
- **SQL** — Aggregate readings to site-day before comparing seasons.
- **Power BI** — Site trends and threshold exceedance calendar. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
