# Process task durations in a hospital billing process

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/process-task-durations-hospital-billing-process) · [10.21227/ggp8-je65](https://doi.org/10.21227/ggp8-je65) · [Download instructions and references](source.md)

**Healthcare** · Beginner · ZIP with CSV

A Dutch hospital recorded billing activity over three years. Separate duration files cover four paths through the billing process.

| Source-reported coverage | Features or structure |
| --- | --- |
| 4 task types | 1 duration column per task file |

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
