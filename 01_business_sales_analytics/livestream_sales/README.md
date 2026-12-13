# A Dataset on Product Diversity and Performance in Livestreaming E-commerce

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/data-live-streaming-e-commerce) · [10.21227/22hk-2j93](https://doi.org/10.21227/22hk-2j93) · [Download instructions and references](source.md)

**Business and sales** · Intermediate · CSV

Jade sellers streamed on Douyin in March and April 2024. Compare assortments with gross merchandise value (GMV) and audience growth.

| File coverage | Features or structure |
| --- | --- |
| 1,802 rows | 77 columns |

The source describes 1,556 sessions. Resolve the observation grain before counting sessions.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Product type | category |
| Price | number |
| GMV | session amount |
| Fan growth | change |

## Practice project

**Does the relationship between price mix and GMV persist within audience bands?**

Track median session GMV and median fan growth.

- **Python** — Aggregate products to one row per stream before fitting a robust regression.
- **SQL** — Rank streams by GMV within audience bands using DENSE_RANK.
- **Power BI** — Scatterplot of assortment breadth against GMV with audience slicers. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
