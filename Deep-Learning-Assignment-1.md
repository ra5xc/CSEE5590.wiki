The code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/dl_a1.py)
## INTRODUCTION
Deep learning is a way of creating a model wherein the model learns to perform human-like tasks related to speech, sound or images. By setting up basic parameters related to the data, it trains the machine to perform a self-learning by pattern recognition using layer processing. Using Deep Learning an accuracy of 99.7% can be achieved.
Deep learning is laying the foundation of Artificial Intelligence (AI). Using the techniques of deep learning the ability to classify, recognize, describe and detect has been improved. Siri, Alexa, Cortana, chatbots systems are being powered, in part, by deep learning

Logistic Regression is a statistical Binary Classification method for data analyzation which has one or more independent variables determining an outcome. It predicts a binary outcome for a set of independent variables.

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Screen%20Shot%202018-04-06%20at%207.16.25%20PM.png)

## OBJECTIVE
In this assignment, we need to implement logistic regression. The dataset which has been used for this problem in MNIST datasets which consists of handwritten digits. It has 60000 examples of training datasets and 10000 examples of test set. After the logistic regression is applied, the graph is shown in Tensor Board. After that the results have been compared and analyzed by changing the different hyper parameters.





## APPROACHES/METHODS AND WORKFLOW

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Screen%20Shot%202018-04-06%20at%207.13.39%20PM.png)









* Importing the libraries and downloading the dataset
 
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Picture1.png)

* Extracting and loading the dataset to folder data. One hot vector is being used for each label here.

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Picture2.png)

* Defining the parameters for logistic regression
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/3.png)
* * Learning rate: This hyper parameter guides the optimizer by determining rate of change of the weights and the coefficients. Low learning rate means the training is more reliable, but the optimization time would be more as the steps would be small. Contrary to this, high learning rate means non-convergence or divergence of the training. Here the loss is worse as the optimizer exceeds the minimum. 
* * Epoch is the number of iterations for training the model i.e. the number of iterations for the algorithm. The more the number of training epochs, the better would be the local minimum.
* * Batch size indicates the number of training samples used in each iteration. Larger the batch size, the more accurate will be the estimate of the gradient and vice-versa.

* The next step is to create the placeholders for features and labels

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/4.png)

The shape of each image in the dataset is 784 (28X28). So, for each image, a tensor of 1X784 will be used. As each image would be represented by integer, there would be 10 classes for each image (0-9).

* Defining the weights and the bias.
  
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/5.png)

* Constructing the model

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/6.png)

Here Softmax regression/Multinomial logistics regression is used to predict the model. It is used in cases where multiple classes are to be handle. It makes the digit easily differentiable by normalizing the logit score. The Softmax function is defined by the function:

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/7.png)

The c_function indicates the cross-entropy function. 

  ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/8.png)

It is used for logarithmic computation for each element of y. After which each element of y is multiplied with tf.log of the softmax.
The optimizer function is used for initialization of the Optimizer. It is used to implement the gradient descent algorithm. The cross-entropy function is called here as a parameter and is minimized by the minimize () method. It comprises of computer_gradients() and apply_gradients() methods.
* The below codes are used for evaluation of the model and testing if the label was prediction correctly. tf.argmax(prediction,1)  function is used to get the index along with some axis for the highest entry in the tensor. So it gives the label which is most suited according to the algorithm where as tf.argmax(y_placeholder,1) is used for prediction of the label whether it matches or not.

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/9.png)
 

* The below code is used for training the dataset. Then the variables are initialized, and the training cycle is run. It loops over all the batches and the optimization and the loss is calculated for each batch size. Then the average of the loss is calculated, and the values of each epoch step is displayed.

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/10.png)

* The below code is used for testing the model and then calculates the accuracy of the model and print the accuracy.

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/11.png)





## DATASETS
The dataset used for this problem is MNIST dataset.

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/Screen%20Shot%202018-04-06%20at%207.20.27%20PM.png)


MNIST datasets consists of handwritten digits. It has 60000 examples of training datasets and 10000 examples of test sets.
Each of the image in the MNIST database is labeled by integer which is used for benchmarking the performance of the ML algorithms.
For teaching the algorithm to predict the integer labels, the training set is used whereas to check the accuracy of the designed algorithm, the testing set is used.  Using Deep Learning an accuracy of 99.7% can be achieved.


## PARAMETERS
The parameter used for this problem are
* learning_rate (0.1)
* training_epochs (150)
* batch_size (100)

Learning rate: This hyper parameter guides the optimizer by determining rate of change of the weights and the coefficients. Low learning rate means the training is more reliable, but the optimization time would be more as the steps would be small. Contrary to this, high learning rate means non-convergence or divergence of the training. Here the loss is worse as the optimizer exceeds the minimum. 
Epoch is the number of iterations for training the model i.e. the number of iterations for the algorithm. The more the number of training epochs, the better would be the local minimum.
Batch size indicates the number of training samples used in each iteration. Larger the batch size, the more accurate will be the estimate of the gradient and vice-versa.

## EVALUATION 

TensorBoard Graph

 
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/12.png)

 
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/13.png)

### Results
The accuracy comes out to be 87.87%
 	 
 	 



Different sets of simulation were run for a batch size of 100.  The learning rate controls the adjustment of the weights of the network wrt the loss gradient. Keeping the learning rate fixed and changing the training epocs the accuracy increases. The right number of epoch for this dataset is 150 as this gives the maximum accuracy.

The second set of results shows the variance of learning rate with Epocs of 50 and 150. As we can see from the results that the maximum accuracy is 87.73% which is obtained with learning rate of 0.1 and epoc of 150.
DISCUSSION
### EFFECT OF LEARNING RATE
There is no right number of Epochs. It varies for different datasets and is dependent on the diversity of the data. The learning rate effects the data in terms of how fast the model will converge to a local minimum which is would give the best accuracy. The figure below shows the how various learning rates effect the convergence of a model.
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/14.png)
The figure below is the plot of the leaning rate (log) vs the loss. The graph shows that with the increase of the learning rate, there comes a point where the loss stops to decrease and starts increasing. Which is the same behavior observed in the simulation results with learning rate of 0.0001.


![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/15.png)

### EFFECT OF EPOCH
With the increase in the number of the epochs, weight change in the neural network increases which results in the curve going from under fitting to optimal to overfitting.
The behavior is shown in the below graph
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%204/images/16.png)
**The batch size was kept the same as with the given dataset changing the batch size did not affect the accuracy of the algorithm

### CONCLUSION
In this assignment we implemented the logistic regression using tensor flow. The tensorboard graph was presented. The model was evaluated and compared by changing different parameters. The effects of learning rate with respect to the loss and effect of epoch with respect to the weight change was discussed. The maximum accuracy of 87.73% was achieved using epoch of 150 and learning rate of 0.1.

## REFERENCES
https://towardsdatascience.com/understanding-learning-rates-and-how-it-improves-performance-in-deep-learning-d0d4059c1c10
https://towardsdatascience.com/epoch-vs-iterations-vs-batch-size-4dfb9c7ce9c9
https://www.sas.com/en_us/insights/analytics/deep-learning.html
https://towardsdatascience.com/machine-learning-part-3-logistics-regression-9d890928680f
