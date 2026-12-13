# IoT Sensor Dataset for Safety Monitoring: Temperature, Pressure, and Jerk Events

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/iot-sensor-dataset-safety-monitoring-temperature-pressure-and-jerk-events-0) · [10.21227/p2vb-4y75](https://doi.org/10.21227/p2vb-4y75) · [Download instructions and references](source.md)

**IoT and big data** · Intermediate · CSV

An indoor ESP32 node records pressure, temperature and a motion signal. Confirm the reported jerk units with the source before interpreting magnitudes.

| File coverage | Features or structure |
| --- | --- |
| 20,000 readings | 5 columns |

The timestamp field orders the observations. Inspect missing intervals before calculating event rates.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| id | key |
| timestamp | date and time |
| temperature | degrees Celsius |
| pressure | hPa |
| jerk | derived motion reading |

## Practice project

**Are spikes concentrated around data gaps?**

Track gap count and median absolute deviation.

- **Python** — Compare rolling median residuals with raw motion values and flag unusual windows.
- **SQL** — Use LAG on time to detect missing seconds and repeated readings.
- **Power BI** — Sensor traces with missing intervals highlighted. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
