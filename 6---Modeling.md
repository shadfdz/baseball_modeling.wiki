### Modeling

The correlated features were dropped and a new processed dataframe with the remaining features. Sci-kit learn's min max scaler was used to scale the values of each feature. No imputation was required since the dataframe did not contain any NaNs. The response variable was encoded also and the Year column was added for the train test validation split. The training data was assigned to games played from 2007-2010. The data for 2011 was assigned as the holdout set. The year column was then dropped. Each model was trained although hyper parameter tuning was done performed for random forest, lda, and svm. An ROC area under the curve was calculated for each model. The following were the test results as well as the score.

### Performance Metrics

#### Statistics

True Positive (TP): Predicted win that is an actual wins
True Negative (TN): Predicted loss that is an actual losses
False Positive (FP): Predicted win that is actually a loss
False Negative (FN): Predicted loss that is actually a win
Sensitivity or True Positive Rate (TPR): TP / (TP + FN)
Specificity or True Negative Rate (TNR): TN / (TN / FP)
False Positive Rate (FPR): 1 - Specificity

#### Precision

Since we have a limited betting budget, we want to use precision to minimize our false positive rate.

Precision = TP / (TP + FP)

#### AUC 

There is a trade of between the TPR and the FPR. An excellent would have a high TPR and a low FPR. The receiver operating characteristic curve (ROC) shows the relationship between the two metrics at varying probability threshold of the win class. The area under the ROC curve indicates how well the model is discriminating between the win and loss classes

### Results

| Model | Precision | AUC |
| --- | ----------- | ---- |
| Logistic Regression | 0.524 | 0.534 |
| Random Forest | 0.524 | 0.534 |
| LDA | 0.527 | 0.539 |
| SVM | 0.529 | 0.537 |


The scores for each model indicates an insignificant predictive power for each model with an average of 0.52 for all four models. The SVM model showed a higher accuracy while logistic regression had a better AUC. 

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_lr.png" alt="drawing" width="700"/>

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_rf.png" alt="drawing" width="700"/>

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_lda.png" alt="drawing" width="700"/>

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_svm.png" alt="drawing" width="700"/>


<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/roc_curve.png" alt="drawing" width="700"/>
