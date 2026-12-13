# EchoBoard Classroom Handwriting Dataset

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/documents/echoboard-0) · [10.21227/ppaq-8q79](https://doi.org/10.21227/ppaq-8q79) · [Download instructions and references](source.md)

**Machine learning** · Advanced · ZIP

Lecture frames pair completed board writing with transcriptions. Board type and writer information support domain-specific evaluation.

| File coverage | Features or structure |
| --- | --- |
| 1,222 JPG and 4 PNG files | 1 JSON file |

Verify the annotation mapping before treating every image file as an independent training example.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Frame | image |
| Transcription | text |
| Board type | category |
| Writer | key |

## Practice project

**Which board type produces more transcription errors?**

Track character error rate and exact-match fraction.

- **Python** — Compare recognition accuracy across board types while preserving the supplied split.
- **SQL** — Join predictions to labels and aggregate edit counts by board type.
- **Power BI** — Recognition errors by board and transcription length. Include the observation count and active filters.

## License and access

Subscription · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Link only under the collection policy for subscription files. [Review provenance and usage conditions](source.md).
