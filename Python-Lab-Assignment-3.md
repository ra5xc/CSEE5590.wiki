###  Question 1
Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis.


In this problem I have used wine dataset to analyze the LDA and logistic regression. 
LDA is a supervised dimensionality reduction method. It is used to extract new independent variable which is used to separate the dependent variable of most classes. 

In this we will deal with classification problem and will use logistic regression to solve the classification problem.

Since in this dataset we have 13 dimensions. So LDA will be used to reduce the dimensionality and get 2 independent variable that explain the most variance and then logistic regression is applied.
If the predictors are multivariate Gaussian, LDA is optimal whereas logistic regression is semi-parametric as they make weaker assumptions about the predictors. When the dependent variable has more than one category, LDA is applied.

Logistic regression is more robust to gross outliners because it relies on fewer assumptions where as LDA is not. As LDA uses more information about the data, it tends to estimate the parameters more efficiently as compare to logistic regression
On the other hand, LDA is not robust to gross outliers.  Because logistic regression relies on fewer assumptions, it seems to be more robust to non-Gaussian type of data.


