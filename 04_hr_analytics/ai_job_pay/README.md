# AI Training Jobs and Pay: Listed Hourly Pay from AI Training Platform Job Boards

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/ai-training-jobs-and-pay-listed-hourly-pay-ai-training-platform-job-boards) · [10.21227/rmm9-fr29](https://doi.org/10.21227/rmm9-fr29) · [Download instructions and references](source.md)

**Human resources** · Intermediate · CSV

A snapshot of 16 job platforms includes advertised rates for AI training work. Listed pay may be a ceiling and does not measure realized earnings.

| File coverage | Features or structure |
| --- | --- |
| 4,269 role rows | 20 columns in roles.csv |

Counts refer to roles.csv only.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Platform | category |
| Field | category |
| Hourly equivalent | amount |
| pay_ceiling_only | flag |
| Posting date | day |

## Practice project

**How much do ceiling-only listings affect pay estimates?**

Track median disclosed hourly rate and pay disclosure rate.

- **Python** — Compare distributions after separating ceilings and unconvertible rates.
- **SQL** — Reconcile platform totals between roles and the provided platform summaries.
- **Power BI** — Pay ranges and disclosure coverage by field. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
