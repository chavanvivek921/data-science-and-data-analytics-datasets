# Job-Skills

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/job-skills) · [10.21227/58z7-f442](https://doi.org/10.21227/58z7-f442) · [Download instructions and references](source.md)

**Human resources** · Beginner · CSV

Extracted skills from job postings cover analysts, scientists, engineers and architects. A skill mention is the counting unit.

| File coverage | Features or structure |
| --- | --- |
| 3,671 rows | 2 columns |

Use a semicolon delimiter. The headers are search_keyword and skill.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| search keyword | job family |
| skill | extracted text |

## Practice project

**Which skills occur across all four job families?**

Track distinct skills and share of mentions per role.

- **Python** — Normalize spelling variants and compare role skill sets with Jaccard similarity.
- **SQL** — Find shared skills with HAVING COUNT(DISTINCT role) = 4 after mapping the role column.
- **Power BI** — Skill-by-role matrix and shared skill ranking. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
