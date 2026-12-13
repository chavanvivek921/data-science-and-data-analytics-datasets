# Real Field Crop Image Dataset

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/real-field-crop-image-dataset) · [10.21227/5ytp-dr85](https://doi.org/10.21227/5ytp-dr85) · [Download instructions and references](source.md)

**Agriculture and environment** · Intermediate · ZIP with JPEG

Field photographs of tomato leaves from Maharashtra support computer vision practice under variable backgrounds.

| File coverage | Features or structure |
| --- | --- |
| 1,789 JPG and 17 PNG files | Image archive |

Counts refer to file extensions. Verify mask and image relationships before training.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Image | JPEG pixels |
| Folder | group label |
| Leaf mask | derived array |

## Practice project

**Do image brightness distributions differ across folders?**

Track images per folder and median brightness.

- **Python** — Compare leaf segmentation under alternate light levels and check duplicates before splitting.
- **SQL** — Load an image manifest and count repeated hashes across folders.
- **Power BI** — Folder coverage and exposure distributions. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
