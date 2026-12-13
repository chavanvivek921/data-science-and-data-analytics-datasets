# banking sector data for loans

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/banking-sector-data-loans) · [10.21227/pmrg-n341](https://doi.org/10.21227/pmrg-n341) · [Download instructions and references](source.md)

**Finance** · Advanced · ZIP with ARFF

A commercial bank in China supplied coded loan records. The source describes private bank data and a transformed schema. Keep all records private and verify the delivered schema separately.

| File coverage | Features or structure |
| --- | --- |
| 29,723 data lines | 60 ARFF attributes |

The ZIP contains an ARFF file despite its CSV-style name. The 67 attributes described by the source refer to the original database.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| S87 | categorical codes |
| S88–S94 | numeric fields |
| S53 | numeric field |

## Practice project

**Which coded columns need clarification before modeling?**

Track missing share and low-frequency category count.

- **Python** — Profile distributions without assigning financial meanings to undocumented codes.
- **SQL** — Count nulls by coded group and suppress small groups in summaries.
- **Power BI** — Aggregate data-quality matrix with no individual records. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
