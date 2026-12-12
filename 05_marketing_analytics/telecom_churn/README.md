# WA_Fn-UseC_-Telco-Customer-Churn

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/wafn-usec-telco-customer-churn) · [10.21227/0q5y-3529](https://doi.org/10.21227/0q5y-3529) · [Download instructions and references](source.md)

**Marketing** · Intermediate · CSV

This telecom benchmark links customer attributes to churn. The contributor credits an upstream Kaggle source. Check the upstream terms before reuse.

| Source-reported coverage | Features or structure |
| --- | --- |
| Unverified | 21 fields |

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Customer ID | key |
| Churn | binary target |
| Customer attributes | 19 predictors |

## Practice project

**Which customer groups have the largest gap in observed churn?**

Track churn fraction and distinct customers.

- **Python** — Exclude the customer key and compare stratified logistic regression with a majority baseline.
- **SQL** — Test for repeated customer IDs and conflicting churn labels before aggregating.
- **Power BI** — Churn and customer counts by selected service group. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
