# IoT Sensor Node Data

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/iot-sensor-node-data) · [10.21227/m66w-vh45](https://doi.org/10.21227/m66w-vh45) · [Download instructions and references](source.md)

**IoT and big data** · Beginner · XLSX

A field node in Narrabri, Australia recorded soil moisture and temperature at 20, 40 and 60 centimetres.

| File coverage | Features or structure |
| --- | --- |
| One pilot farm | 3 depths |

The original Excel container passed its integrity check. Depth count comes from the record.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Depth | cm |
| Soil moisture | number |
| Soil temperature | number |

## Practice project

**How closely do readings at adjacent depths move together?**

Track median moisture by depth and pairwise correlation.

- **Python** — Reshape depth channels and compare lagged correlations using aligned timestamps.
- **SQL** — Calculate the moisture spread across depths for each observation.
- **Power BI** — Depth profiles and soil temperature trends. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
