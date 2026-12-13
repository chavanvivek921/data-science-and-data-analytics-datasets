# Indian E-Commerce Product Reviews Dataset for Sentiment Classification Using Large Language Models and Autoencoder

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/indian-e-commerce-product-reviews-dataset-sentiment-classification-using-large-language) · [10.21227/whve-ej80](https://doi.org/10.21227/whve-ej80) · [Download instructions and references](source.md)

**Marketing** · Intermediate · ZIP with reviews.csv

Indian e-commerce review annotations include several labeling methods. The archive distinguishes assigned sentiment from the process used to label it.

| File coverage | Features or structure |
| --- | --- |
| 800 reviews | See data_dictionary.csv |

Counted the review file separately from the supplied train, validation and test splits.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| sentiment | three classes |
| annotation_method | category |
| Source row | key |

## Practice project

**Which classes are underrepresented in the evaluation split?**

Track class share and macro F1 when predictions are available.

- **Python** — Compare per-class recall against a majority baseline using the designated test split.
- **SQL** — Cross-tabulate sentiment and annotation method to check class balance.
- **Power BI** — Label provenance and class balance chart. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
