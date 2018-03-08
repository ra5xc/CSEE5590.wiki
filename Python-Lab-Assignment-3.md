## Question 1
Pick any dataset from the dataset sheet in class sheet and make one prediction model using your imagination with Linear Discriminant Analysis.
***



In this problem I have used wine dataset to analyze the LDA and logistic regression. 
LDA is a supervised dimensionality reduction method. It is used to extract new independent variable which is used to separate the dependent variable of most classes. 

In this we will deal with classification problem and will use logistic regression to solve the classification problem.

Since in this dataset we have 13 dimensions. So LDA will be used to reduce the dimensionality and get 2 independent variable that explain the most variance and then logistic regression is applied.
If the predictors are multivariate Gaussian, LDA is optimal whereas logistic regression is semi-parametric as they make weaker assumptions about the predictors. When the dependent variable has more than one category, LDA is applied.

Logistic regression is more robust to gross outliners because it relies on fewer assumptions where as LDA is not. As LDA uses more information about the data, it tends to estimate the parameters more efficiently as compare to logistic regression
On the other hand, LDA is not robust to gross outliers.  Because logistic regression relies on fewer assumptions, it seems to be more robust to non-Gaussian type of data.
***
## Question 2
Implement  Support Vector Machine classification, 
* Choose one of the dataset using the datasets features in the scikit -learn
* Load the dataset
* According to your dataset, split the data to 20% testing data, 80% training data(you can also  use any other number)
* Apply SVC with Linear kernel
* Apply SVC with RBF kernel
* Report the accuracy of the model on both models separately and report their differences if  there is
* Report your view how can you increase the accuracy and which kernel is the best for your  dataset and why
***
For this problem I have used Social_Network_Ads dataset which comprises of User ID, Gender, Age, Estimated Salary and Purchased fields.
So here we need to import the datasets, then split the data into testing and training. Make 2 classifiers for linear kernel and rbf kernel. And finally calculate the accuracy.
***



## Question 3
 Write a program to take an Input file. 
Use the simple approach below to summarize a text file:
* Read the file
* Using Lemmatization, apply lemmatization on the words
* Apply the bigram on the text
* Calculate the word frequency  (bi-gram frequency) of the words (bi-grams)
* Choose top five bi-grams that has been repeated most
* Go through the original text that you had in the file
* Find all the sentences with those most repeated bi-grams
* Extract those sentences and concatenate
***
First, we need to open the input file and read it. Then lemmatization will be done followed by bigram. Then we will use counter to find the frequency of bigrams. After finding the top 5 bigrams, we will look for the most frequent bigram in the input file. Finally, those sentences would be concatenated and printed.
***


## Question 4
Report your views on the k nearest neighbor algorithm when we change the K how it will affect the accuracy. Provide a good justification about the changes of the accuracy when we change the amount of K.
For example: compare the accuracy when K=1 and K is a big number like 50, why the accuracy will change
***

For this question we first need to write a code for k nearest neighbor. Then we need to test the accuracy by changing the values of k. I have tested the accuracy for both without and with cross validation. For without cross validation the k range is from 1 to 150 whereas for cross validation it ranges from 1 to 120. 
***

The complete report along with the codes can be found [here](https://github.com/ra5xc/CSEE5590/tree/master/Assignment%203)
