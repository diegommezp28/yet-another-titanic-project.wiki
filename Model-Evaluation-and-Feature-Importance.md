# Model Evaluation
The titanic dataset, originally, does not have testing labels (since it was for a kaggle competition) so we can not use that to test our model's performance. Instead i used Repeated Cross Validation to evaluate our model's performance across a different set of metrics. The number of folds were 7 while the number of repeats were 2. The metrics that i evaluate for each train and test set of the cross validation were: accuracy, true_label_f1_score, false_label_f1_score, weighted_f1_score. Here is a summary of the mean and standard deviation of such metrics after the cross validation (with two significant digits):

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
There are some really interesnting features in our pipeline which helped obtained the aforementioned metrics, like the title of each passanger (Cpt for the captain, Mr., Sr., etc), the size of the family based on the number of siblings/spouses and children/parents, the first ticket a cabin letter (which may correlate with scape routes inside the ship)and many more. So, how can we know which of these features play a bigger role in the performance of our model, well, i ran the 2 main classical strategies for analyzing feature importance: permutation importance and Random Forests feature importance (MDI: Mean Decrease in Impurity). Here are the results:

### MDI:
![image](https://github.com/diegommezp28/yet-another-titanic-project/assets/47110686/a52d9bd4-6b8b-479b-a80f-f73cedb7d11a)

### Permutation Importance
![image](https://github.com/diegommezp28/yet-another-titanic-project/assets/47110686/a8097a46-4df9-478e-b9fd-54f9e42c7c8b)

We can see that the most important features are related with 2 things, the societal status of the person (the fare he paid and if it was called a sir), and the age and gender of the person (which gives even more value to the famous 'women and children first'). So this is basically what we would have expected before doing our analysis.


***
### info:
source: [evaluation notebook](https://github.com/diegommezp28/yet-another-titanic-project/blob/main/notebooks/model_evaluation.ipynb)

The titanic dataset is quite famouse, and there are a ton of solutions for it. In my case, i heavily base my solution on the one from [ZLATANKREMONIC](https://www.kaggle.com/code/zlatankr/titanic-random-forest-82-78) who designs some really nice features for the model, although i changed the way some of then are computed. 

