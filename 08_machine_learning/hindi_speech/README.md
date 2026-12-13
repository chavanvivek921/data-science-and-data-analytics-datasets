# Speech Dataset in Hindi Language

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/open-access/speech-dataset-hindi-language-0) · [10.21227/5vgy-yb08](https://doi.org/10.21227/5vgy-yb08) · [Download instructions and references](source.md)

**Machine learning** · Intermediate · ZIP with WAV

Hindi speech clips were converted from several audio formats into WAV. Use the recordings for audio quality and feature extraction exercises.

| File coverage | Features or structure |
| --- | --- |
| 600 WAV files | 100 speakers reported |

The archive includes one text file. Voice recordings remain private pending confirmation of consent for republication.

## Public practice table

[clip_measurements.csv](data/clip_measurements.csv) · 600 rows · Derived from the [credited source](source.md) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

We read each WAV header in memory and kept the dataset split, frame count, sample rate, channels and bit depth. Duration equals frames divided by sample rate, rounded to six decimals. Rows are sorted by measurements within split. No audio, filenames or speaker labels are included.

Compare median duration and the 90th percentile across the two splits using a box plot.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Clip | WAV signal |
| Speaker | group key |
| Partition | train or test |
| Duration | seconds derived |

## Practice project

**Are clip lengths balanced between partitions?**

Track median clip length and total audio minutes.

- **Python** — Extract duration and sample rate from WAV headers and compare spectrograms.
- **SQL** — Check each anonymous group for the expected training and test counts.
- **Power BI** — Duration distribution and sampling-rate coverage. Include the observation count and active filters.

## License and access

Open access · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Only the derived table is included here. Keep the original private. [Review provenance and usage conditions](source.md).
