# Loan Applications and Credit Risk Data

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/loan-applications-and-credit-risk-data) · [10.21227/g0nt-mj89](https://doi.org/10.21227/g0nt-mj89) · [Download instructions and references](source.md)

**Finance** · Intermediate · CSV

Applicant characteristics and approval decisions support a study of historical lending patterns. Approval is a different outcome from subsequent repayment.

| File coverage | Features or structure |
| --- | --- |
| 20,000 rows | 37 columns |

Counts include the decision field in the column total.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| LoanApproved | binary decision |
| RiskScore | calculated number |
| Credit score | number |
| Loan purpose | category |

## Practice project

**How often do approval rates vary across loan purposes?**

Track approval share and median risk score.

- **Python** — Audit the calculated score for leakage before testing a baseline classifier.
- **SQL** — Calculate the approval fraction per purpose with a conditional sum and a known-decision denominator.
- **Power BI** — Approval rates and sample counts by purpose. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
