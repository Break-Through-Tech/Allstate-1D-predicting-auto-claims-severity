# Predicting Allstate auto claim severity

Break Through Tech AI Studio with Cornell Tech, Fall 2026, partnered with Allstate. Each row is one historical auto claim. The target is `loss`, the paid amount. The inputs are 116 anonymous category codes (`cat1`–`cat116`) and 14 continuous fields (`cont1`–`cont14`). Every score below is mean absolute error (MAE) in dollars: the average amount a prediction misses the paid loss. The codes do not say which fields exist when a claim is first filed, so this is a check on the historical file. It does not set a reserve or name a cause of loss.

## Who owned each stage

| Stage | Responsible | Where |
| --- | --- | --- |
| Data readiness | Nevaeh Dickerson ([@vaeh4codes](https://github.com/vaeh4codes)) | [September Gate 1 notebook](notebooks/SeptemberMilestone/Data_Readiness_&_Source_Verification.ipynb) |
| Exploratory analysis, first pass | Matthew Tan ([@mtan121](https://github.com/mtan121)) | [September Gate 2 notebook](notebooks/SeptemberMilestone/Gate_2.ipynb) |
| Exploratory analysis, full feature evidence | Andre Miller ([@andredmiller12](https://github.com/andredmiller12)) | [September Gate 3 notebook](notebooks/SeptemberMilestone/Gate%203.ipynb) |
| September evidence package | Nevaeh Dickerson | [September Gate 4 bundle](artifacts/september/gate4-september-milestone-reproducible-project/) |
| Split and validation design | Matthew Tan | [October Gate 1 notebook](notebooks/OctoberMilestones/OctoberGate1.ipynb) |
| Preprocessing and baselines | Andre Miller | [October Gate 2 notebook](notebooks/OctoberMilestones/October_Gate_2.ipynb) |
| Model training, tuning, and evaluation | Nevaeh Dickerson | [October Gate 3 notebook](notebooks/OctoberMilestones/October_Gate_3.ipynb) |

## Final result

The winning model is the tuned XGBoost search. It has the lowest MAE on all 28,248 validation claims: **$1,170.49**. The tuned forest is **$1,291.53**. Both beat the training median (**$1,827.31**) and the training mean (**$1,978.40**). Models were fit on the 131,822 training claims only. The 28,248 test claims have not been scored, and that score will not rename the model.

| Model | Validation MAE (28,248 claims) | High-loss MAE (285 claims) |
| --- | ---: | ---: |
| Training mean | $1,978.40 | $15,529.25 |
| Training median | $1,827.31 | $16,449.18 |
| Tuned forest | $1,291.53 | $8,887.79 |
| Tuned XGBoost | $1,170.49 | $9,220.45 |

Tuned XGBoost is the overall winner by about $121. On the expensive claims it is the weaker of the two models. Those 285 claims are the validation rows at or above the training 99th percentile, $14,017.41. There the tuned forest misses by $8,887.79 and tuned XGBoost misses by $9,220.45, about $333 more. A low average on every claim can still hide larger misses on the biggest losses. The naming rule is the MAE on all validation claims, so the high-loss slice stays a check and the winner stays tuned XGBoost.

Chosen XGBoost settings: absolute-error objective, learning rate 0.1, depth 6, tree cap 200. Early stopping kept all 200 trees. Chosen forest settings: depth 12, tree cap 200, at least 20 claims per leaf. Early stopping kept 140 trees. The score tables are [`validation_mae.csv`](artifacts/october/gate3-issue-reproducible-project/comparison/validation_mae.csv) and [`high_loss_tail.csv`](artifacts/october/gate3-issue-reproducible-project/comparison/high_loss_tail.csv).

![Validation MAE for the training constants and the tuned models](artifacts/october/gate3-issue-reproducible-project/figures/validation_model_comparison.png)

![High-loss MAE for the training constants and the tuned models](artifacts/october/gate3-issue-reproducible-project/figures/high_loss_mae_comparison.png)

## Setup

```bash
git clone https://github.com/Break-Through-Tech/Allstate-1D-predicting-auto-claims-severity.git
cd Allstate-1D-predicting-auto-claims-severity
python3 -m venv .venv
source .venv/bin/activate
python -m pip install pandas==3.0.6 numpy==2.5.3 scikit-learn==1.9.1 xgboost==3.4.1 matplotlib seaborn
```

Python 3.12. Start a notebook from inside the clone. Each notebook walks upward until it finds `data/allstate_claims_data.csv`.

## 1. Data preparation

Nevaeh Dickerson ran the source check in [`Data_Readiness_&_Source_Verification.ipynb`](notebooks/SeptemberMilestone/Data_Readiness_&_Source_Verification.ipynb) and saved it in the [September Gate 1 bundle](artifacts/september/gate1-issue-reproducible-project/). The file is [`data/allstate_claims_data.csv`](data/allstate_claims_data.csv): 188,318 claims and 132 columns. The check confirmed a unique `id` on every row, 0 duplicate rows, 0 missing cells, every `cont*` value on a 0-to-1 scale, and a strictly positive `loss` (about $0.67 to $121,012.25). No rows were removed, including the high-loss claims. `id` is the claim identifier and is not a model input. `loss` is the target and is not an input.

## 2. Exploratory data analysis

This stage used all 188,318 claims, before the train, validation, and test split. Scores in later stages stay in original dollars. `log1p(loss)` was only a plot view.

Matthew Tan wrote [`Gate_2.ipynb`](notebooks/SeptemberMilestone/Gate_2.ipynb). That notebook builds the 132-field data dictionary, the `loss` summary (median about $2,115.57, mean about $3,037.34), a full-file median baseline MAE of about $1,809.05, the continuous summaries and correlations, the `cat112` level chart, and the `cont2` quantile bins. The 1% rare-level rule and the 10-bin cuts were for charts. They were not reused as a fitted feature rule.

Andre Miller wrote [`Gate 3.ipynb`](notebooks/SeptemberMilestone/Gate%203.ipynb). That notebook records cardinality for all 116 category fields (1,139 levels), level-to-target tables, and the continuous associations. The strongest pairs are `cont11` with `cont12` (about 0.994), `cont1` with `cont9` (about 0.930), and `cont6` with `cont10` (about 0.883). No field was dropped because a chart looked sparse or two fields moved together. The labels stay anonymous, so an association is not a named cause of loss.

Nevaeh Dickerson assembled those tables and figures into the [September Gate 4 bundle](artifacts/september/gate4-september-milestone-reproducible-project/) and the [September report](artifacts/september/gate4-september-milestone-reproducible-project/handoff/september_report.md).

## 3. Validation design

Matthew Tan wrote [`OctoberGate1.ipynb`](notebooks/OctoberMilestones/OctoberGate1.ipynb): the modeling contract, the evaluation rule, and the frozen split. With `random_state=1`, the 188,318 claims are 131,822 training (70%), 28,248 validation (15%), and 28,248 test (15%). Validation is the partition that compares models and names the winner. The test partition is reserved for the final check and is not used to rename the model. The same seed stays in place when a score looks unfavorable. Nevaeh Dickerson saved that membership in the [October Gate 1 bundle](artifacts/october/gate1-issue-reproducible-project/), including [`gate1_partition_manifest.csv`](artifacts/october/gate1-issue-reproducible-project/splits/gate1_partition_manifest.csv).

## 4. Preprocessing and baselines

Andre Miller wrote [`October_Gate_2.ipynb`](notebooks/OctoberMilestones/October_Gate_2.ipynb): the reproducible constant baselines and the leakage-safe inputs. The training mean and the training median are computed on the 131,822 training claims only, then scored on the 28,248 validation claims ($1,978.40 and $1,827.31). Continuous fields are filled with the training median and left unscaled, because the tree models do not need rescaling. Category fields are filled with the training mode and one-hot encoded, with unseen levels ignored. Those rules are fit on training claims only. The pipeline is [`training_preprocessor.py`](artifacts/october/gate4-october-milestone-reproducible-project/preprocessing/training_preprocessor.py). Later model folds clone that preprocessor and refit it inside the training rows for that fold.

## 5. Modeling

Nevaeh Dickerson wrote [`October_Gate_3.ipynb`](notebooks/OctoberMilestones/October_Gate_3.ipynb). Both models train only on the 131,822 training claims. Settings are chosen by 5-fold cross-validation inside that training partition. The validation claims are scored once after the settings are chosen.

The first fits use `random_state=1`. The random forest uses 100 trees, depth 12, and at least 20 claims per leaf. XGBoost trains on absolute error, with 200 trees, depth 6, and learning rate 0.1. Those first validation scores are about $1,291.59 (forest) and $1,171.72 (XGBoost).

The searches keep 5-fold cross-validation as the score inside the search. XGBoost tries 8 combinations: a tree cap of 100 or 200, depth 4 or 6, and learning rate 0.05 or 0.1, with early stopping. The chosen settings are learning rate 0.1, depth 6, and a cap of 200, and early stopping kept all 200 trees (5-fold MAE about $1,164.20, validation MAE $1,170.49). The forest tries 4 combinations: a tree cap of 100 or 200 and depth 8 or 12, with at least 20 claims per leaf and early stopping. The chosen settings are depth 12 and a cap of 200, and early stopping kept 140 trees (5-fold MAE about $1,284.68, validation MAE $1,291.53). The early-stopping slice is 10% of the rows already passed to that fit. It is not the validation partition and not the test partition.

## 6. Evaluation

Nevaeh Dickerson scored the finished models on the 28,248 validation claims and, separately, on the 285 high-loss validation claims. The high-loss cut is the training 99th percentile, $14,017.41. Tuned XGBoost has the lowest MAE on the full validation set, so it is the winning model. The tuned forest is closer on those 285 expensive claims ($8,887.79 versus $9,220.45). That slice is context beside the overall score. It does not change the winner. The 28,248 test claims have not been scored. The [November handoff](artifacts/october/gate4-october-milestone-reproducible-project/handoff/november_handoff.md) says to score the training mean, the training median, the tuned forest, and tuned XGBoost once on those claims, and to leave the winner as the XGBoost search.

## Where the work lives

- October write-up: [`october_report.md`](artifacts/october/gate4-october-milestone-reproducible-project/handoff/october_report.md)
- Charts with the first fits included: [`validation_model_comparison_with_baselines.png`](artifacts/october/gate3-issue-reproducible-project/figures/validation_model_comparison_with_baselines.png), [`high_loss_mae_comparison_with_baselines.png`](artifacts/october/gate3-issue-reproducible-project/figures/high_loss_mae_comparison_with_baselines.png)
