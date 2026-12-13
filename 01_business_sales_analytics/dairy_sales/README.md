# Dairy Supply Chain Sales Dataset

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/dairy-supply-chain-sales-dataset) · [10.21227/smv6-z405](https://doi.org/10.21227/smv6-z405) · [Download instructions and references](source.md)

**Business and sales** · Beginner · ZIP with workbooks

MEVGAL recorded daily sales of yogurt products. Product-specific files support comparisons of volume and seasonal demand.

| File coverage | Features or structure |
| --- | --- |
| 21 workbooks | 13 source-reported features |

The archive contains individual product-year workbooks. Confirm common headers before appending.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Product code | key from file |
| Date | calendar day |
| Products sold | count |

## Practice project

**Which products exhibit recurring weekday peaks?**

Track daily units sold and seven-day moving mean.

- **Python** — Compare a weekly seasonal baseline with a trailing average on the final quarter.
- **SQL** — Build a calendar spine before applying a seven-row rolling window per product.
- **Power BI** — Weekday heatmap and product sales trends. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
