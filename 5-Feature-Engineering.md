### Data Loading
The data was loaded to python using pymysql. The local date and year columns were initially dropped. The dataframe was then checked for nulls which resulted to zero for each column. The column 'win_lose' was assigned as the response and a list was created for the predictors. A dictionary was also created for each predictor and its corresponding data type (i.e categorical or continuous). Initial EDA was performed using the head, tail and describe functions. 


### Feature Engineering
The explore predictive features, a class called plotter was called which plots each predictor based on its data type as well as the response. A function called binnedmeanresponse was called after to create the binned difference mean of response plot of each predictor. The predictors where then ranked using Sci-kit learn's Random Forest Classifier called to fit the data with 'win_lose' as the response. The response was label encode prior to regression. The classifier's feature of importance attribute was called to get the rankings of each predictor (how well it predicts or classify the response). Although the response is a boolean, stats model's OLS regression was called to regress the predictors against the response to retrieve the t and p values of each predictor. The result was then exported as an html table.

Results indicate that the starting pitcher's average strikeout over 50 games was the highest ranked predictor with a t-value at six and a p value at 0.0e-4. The scatter plot shows an obvious slope. The violin plot of the predictor show a slight class separation between the two response outcomes. The binned difference mean of response shows a higher valued difference in the left side of the plot. The same can be said for the plots of KBB and FIP which ranked under the strikeout over 50 games. The team batting strike over atbat was ranked fourth although it has a t value of 0.8 and a p value at 0.4. Its linear regression plot shows an almost flat line although its plot shows some slight separation but the 


### Correlation Matrix
