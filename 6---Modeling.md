### Modeling

The correlated features were dropped and a new processed dataframe with the remaining features. Sci-kit learn's min max scaler was used to scale the values of each feature. No imputation was required since the dataframe did not contain any NaNs. The response variable was encoded also and the Year column was added for the train test validation split. The training data was assigned to games played from 2007-2010. The data for 2011 was assigned as the holdout set. The year column was then dropped. Each model was trained although hyper parameter tuning was done performed for random forest, lda, and svm. An ROC area under the curve was calculated for each model. The following were the test results as well as the score.

#### Logistic Regression
Accuracy: 0.52

ROC AUC Score: 0.540

#### Random Forest
Accuracy: 0.521

ROC AUC Score: 0.534

#### Linear Discriminant Analysis
LDA
Accuracy: 0.528

ROC AUC Score: 0.539

#### Support Vector Machines
SVM
Accuracy: 0.535

ROC AUC Score: 0.537

The scores for each model indicates an insignificant predictive power for each model with an average of 0.52 for all four models. The SVM model showed a higher accuracy while logistic regression had a better AUC. 

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_lr.png" alt="drawing" width="700"/>

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_rf.png" alt="drawing" width="700"/>

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_lda.png" alt="drawing" width="700"/>

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/cm_svm.png" alt="drawing" width="700"/>


<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/roc_curve.png" alt="drawing" width="700"/>
