# Process task durations in a hospital billing process

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/process-task-durations-hospital-billing-process) · [10.21227/ggp8-je65](https://doi.org/10.21227/ggp8-je65) · [Download instructions and references](source.md)

**Healthcare** · Beginner · ZIP with CSV

A Dutch hospital recorded billing activity over three years. Separate duration files cover four paths through the billing process.

| File coverage | Features or structure |
| --- | --- |
| 101,382 duration rows | 1 column per CSV |

The time column contains 937, 49,804, 19,133 and 31,508 observations in CN_B, CO_B, N_F and CD_F respectively. These are task observations, not distinct patients.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Task | category from file |
| Duration | number in source units |

## Practice project

**Which path has the longest upper tail?**

Track median and 90th percentile duration.

- **Python** — Overlay empirical cumulative distributions for the four paths after checking units.
- **SQL** — Use UNION ALL to combine tasks with a source label and rank durations within each task.
- **Power BI** — Percentile bars for CodeOK and CodeNotOK paths. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
