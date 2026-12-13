# Photovoltaic power and weather parameters

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/open-access/photovoltaic-power-and-weather-parameters) · [10.21227/42v0-jz14](https://doi.org/10.21227/42v0-jz14) · [Download instructions and references](source.md)

**Time series** · Intermediate · ZIP with CSV

SolarTech Lab in Milan recorded photovoltaic module output and weather. The source specifies CET and marks missing measurements as NaN.

| File coverage | Features or structure |
| --- | --- |
| 525,601 rows | 7 columns |

The semicolon-delimited CSV spans 1 January 2017 at 00:00 through 1 January 2018 at 00:00 inclusive. Exclude the final boundary timestamp when aggregating calendar year 2017.

[Original ZIP](data/Dataset-SolarTechLab.zip)

## Data dictionary

Headers verified against Dataset-SolarTechLab.csv. Units follow the IEEE record. Load the ZIP directly with pandas from this folder.

```python
import pandas as pd

solar = pd.read_csv("data/Dataset-SolarTechLab.zip", sep=";")
solar["Time"] = pd.to_datetime(solar["Time"], format="%d-%b-%Y %H:%M:%S")
print(solar.shape, solar.isna().sum())
```

| Field or concept | Meaning or expected type |
| --- | --- |
| Time | CET date and time |
| PV_Power | watts |
| T_air | degrees Celsius |
| G_h | horizontal irradiance W per square metre |
| G_tilt | plane irradiance W per square metre |
| W_s | metres per second |
| W_d | direction in degrees |

## Practice project

**How does output vary with temperature within similar irradiance bands?**

Track median power by irradiance band and missing-minute rate.

- **Python** — Parse day-first timestamps, preserve gaps and fit a daytime regression.
- **SQL** — Group by irradiance and temperature bands before computing average power.
- **Power BI** — Power versus plane irradiance colored by temperature. Include the observation count and active filters.

## License and access

Open access · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Credit the authors and link the license when sharing. [Review provenance and usage conditions](source.md).
