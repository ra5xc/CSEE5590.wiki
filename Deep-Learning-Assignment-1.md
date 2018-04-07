## INTRODUCTION
Deep learning is a way of creating a model wherein the model learns to perform human-like tasks related to speech, sound or images. By setting up basic parameters related to the data, it trains the machine to perform a self-learning by pattern recognition using layer processing. Using Deep Learning an accuracy of 99.7% can be achieved.
Deep learning is laying the foundation of Artificial Intelligence (AI). Using the techniques of deep learning the ability to classify, recognize, describe and detect has been improved. Siri, Alexa, Cortana, chatbots systems are being powered, in part, by deep learning
Logistic Regression is a statistical Binary Classification method for data analyzation which has one or more independent variables determining an outcome. It predicts a binary outcome for a set of independent variables.

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Screen%20Shot%202018-04-06%20at%207.16.25%20PM.png)
## OBJECTIVE
In this assignment, we need to implement logistic regression. The dataset which has been used for this problem in MNIST datasets which consists of handwritten digits. It has 60000 examples of training datasets and 10000 examples of test set. After the logistic regression is applied, the graph is shown in Tensor Board. After that the results have been compared and analyzed by changing the different hyper parameters.

## APPROACHES/METHODS AND WORKFLOW
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Screen%20Shot%202018-04-06%20at%207.13.39%20PM.png)

### Parameters for logistic regression
* Learning rate: This hyper parameter guides the optimizer by determining rate of change of the weights and the coefficients. Low learning rate means the training is more reliable, but the optimization time would be more as the steps would be small. Contrary to this, high learning rate means non-convergence or divergence of the training. Here the loss is worse as the optimizer exceeds the minimum.
* Epoch is the number of iterations for training the model i.e. the number of iterations for the algorithm. The more the number of training epochs, the better would be the local minimum.
* Batch size indicates the number of training samples used in each iteration. Larger the batch size, the more accurate will be the estimate of the gradient and vice-versa.
## DATASETS
The dataset used for this problem is MNIST dataset.
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Screen%20Shot%202018-04-06%20at%207.20.27%20PM.png)