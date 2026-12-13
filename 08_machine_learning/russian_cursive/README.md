# Russian Cursive Handwriting (RCH) Dataset

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/russian-cursive-handwriting-rch-dataset) · [10.21227/q47s-g582](https://doi.org/10.21227/q47s-g582) · [Download instructions and references](source.md)

**Machine learning** · Advanced · PNG and CSV in ZIP

Russian cursive word images come with separate training and test partitions for text recognition.

| File coverage | Features or structure |
| --- | --- |
| 12,500 PNG images | 2 CSV files |

Image count verified from ZIP members. The archive also contains one text file.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Image | pixel array |
| Word | transcription |
| Partition | category |

## Practice project

**Does recognition quality deteriorate for longer words?**

Track character error rate and exact word accuracy.

- **Python** — Respect the published split and report edit distances by word length.
- **SQL** — Join predictions to references by image key and group errors by length.
- **Power BI** — Error distribution and word-length breakdown. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
