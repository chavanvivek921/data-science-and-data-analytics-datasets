# Cross-sectional Type 2 Diabetes Survey of Saudi Arabia (Western Province)

[Catalog](../../DATASET_CATALOG.md) · [IEEE DataPort](https://ieee-dataport.org/open-access/cross-sectional-type-2-diabetes-survey-saudi-arabia-western-province) · [10.21227/pp15-5g05](https://doi.org/10.21227/pp15-5g05) · [Download instructions and references](source.md)

**Healthcare** · Intermediate · CSV

A cross-sectional survey sampled students and staff in western Saudi Arabia. Associations in this sample cannot establish future disease incidence.

| File coverage | Features or structure |
| --- | --- |
| 4,896 rows | 7 columns |

The file contains six coded predictors and one class field. Check the response codebook before interpreting the categories.

## Public practice table

[survey_counts.csv](data/survey_counts.csv) · 21 rows · Derived from the [credited source](source.md) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

We counted the two class codes separately for each predictor and response code. Each predictor covers the same 4,896 responses. Filter to one predictor before summing. Class 1 share is its count divided by the group total, rounded to six decimals. Verify code meanings before interpreting the results. No participant profiles are included.

Filter to BMI and compare class shares by code. Label each bar with its denominator.

## Data dictionary

These concepts and suggested analytical types come from the published description. Check exact headers, units and missing-value codes against the original file. Derived measures and file-level labels may require preparation.

| Field or concept | Meaning or expected type |
| --- | --- |
| Region, Gender | coded categories |
| BMI, Diet, BP, Smoking | categorical risk factors |
| Class | binary label, confirm coding in questionnaire |

## Practice project

**How sensitive are aggregate estimates to missing survey answers?**

Track valid responses and observed prevalence among valid answers.

- **Python** — Check the questionnaire coding and bootstrap a confidence interval for the sample proportion.
- **SQL** — Build a denominator audit with counts of valid and unknown responses.
- **Power BI** — Aggregate sample composition and uncertainty intervals. Include the observation count and active filters.

## License and access

Open access · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Only the derived table is included here. Keep the original private. [Review provenance and usage conditions](source.md).
