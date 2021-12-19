### Data Loading
The data was loaded to python using pymysql. The local date and year columns were initially dropped. The dataframe was then checked for nulls which resulted to zero for each column. The column 'win_lose' was assigned as the response and a list was created for the predictors. A dictionary was also created for each predictor and its corresponding data type (i.e categorical or continuous). Initial EDA was performed using the head, tail and describe functions. 


### Feature Engineering
The explore predictive features, a class called plotter was called which plots each predictor based on its data type as well as the response. A function called binnedmeanresponse was called after to create the binned difference mean of response plot of each predictor. The predictors where then ranked using Sci-kit learn's Random Forest Classifier called to fit the data with 'win_lose' as the response. The response was label encode prior to regression. The classifier's feature of importance attribute was called to get the rankings of each predictor (how well it predicts or classify the response). Although the response is a boolean, stats model's OLS regression was called to regress the predictors against the response to retrieve the t and p values of each predictor. The result was then exported as an html table.


<blockquote class="imgur-embed-pub" lang="en" data-id="a/7WSlrpW" data-context="false" ><a href="//imgur.com/a/7WSlrpW"></a></blockquote><script async src="//s.imgur.com/min/embed.js" charset="utf-8"></script>