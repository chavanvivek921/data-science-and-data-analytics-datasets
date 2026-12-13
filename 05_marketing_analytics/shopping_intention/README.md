# Online Shoppers Purchasing Intention Dataset

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/online-shoppers-purchasing-intention-dataset) · [10.21227/e73k-cd23](https://doi.org/10.21227/e73k-cd23) · [Download instructions and references](source.md)

**Marketing** · Beginner · CSV

Each online shopping session represents a different visitor in the sampled year. Revenue indicates a purchase outcome rather than a currency amount.

| File coverage | Features or structure |
| --- | --- |
| 12,330 rows | 18 columns |

Revenue is included in the field count.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Administrative | page count |
| Administrative_Duration | time |
| Revenue | binary outcome |

## Practice project

**How does purchase frequency vary with browsing depth?**

Track conversion fraction and sessions per depth band.

- **Python** — Bin page counts and plot conversion with binomial confidence intervals.
- **SQL** — Compare each band with the overall rate using a window aggregate.
- **Power BI** — Conversion by browsing depth with session counts. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
