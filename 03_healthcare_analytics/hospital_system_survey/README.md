# Hospital Information System (HIS) Survey

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/hospital-information-system-his-survey) · [10.21227/pr0y-tt27](https://doi.org/10.21227/pr0y-tt27) · [Download instructions and references](source.md)

**Healthcare** · Beginner · ZIP with CSV

Staff at a hospital in Karachi answered questions on acceptance and satisfaction with hospital information systems.

| File coverage | Features or structure |
| --- | --- |
| 72 CSV lines including any header | 34 columns |

The study describes 72 respondents and 31 questions. Check the header and administrative fields before setting the denominator.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Survey item | question key |
| Response | coded answer |
| Topic | acceptance or satisfaction |

## Practice project

**Which questions have the lowest response coverage?**

Track completion rate and item response distribution.

- **Python** — Reshape the survey into item-response pairs and confirm scale direction.
- **SQL** — Group by item and response, then compute percentages within each question.
- **Power BI** — Stacked response bars with missing answers shown separately. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
