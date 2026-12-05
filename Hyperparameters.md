# Selected hyperparameters

Randomized search with 5-fold stratified cross-validation within the training
set (80% of the analytic sample, outcome-stratified). Scoring metric: average
precision. Random seed 42. All models used `class_weight="balanced"`; no
resampling was applied.

Software: Python 3.10.9 with numpy 1.26.4, pandas 2.3.3, scipy 1.15.3,
scikit-learn 1.7.2, LightGBM 4.6.0, SHAP 0.48.0, and matplotlib 3.10.8.
Pinned versions are listed in `requirements.txt`.

## Logistic regression — 20 unique configurations searched

| Hyperparameter | Search space | Selected |
|---|---|---|
| C | `np.logspace(-3, 2, 20)` | 2.6367 |
| penalty | l2 | l2 |
| solver | lbfgs | lbfgs |

`max_iter` was fixed at 5000 and was not searched. Feature scaling
(`StandardScaler`) was fitted within each cross-validation fold, inside the
pipeline, so no scaling information crossed fold boundaries.

## Random forest — 40 unique configurations searched

| Hyperparameter | Search space | Selected |
|---|---|---|
| n_estimators | 300, 500, 800 | 800 |
| criterion | gini, entropy | entropy |
| max_depth | 10, 15, 20, None | None |
| min_samples_split | 5, 10, 15 | 10 |
| min_samples_leaf | 2, 4, 8 | 8 |
| max_features | sqrt, log2 | log2 |

## LightGBM — 40 unique configurations searched

| Hyperparameter | Search space | Selected |
|---|---|---|
| n_estimators | 300, 500, 800 | 500 |
| learning_rate | 0.01, 0.03, 0.05, 0.1 | 0.01 |
| num_leaves | 15, 31, 63 | 15 |
| max_depth | -1, 5, 8 | -1 |
| min_child_samples | 10, 20, 40 | 40 |
| subsample | 0.7, 0.85, 1.0 | 0.85 (inactive, see note) |
| colsample_bytree | 0.7, 0.85, 1.0 | 1.0 |

Note on `subsample`: this parameter was included in the search space, but
`subsample_freq` was left at its default of 0, which disables row subsampling
in LightGBM. The selected value therefore did not affect the fitted model.
This is recorded for transparency; the reported analysis was not changed.

## Classification threshold and recalibration (Random forest)

| Item | Value |
|---|---|
| Threshold before recalibration | 0.42, F1-maximizing on out-of-fold training predictions |
| Recalibration method | Sigmoid, selected by the lower out-of-fold training Brier score among isotonic and sigmoid |
| Threshold after recalibration | 0.18, F1-maximizing on out-of-fold training predictions |

The held-out test set was not used for hyperparameter tuning, threshold
selection, or choice of recalibration method.

## Temporal split validation with re-tuning

The search was repeated over the same search space using only the 2021-2023
records, and the model was evaluated on the 2024 records.

| Hyperparameter | Selected |
|---|---|
| n_estimators | 800 |
| criterion | entropy |
| max_depth | 20 |
| min_samples_split | 10 |
| min_samples_leaf | 8 |
| max_features | log2 |
| Threshold | 0.41, F1-maximizing on out-of-fold predictions from the training years |

The search selected the same values as the primary analysis except for
`max_depth`, which was 20 rather than unlimited.
