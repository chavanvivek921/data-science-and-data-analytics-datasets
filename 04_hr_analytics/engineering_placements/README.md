# Placement Statistics of Indian Engineering Colleges: Admissions, Training, and Salaries (2022–2024)

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/placement-statistics-indian-engineering-colleges-admissions-training-and-salaries-2022) · [10.21227/0ygz-hw86](https://doi.org/10.21227/0ygz-hw86) · [Download instructions and references](source.md)

**Human resources** · Beginner · CSV

Indian engineering colleges report placement outcomes, recruiter participation and compensation bands by academic year.

| File coverage | Features or structure |
| --- | --- |
| 180 rows | 31 columns |

Check institution spelling before grouping by year.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Institution | identifier |
| Year | integer |
| Students placed | count |
| Visiting companies | count |
| Salary band | ordered category |

## Practice project

**Did recruiter participation and placement counts move together?**

Track students placed and placements per visiting company.

- **Python** — Check salary units and compare year-to-year changes on a balanced panel.
- **SQL** — Use LAG on institution and year to identify changes in placements.
- **Power BI** — Institution trends with salary-band composition. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
