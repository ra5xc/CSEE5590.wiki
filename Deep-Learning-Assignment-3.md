# Introduction 
## Convolutional Neural Network

 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/1.png)
The CNN is comprised of learnable neurons having the capability to learn the bias and the weights. Some input is given to each of the neurons, which follows it non-linearly after performing a dot product. It comprises of four main components

1.	Convolution layer

2.	Pooling Layer 

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/2.png) 
Max Pooling: Filter Size 2X2, stride Size=2

3.	ReLu layer
4.	Fully Connected layer
5.	Loss layer

## RNN (Recurrent Neural Network)
RNN can be defined as a class of ANN where a directed graph is formed along a sequence between the unit allowing exhibition of dynamic temporal behavior in a timely sequence manner. 
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/3.png)

The main idea here is making use of sequential information. The assumption behind tradition NN is that the input and the outputs are independent. This is not a good idea for many tasks. The outputs and the inputs needs to be dependent on each other. In RNN the outputs are dependent on the previous computations. It makes use of memory to store information about the previous outputs. 

## LSTM (Long Term Short Memory)
These can be defined as the building block for RNN. A single LSTM is composed of following units:
1.	Cell
2.	Input gate
3.	Output gate
4.	Forget gate

The cell stores the arbitrary time interval values. The gates behave as convolutional AN by computational activation function using a weighted sum. It stores a value for a shorter or longer period of time. The gates are used for the computation of activation function, mostly using logistics function. To control the flow of new values into the cell, input gate is used. To control how long a value remains in the cell, forget gate is used and the output gate is used to control the cell value which used for output activation computation. 
 
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/4.png)




# Objectives
The objective is to implement Text Classification with CNN model, RNN model and LSTM model. Then the comparison is made among the three models to see which model is best suited to text classification. 
# Dataset
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/5.png)

 The dataset used for this assignment is DBpedia which contains the structured content which is created from the information in the Wikipedia project. 
The datasets contain around 1.68 million training entities and 210,000 testing entities

# Evaluation/Parameters
## Convolutional Neural Network

### Code
Here first we define the hyperparameters followed by loading the data. Then the data is processed and cleaned. After that the data is split to test and find the deviation. Then the model is defined followed by iterating through each epoch to find the accuracy and the loss.
The full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/cnn.py) along with the parameters used:

 
 
 

### Result
accuracy = 0.071428575, global_step = 100, loss = .041722445
Accuracy: 71.42%


## RNN (Recurrent Neural Network)
### Code
Here first we define the hyperparameters. Then we are defining the rnn model where the features, label and modes are passed on as a parameter via the main function. Here the softmax function is used and the accuracy is calculated. We are using AdamOptimizer here for optimization. Then the main function is defined where the testing and the training data is defined, the vocabulary is process, the model is built.

The full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/rnn.py) along with the parameters used.
 
 

 
 
### Result
step 100: accuracy = 0.15714286, global_step = 100, loss = .25194283
Accuracy: 15.71%
 






## LSTM (Long Term Short Memory)

### Code
Here first we define the hyperparameters followed by loading the data. Then the data is processed and cleaned. After that the data is split to test and find the deviation. Then the model is defined where the probability, embedding and batch embedding are specified followed by iterating through each epoch to find the accuracy and the loss.
The full code can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/lstm.py) along with the parameters used:

 
 
 


### Result
Start trainning
Epoch 1 start !
Validation accuracy and loss:  [0.9792857, 0.011568779]
Epoch 2 start !
Validation accuracy and loss:  [0.9787143, 0.0122271255]
Epoch 3 start !
Validation accuracy and loss:  [0.9767143, 0.013624549]
Epoch 4 start !
Validation accuracy and loss:  [0.96914285, 0.014476051]
Epoch 5 start !
Validation accuracy and loss:  [0.52614284, 0.16969249]
Training finished, time consumed :  6474.508635759354  s
start predicting:  
 
Test accuracy : 52.552378 %









# Discussion/Conclusion
## Convolutional Neural Networks vs. Recurrent Neural Networks
(I was really satisfied with the above results, so I ran another code to compare the CNN and the RNN models)
For image classification, we mostly use CNN. Using more than 2 hidden layer greatly increases the performance here. On the other hand, RNN is the network which has memory. Using the LSTM cells, it works very good for handwriting recognition, speech recognition or sentiment analysis.
So, CNN will give us a better performance result as compare to RNN for the same dataset and same problem.

The code used for the comparison can be found [here](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/cnnvsrnn.py)
 





### Results
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/6.png)

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/7.png)
 
CNN is 2.94 faster for 1 Epoch
 
 ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/8.png)

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/9.png)
 
CNN is 2.94 faster for 6 Epoch

  ![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/10.png)

![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%206/11.png)
 
CNN is 2.94 faster for 20 Epoch


CNN gives a better performance for text classification. We can see that the response of RNN and CNN is different to dropout keep values of probability. The accuracy of RNN increases constantly whereas the dropout probability keeps decreasing. However, the behavior of CNN is either completely opposite or there are no significant changes at all. RNN seems to perform better with values less than 0.4 probability.
# References
https://github.com/zackhy/TextClassification
https://github.com/tflearn/tflearn/tree/master/examples
https://github.com/
https://www.tensorflow.org/
https://gist.github.com/ddaskan


