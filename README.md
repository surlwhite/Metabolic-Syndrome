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

## Reproducibility

| Item | Location |
|---|---|
| Variable definitions and response codes | `variable_dictionary_en.csv`, `variable_dictionary_kr.csv` |
| Harmonization across school levels and survey years | `01_merge_and_derive.ipynb` — physical activity (`PA_1st` / `PA_2nd` by school level), eating habit index construction, BMI z-scores from the 2017 Korean National Growth Charts |
| Metabolic syndrome definition and cut-offs | `01_merge_and_derive.ipynb` — `classify_one`, `define_mets`, and the cut-off constants |
| Random seed | 42, set in `05_modelling_and_evaluation.ipynb` and applied to the train/test split, cross-validation folds, and the randomized search |
| Software and package versions | `requirements.txt` and `HYPERPARAMETERS.md` |
| Hyperparameter search spaces and selected values | `HYPERPARAMETERS.md` |
| Classification threshold selection | `05_modelling_and_evaluation.ipynb` — `pick_threshold`, F1-maximizing over `THR_GRID` on out-of-fold training predictions |
| Probability recalibration | `05_modelling_and_evaluation.ipynb` — sigmoid and isotonic compared by out-of-fold training Brier score |
| Bootstrap confidence intervals | `05_modelling_and_evaluation.ipynb` — `boot_ci`, 2,000 resamples |
| SHAP analysis | `05_modelling_and_evaluation.ipynb` — `shap.TreeExplainer` (tree path-dependent) |
variable and write output to `METS_OUT`.

## License

MIT. See `LICENSE`.
