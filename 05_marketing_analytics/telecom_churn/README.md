# WA_Fn-UseC_-Telco-Customer-Churn

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/wafn-usec-telco-customer-churn) · [10.21227/0q5y-3529](https://doi.org/10.21227/0q5y-3529) · [Download instructions and references](source.md)

**Marketing** · Intermediate · CSV

This telecom benchmark links customer attributes to churn. The contributor credits an upstream Kaggle source. Check the upstream terms before reuse.

| File coverage | Features or structure |
| --- | --- |
| 7,043 rows | 20 columns |

The source describes 21 fields upstream. This CSV omits customer ID.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Contract | category |
| Churn | binary target |
| Customer attributes | 19 predictors |

## Practice project

**Which customer groups have the largest gap in observed churn?**

Track churn fraction and row counts.

- **Python** — Compare stratified logistic regression with a majority baseline.
- **SQL** — Compute churn share by Contract and tenure band using conditional aggregation.
- **Power BI** — Churn and record counts by selected service group. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
