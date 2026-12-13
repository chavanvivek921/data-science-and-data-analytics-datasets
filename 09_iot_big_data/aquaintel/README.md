# AquaIntel: Multi-Sensor IoT Telemetry for Smart Water Management & Anomaly Detection

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/aquaintel-multi-sensor-iot-telemetry-smart-water-management-anomaly-detection) · [10.21227/tt8w-qh19](https://doi.org/10.21227/tt8w-qh19) · [Download instructions and references](source.md)

**IoT and big data** · Intermediate · CSV

An Arduino irrigation rig measured flow, water levels and soil moisture across three soil profiles. The labels distinguish baseline from normal irrigation.

| File coverage | Features or structure |
| --- | --- |
| 3,886 rows | 8 columns |

The delivered headers match the published dictionary.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| timestamp | date and time |
| soil_type | category |
| water_level_pct | percent |
| flow_rate_lpm | litres per minute |
| soil_moisture_analog | number |
| water_temp_c | degrees Celsius |
| pump_state | binary |
| ground_truth_label | class |

## Practice project

**How does flow vary by soil while the pump is on?**

Track median active flow and pump-on share.

- **Python** — Hold out one soil type and evaluate classification with and without pump state.
- **SQL** — Use LAG to find pump transitions and summarize flow immediately afterward.
- **Power BI** — Flow and moisture traces by soil. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
