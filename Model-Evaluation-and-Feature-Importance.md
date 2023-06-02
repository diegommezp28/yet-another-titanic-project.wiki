# Model Evaluation
The titanic dataset, originally does not have testing labels (since it was for a kaggle competition), so we can not use that to test our model's performance. Rather i used Repreated Cross Validation to evaluate our model performance across a different set of metriccs. The number of folds were 7 while the number of repeats were 2. The metrics that i evaluate for each train and test set of the cross validation were: accuracy, true_f1_score, false_f1_score, weighted_f1_score. Here is a summary of the mean and standard deviation of such metrics after the cross validation (with two significat digits):

**Training Sets Metrics**
|    Metric   | Mean | STD  |
|:-----------:|:----:|------|
|   Accuracy  | 0.92 | 0.01 |
|   True_F1   | 0.89 | 0.01 |
|   False_F1  | 0.93 | 0.00 |
| Weighted_F1 | 0.92 | 0.01 |


**Testing Sets Metrics**
|    Metric   | Mean | STD  |
|:-----------:|:----:|------|
|   Accuracy  | 0.83 | 0.03 |
|   True_F1   | 0.76 | 0.04 |
|   False_F1  | 0.87 | 0.03 |
| Weighted_F1 | 0.83 | 0.03 |

We can confirm that the models performs quite good across all the metrics, also the small standar deviation assures the robustness of our model.

# Feature Importance



***
### info:
source: [evaluation notebook](https://github.com/diegommezp28/yet-another-titanic-project/blob/main/notebooks/model_evaluation.ipynb)

The titanic dataset is quite famouse, and there are a ton of solutions for it. In my case, i heavily base my solution on the one from [ZLATANKREMONIC](https://www.kaggle.com/code/zlatankr/titanic-random-forest-82-78) who designs some really nice features for the model, although i changed the way some of then are computed. 

