# Sussex-Huawei Locomotion and Transportation Dataset

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/sussex-huawei-locomotion-and-transportation-dataset) · [10.21227/7vtt-8c19](https://doi.org/10.21227/7vtt-8c19) · [Download instructions and references](source.md)

**Supply chain and logistics** · Advanced · ZIP with text files

Four smartphones at different body locations captured travel modes. The small participant pool limits population-level conclusions.

| Source-reported coverage | Features or structure |
| --- | --- |
| 3 participants across 7 months | 8 transport modes |

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Participant | key |
| Device position | category |
| Motion reading | time series |
| Travel mode | class |

## Practice project

**How well does a model generalize to a new participant?**

Track balanced accuracy and macro F1.

- **Python** — Use leave-one-participant-out validation and avoid overlapping windows between folds.
- **SQL** — Group annotated windows by participant and mode to audit coverage.
- **Power BI** — Mode confusion matrix by device position. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
