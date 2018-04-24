the full code can be found [here](https://github.com/ra5xc/CSEE5590/tree/master/Assignment%205/code)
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
It reads the flow event files containing the data summary generated while running the tensorflow.
### Sentence Classification in Convolutional Neural Networks
CNN was originally invented for use in computer vision and its model has subsequently been shown effective for NLP, achieving brilliant results in parsing semantic, modelling of sentence, query retrieval searches.
# OBJECTIVES
In this assignment, we need to implement Text Classification with CNN model. The dataset used here is sentence polarity dataset. Once the algorithm is modeled, we show the graph in Tensor Board which is then followed by the accuracy and the loss result. The hyperparameter are changed and the comparisons and the analysis are also shown. 

# APPROACHES/METHODS/WORKFLOW
### Workflow 
Load Data, ParametersPrepare for classification built the vocublary split the training and testing data Train the modelgenerate batches and run the training iterations test the model

So first the positive and the negative sentences are loaded using the raw data files which is cleaned up in the next step. Following which  each sentence pads to max length of the sentence. After that a vocabulary index is build and each word is mapped to an integer whose length is varied between 18765 and 0.  Hence each sentence is converted to a vector of integers.

The following steps are used for defining the CNN model


Fetch the training labelled data consisting of positive sentiment sentence and negative sentiment sentence which is then processed to a vector sets which are split randomly into sets of training and testing
Now the network architecture needs to be trained which would be used to train the data. For this the placeholders needs to be set for the output and the input of the network which is followed by defining the layers which includes the first layer and   embedding layer. The convolution on the ordered embedded vectors words is performed by the next layer in the network by the use of multiple sizes of the vector sliding over 5, 4 or 3 words at once. Each convolution is followed by a layer of max-pool for extracting the most significant elements and changing them into feature vector. As the pooling and the convolution filter results in producing tensors of changing shapes, a layer needs to be created followed by result concatenation of the layer to a bigger feature vector. Then the regularization dropout is added resulting in fraction of neurons being disabled randomly which ensures the model overfitting does not occur. The co-adapting of the neurons is prevented by this. 
Finally, a fully connected layer is added for non-linearity to the model. Then the resulting output of the layer is classified using a softmax function which yields a result between 0 and 1.

### The Model
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%205/2.png)
The words are inserted into low-dimensional vectors by the principal layers. By utilizing the different channel sizes, the convolution is performed by the following layers over the implanted word vectors. For instance, 3,4 or 5 words sliding at once. Follwing steps include max-pooling the consequences of the CL to a long element vector, which includes dropout regularization, including the group outcome utilizing a softmax layer.
In this work, the embedding is learnt from scratch


To permit different hyperparameter designs our code design has been put into the TextCNN class, producing  model diagram in  init work.

To instantiate the class we at that point pass the accompanying contentions::
self, lenght_of_sentense, number_of_class, size_of_the_vocublary,size_of_the_embedding, size_of_the_file, number_of_the_filters
The length_of_sentense is used to pad the sentences to same length.
Number_of_classes is the the classes we need to have in the output layer.
Size_of_the_vocublary defines the what size our vocabulary needs to be which is needed for the definition of the embedding layer having the shape.
The dimensionality of the embedding is defined by the size_of_the_embedding.
The words which needs to be in the covered in the convolution filters is defined by the filter size. And the number of filters per filter size is defined by no_of_filters

### Input Placeholders
We begin by characterizing the info information that we go to our system:

 
tf.placeholder emblems the adjustable  placeholder that  nourishes to the system during the preparation execution or testing time.
Second contention is the state of the information tensor. None implies that  length of measurement could be anything. For our situation, the main measurement is the group size, and utilizing None enables the system to deal with subjectively estimated clusters. 

The likelihood of a neuron being kept to  dropout layer is additionally a contribution to the system since we empower dropout just amid preparing.
### Layer of Embedding
The primary layer we characterize is the inserting layer, mapping vocabulary word lists to low-dimensional vector portrayals. It's basically a query table that is gained from information.

 

Tf.device is used for forcing any operation on CPU instead GPU. Tensorflow usually tries to force the GPU operation upon availability. Embedding  lacks GPU support and an error is produced.
Tf.name_scope is used for creation of new scope uder the name “embedding”. It is used for adding every operations to a top node “embedding” for a nicer hierarchy while visualization in tensorboard.
W defined the matrix of embedding learnt from training. Using a random distribution it is initialized. The embedding operation is performed by the embedding lookup function resulting in 3-d shape of tensor.

