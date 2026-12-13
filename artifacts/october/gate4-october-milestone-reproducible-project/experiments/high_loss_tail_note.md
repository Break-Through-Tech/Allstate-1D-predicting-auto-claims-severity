# High-loss tail note

The cut is the training 99th percentile of loss, $14,017.41. That slice has 285 validation claims. The other 27,963 validation claims are the remainder.

The high-loss chart compares the training mean, the training median, the forest grid, and the XGBoost grid on those 285 claims. The forest grid's MAE is $8,887.79. The XGBoost grid's MAE is $9,220.45. Both are lower than the training mean, $15,529.25, and the training median, $16,449.18. The grid rows are in the [Gate 3 high-loss table](../../gate3-issue-reproducible-project/comparison/high_loss_tail.csv).

The winning model is the XGBoost grid search. Its overall validation MAE is $1,170.49, lower than the forest grid's $1,291.53. The forest grid is closer on these 285 claims. That slice does not change the winning model.
