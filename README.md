# Metabolic syndrome classification in Korean children and adolescents with obesity

Analysis code for the manuscript "Machine Learning-Based Classification of
Metabolic Syndrome and Associated Characteristics in Children and Adolescents
with Obesity."

## Notebooks

Run in order. Each notebook writes the input for the next.

| Notebook | Purpose |
|---|---|
| `01_merge_and_derive.ipynb` | Merge the survey years, derive BMI z-scores and the metabolic syndrome definition |
| `02_missing_data.ipynb` | Missing-value handling and the complete-case step |
| `03_outliers_and_cohort.ipynb` | Physiological range exclusions and the final analytic cohort |
| `04_descriptives_and_figures.ipynb` | Table 1, descriptive stratified analyses, Figures 1-3 |
| `05_modelling_and_evaluation.ipynb` | Model development, evaluation, SHAP, and sensitivity analyses |

## Other files

| File | Purpose |
|---|---|
| `HYPERPARAMETERS.md` | Search spaces and selected hyperparameters for all three candidate models, software versions, thresholds and recalibration |
| `variable_dictionary_en.csv` | Variable dictionary, English |
| `variable_dictionary_kr.csv` | Variable dictionary, Korean |

## Data

The analysis uses the Student Health Examination Database provided by the
Student Health Information Center of the Ministry of Education. The
participant-level data cannot be redistributed; see the Data Availability
Statement of the published article for how to request access.

Notebooks read the data from the path set in the `METS_DATA` environment
variable and write output to `METS_OUT`.

## License

MIT. See `LICENSE`.
