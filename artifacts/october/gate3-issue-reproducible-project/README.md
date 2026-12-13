# Gate 3 — Model experiments

Bundle ID: `gate3-issue-reproducible-project`

This folder holds the model experiments, the validation comparison, and the high-loss check.

The winning model is the XGBoost grid search. It has the lowest validation MAE on the 28,248 validation claims, $1,170.49. The search chose a cap of 200 trees, depth 6, a learning rate of 0.1, and `reg:absoluteerror`. Early stopping kept 200 trees. The forest grid's validation MAE on those same claims is $1,291.53. The 285 high-loss claims are a check beside that score. They do not change the winning model.

- `experiments/` — each run, including the grid searches and the iteration that was not refit.
- `comparison/` — the validation MAE table, the high-loss tail, and the reliability note.
- `figures/` — the validation comparison and the high-loss comparison. Each chart shows the training mean, the training median, the forest grid, and the XGBoost grid.
- `review/` — independent reproduction of the comparison and the Gate 3 decision.
