# INTRODUCTION
Deep Learning can be defined as machine learning subfield which is used for algorithms related to function and structure of the brains.
It’s a class of techniques and methods which is used to employ artificial neural networks of many layers with richer and better functionality.
Feed forward networks with pooling and convolution layers are the major classes of dnn. Notion of sequence is not present and the outputs and the inputs are assumed to be independent contrary to the recursive and recurrent networks where the outputs depends on the previous states.
Building a highly accurate text classifier is a very important task as there is an enormous data information which is present in the unstructured datasets. Due to large feature spaces, techniques like logistic regression and svm needs additional performance gains through feature selection. CNN is one direct approach which outperforms the traditional approaches.
CNN can be defined as the neural networks which is connected sparsely to the input layer making each neuron in the corresponding layer responsible for just part of input making is valuable in recognizing the part of the images, for instance.

The basic idea behind CNN is the “moving filter” idea which is passed through the image. Convolution Neural Network (CNN) can be defined as multilayer neural network comprising of multiple layers of convolution followed by layers of fully connectivity. 
Convolutional Neural Networks (CNNs) are made up of neurons and have learning weights and biases. Several inputs are sent to each neuron which calculates a weighted sum over them and then it is passed via and activation function and output is generated. There is loss associated with the whole neural network.
Single or multiple convolutional layers combined together to form a CNN. A number of convolutional and subsampling layers are combined together in CNN model and a connected layer can follow it optionally.

We require three essential parts to characterize a fundamental convolutional organize. 
-	The convolutional layer 
-	The Pooling layer[optional] 
-	The output layer
The basic idea of pooling is the parameter reduction in the network and feature detection robustness.
The steps followed for CNN modelling are:
-	from the raw files load the positive and the negative sentences
-	The text data extracted needs to be cleaned
-	Padding sentence to max length
-	Construct a vocabulary record and guide each word to a whole number

To provide a dense representation and the relative meanings of the words, word embedding is used. It provides improvement to sparse word model representations which is used in a bag of words which are simpler. It uses a class of approached for documents and words by forming a dense vector representation. Word2Vex and GloVe are 2 popular methods of text word embedding. It tailors the model to the specific training dataset instead of being a slower approach.
### TensorBoard
It is tool which is used for computations of enormous deep neural Networks which can be very confusing and very complex. Tensorboard make is very easy to debug, optimize and understand the programs of tensorflow. It can be used for the graph visualization of the tensorflow, plotting the quantitative metrics of the execution graph and also additional data visualization like images passing through it. A fully configured tensorboard is shown below.
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%205/1.png)

