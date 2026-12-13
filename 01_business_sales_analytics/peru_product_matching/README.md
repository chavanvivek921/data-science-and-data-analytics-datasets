# Peruvian e-commerce product-matching

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/peruvian-e-commerce-product-matching) · [10.21227/7xe3-7865](https://doi.org/10.21227/7xe3-7865) · [Download instructions and references](source.md)

**Business and sales** · Advanced · CSV

Retail listings in Peru support matching the same item across online shops. Some listing and image links may have expired.

| File coverage | Features or structure |
| --- | --- |
| 2 CSV files | See archive |

The ZIP contains two separate CSV tables. Verify the match key before joining.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Title | text |
| Description | text |
| Image link | URL |
| Product link | URL |
| Price | amount |

## Practice project

**How many plausible duplicates appear under different titles?**

Track candidate pair count and manually validated precision.

- **Python** — Normalize product titles and compare token overlap with character TF-IDF similarity.
- **SQL** — Self-join price bands to generate candidate pairs without reversed duplicates.
- **Power BI** — Price spread and candidate review queue. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