### Max-Pooling and Convolution Layers
Presently we have prepared to fabricate the convolutional layers took after by max-pooling. Keep in mind that we utilize channels of various sizes. Since every convolution needs to produce tensors of various shapes repetition needs to be done through them, make a layer for every one of them, and afterward blend the outcomes into one major component vector.

 
Wegt is the matrix filter while the nonlinearity application to the convolution layer is h. The sliding is done by each filter over the embedding. The words covered may vary.

### Dropout Layer
Dropout is by far the most well-known strategy for regularizing the cns. The thought behind the dropout is straightforward. The dropout layers stochastically "incapacitates" a small amount of the neurons. This keep the neuron from co-adjusting and constrains them to learn independently valuable highlights. The division of neurons we keep empowered is characterized by the dropout keep probability contribution to our system.
### Predictions and Scores
Utilizing the component vector from the max-pooling (with the dropout connected) we can create the expectations by completing a network duplication and picking the class with the most astounding score. We could likewise apply the softmax capacity to change over crude scores into the standardized probabilities, yet that wouldn't change the last forecasts.
### Loss and Accuracy
Utilizing our scores we can characterize the misfortune work. The misfortune is an estimation of the mistake our system makes, and our objective is to limit it. The standard misfortune work for order issues it the cross-entropy misfortune.
### Training Procedure
Before we characterize the preparation methodology for our system we have to see a few nuts and bolts about the TensorFlow utilizations Sessions & Graphs. 
In the TensorFlow, Session is where we’r  executing chart activities, and it contains state about  lines and variables. Every session works on a solitary diagram. On the off chance that you don't expressly utilize a session while making factors and activities you are utilizing the present default session made by TensorFlow. We can modify the default session through executing summons inside a session.as_default() piece (see beneath). 

The Graph contains activities and tensors. You can utilize numerous diagrams in your program, yet most projects just need a solitary chart. You can utilize a similar diagram in various sessions, however not numerous charts in a single session. TensorFlow dependably makes a default chart, yet you may likewise make a diagram physically and set it as the default, as we do underneath. Expressly making sessions and diagrams guarantees that assets are discharged legitimately when you never again require them.
### Summaries
TensorFlow has an idea of a summaries,, which enable you to monitor and imagine different amounts amid preparing and assessment. For instance, you most likely need to monitor how your misfortune and precision advance after some time. You can likewise monitor more unpredictable amounts, for example, histograms of layer actuations. Rundowns are serialized items, and they are composed to circle utilizing a SummaryWriter.
### Checkpointing
Another TensorFlow element we commonly need to utilize is checkpointing – sparing the parameters of the model to reestablish them later on. ‘
Checkpoints can be utilized to keep preparing at a after point, or to pick the most favorable parameters setting by utilizing early halting. Checkpoints are made utilizing a Saver question.
# DATASET/PARAMETERS
The dataset used here is sentence polarity datset.
* rt-polarity.pos which contains 5331 positive snippets
* rt-polarity.neg which contains 5331 negative snippets

Every line in these two records relates to a solitary scrap (generally containing about one single sentence); all labels are down-cased. The analysis was implemented on movie reviews data. 


### Hyperparameters used are below:
Embeddìng  Sìze = 12
Filter size of the string of 3, 4, ând 5
Total filter number = 12
Probability of the dropout keep = 0.5
Rate of Learning = 0.01

Parametrs for training 
Each batch size= 50
Epoch numbers in total  = 100
Evaluation Validation = 50
Evaluation Checkpoint = 50
Checkpoint Numbers=6
# Tensor Board 
### Results
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%205/g1.png)
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%205/g2.png)
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%205/g3.png)
![](https://github.com/ra5xc/CSEE5590/blob/master/Assignment%205/g4.png)
The accuracy and loss for the hyper parameters described above are 1 and 0.00192.

The learning rate is used for tuning the training for deep neural networks. It can be considered as the hyper-parameter which is most important.  As the learning rate increases the loss increases and the accuracy decreases.
Which means lower the learning rate, more reliable will be the training. However, the optimization will take more time.High learning rate may not be able to converge or diverge the training. Which means the the optimizer will overshoot the minimum and the loss is worse when the weight change is so big.
To achieve an optimal learning rate, the datasets need to trained from a low learning rate and learning rate should be gradually increased for every batch. The learning rate and the loss should be recorded and plotted for every batch.Then a point needs to be selected on  the graph which would represent the fastest decrease in the loss. In this way the optimal learning rate is found.






