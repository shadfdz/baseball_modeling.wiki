### Data Loading
The data was loaded to python using pymysql. The local date and year columns were initially dropped. The dataframe was then checked for nulls which resulted to zero for each column. The column 'win_lose' was assigned as the response and a list was created for the predictors. A dictionary was also created for each predictor and its corresponding data type (i.e categorical or continuous).


### EDA 
Initial EDA was performed using the head, tail and describe funtions.