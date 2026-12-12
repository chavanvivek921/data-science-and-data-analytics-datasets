# Photovoltaic power and weather parameters

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/open-access/photovoltaic-power-and-weather-parameters) · [10.21227/42v0-jz14](https://doi.org/10.21227/42v0-jz14) · [Download instructions and references](source.md)

**Time series** · Intermediate · ZIP with CSV

SolarTech Lab in Milan recorded photovoltaic module output and weather. The source specifies CET and marks missing measurements as NaN.

| Source-reported coverage | Features or structure |
| --- | --- |
| One-minute observations | 7 listed fields |

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Timestamp | CET date and time |
| Pm | watts |
| Tair | degrees Celsius |
| GHI | horizontal irradiance W per square metre |
| GPOA | plane irradiance W per square metre |
| Ws | metres per second |
| Wd | direction in degrees |

## Practice project

**How does output vary with temperature within similar irradiance bands?**

Track median power by irradiance band and missing-minute rate.

- **Python** — Parse day-first timestamps, preserve gaps and fit a daytime regression.
- **SQL** — Group by irradiance and temperature bands before computing average power.
- **Power BI** — Power versus plane irradiance colored by temperature. Include the observation count and active filters.

## License and access

Open access · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Review the scientific-use statement and archive notices before public release. [Review provenance and usage conditions](source.md).
