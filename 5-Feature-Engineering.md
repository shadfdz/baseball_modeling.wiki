### Data Loading
The data was loaded to python using pymysql. The local date and year columns were initially dropped. The dataframe was then checked for nulls which resulted to zero for each column. The column 'win_lose' was assigned as the response and a list was created for the predictors. A dictionary was also created for each predictor and its corresponding data type (i.e categorical or continuous). Initial EDA was performed using the head, tail and describe functions. 


### Feature Engineering
The explore predictive features, a class called plotter was called which plots each predictor based on its data type as well as the response. A function called binnedmeanresponse was called after to create the binned difference mean of response plot of each predictor. The predictors where then ranked using Sci-kit learn's Random Forest Classifier called to fit the data with 'win_lose' as the response. The response was label encode prior to regression. The classifier's feature of importance attribute was called to get the rankings of each predictor (how well it predicts or classify the response). Although the response is a boolean, stats model's OLS regression was called to regress the predictors against the response to retrieve the t and p values of each predictor. The result was then exported as an html table.

<img src="https://github.com/shadfdz/baseball_modeling/blob/master/images/predictor_plots_metrics.jpg" alt="drawing" width="600"/>

Results indicate that the starting pitcher's average strikeout over 50 games was the highest ranked predictor with a t-value at six and a p value at 0.0e-4. The scatter plot shows an obvious slope. The violin plot of the predictor show a slight class separation between the two response outcomes. The binned difference mean of response shows a higher valued difference in the left side of the plot. The same can be said for the plots of KBB and FIP which ranked under the strikeout over 50 games. 

![violing](https://github.com/shadfdz/baseball_modeling/blob/5072f806e5ac93b8164575ef115324a6c9d0381f/images/win_lose.png)

![scatter](https://github.com/shadfdz/bda696_project/blob/880ddfc59cc99727c180b499cc7f435e2b7e81aa/images/gokpredictve.png)

![bmr_sp_s0](https://github.com/shadfdz/baseball_modeling/blob/master/images/brm_sp50.png)

The team batting strike over atbat was ranked fourth although it has a t value of 0.8 and a p value at 0.4. Its linear regression plot shows an almost flat line although its plot shows some slight separation but the win class has a much large top/bottom span. The team pitching homerun over strikeouts, hits over walks, and single, double, triple over force outs are equally close although sdt_fo has a zero t value indicating that it may not be a good predictor. 

![nonpred](https://github.com/shadfdz/bda696_project/blob/880ddfc59cc99727c180b499cc7f435e2b7e81aa/images/non-predictive.png)

In the bottom of the list, the average rolling home runs was ranked lower although its t value was greater than two. The average team wins over 50 games was also ranked lower but it had a high t-valueat 5. It's binned difference with mean of response plot showed values close to zero. The average score over force outs was also lower in the rank with t value at 1 and p value at 0.17.




### Correlation Matrix
The pearson correlation was calculated between all the predictors since all were continuous variables. Initial glance of the matrix plot showed correlation between multiple features. For starting pitch, SP_whip was dropped since it was correlated to 3 other features and it was much lower in rank and had a higher p value. The starting FIP was also dropped since it was slightly correlated to the KBB. Although the two features were almost ranked the same including the same p and t values, the difference of response bin mean of KBB was better. The feature to base over pitches thrown was also dropped since it had a lower rank and lower t value compared to its correlate. For team pitching, homerun over strikeout, single + double + triple, and average strikeout were also dropped using the same process that was used for the starting pitcher. For Team batting, average homerun and batting average were dropped. 

![corr matrix](https://github.com/shadfdz/bda696_project/blob/880ddfc59cc99727c180b499cc7f435e2b7e81aa/images/corrmatrox.png)


### Brute Force Tables
The brute force tables showed the highly correlated predictors as well as their combined response plot. As expected, some features that were not excellent predictors showed combined response plots that were not promising. Home run hits and average home runs combined response plot showed a poor correlation to the response.  