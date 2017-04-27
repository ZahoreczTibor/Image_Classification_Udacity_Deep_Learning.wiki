Welcome to the Image_Classification_Udacity_Deep_Learning wiki!
### Model evaluation and validation [Regression and classification](https://www.youtube.com/watch?v=gmxGRJSKEb0)
### Sentiment Classification & How To "Frame Problems" for a Neural Network by Andrew Trask [github](https://github.com/udacity/deep-learning/blob/master/sentiment-network/Sentiment_Classification_Solutions.ipynb)
### TFLearn: Deep learning library featuring a higher-level API for TensorFlow: TFlearn is a modular and transparent deep learning library built on top of Tensorflow. It was designed to provide a higher-level API to TensorFlow in order to facilitate and speed-up experimentations, while remaining fully transparent and compatible with it.[on github](https://github.com/tflearn/tflearn) 
### Sentiment Analysis Solution with TFLearn: [video part I](Sentiment Analysis Solution), [part II](https://www.youtube.com/watch?v=s7FKYC5Zcm8), [on github I](https://github.com/udacity/deep-learning/blob/master/intro-to-tflearn/TFLearn_Sentiment_Analysis_Solution.ipynb), [on github II](https://github.com/udacity/deep-learning/blob/master/intro-to-tflearn/TFLearn_Digit_Recognition_Solution.ipynb)
### How to Do Sentiment Analysis - Intro to Deep Learning #3 (Siraj Raval) [video](https://www.youtube.com/watch?v=si8zZHkufRY) and [github](https://github.com/llSourcell/How_to_do_Sentiment_Analysis)
### Basic Math behind deep learning ==> [video link](https://www.youtube.com/watch?v=N4gDikiec8E)
### What is a Neural Network?
A neural network is a graph of mathematical functions such as linear combinations and activation functions. The graph consists of nodes, and edges. Nodes in each layer (except for nodes in the input layer) perform mathematical functions using inputs from nodes in the previous layers. For example, a node could represent f(x,y)=x+y, where x and y are input values from nodes in the previous layer.Similarly, each node creates an output value which may be passed to nodes in the next layer. The output value from the output layer does not get passed to a future layer (last layer!) Layers between the input layer and the output layer are called hidden layers.
How to Make a Neural Network - Intro to Deep Learning #2 [video link](https://youtu.be/p69khggr1Jo?list=PL2-dafEMk2A7YdKv4XfKpfbTH5z6rEEj3)
Excellent summary on the nature of the code [link](http://natureofcode.com/book/chapter-10-neural-networks/)
in Python code [link](https://iamtrask.github.io/2015/07/27/python-network-part2/)
### Intro Tensorflow: TensorFlow Neural Network Lab [github link](https://github.com/udacity/deep-learning/blob/master/intro-to-tensorflow/intro_to_tensorflow.ipynb) and video[link](https://www.youtube.com/watch?v=4urPuRoT1sE&index=4&list=PL2-dafEMk2A7YdKv4XfKpfbTH5z6rEEj3)
### Basic theory: Training Your Logistic Classifier [video link](https://www.youtube.com/watch?v=WQsdr1EJgz8), One Hot Encoding [video](https://www.youtube.com/watch?v=phYsxqlilUk) Transforming your labels into one-hot encoded vectors is pretty simple with scikit-learn using LabelBinarizer, Minimizing Cross-Entropy [video](https://www.youtube.com/watch?v=YrDMXFhvh9E), Normalized Inputs And Initial Weights [video link](https://www.youtube.com/watch?v=WaHQ9-UXIIg), 
### Data Preparation - How to Make Data Amazing - Intro to Deep Learning #5 [video](https://www.youtube.com/watch?v=koiTTim4M-s), How to Simplify Your Dataset Easily [video](https://www.youtube.com/watch?v=K796Ae4gLlY),

### TensorFlow ReLUs
TensorFlow provides the ReLU function as tf.nn.relu(), as shown below.
### Hidden Layer with ReLU activation function
hidden_layer = tf.add(tf.matmul(features, hidden_weights), hidden_biases)
hidden_layer = tf.nn.relu(hidden_layer)
output = tf.add(tf.matmul(hidden_layer, output_weights), output_biases)
### Deep Neural Network in TensorFlow [github](https://github.com/aymericdamien/TensorFlow-Examples)
### Dropout concept [video](https://www.youtube.com/watch?v=6DcImJS8uV8) - Dropout is a regularization technique for reducing overfitting. The technique temporarily drops units (artificial neurons) from the network, along with all of those units' incoming and outgoing connections. [link](https://www.cs.toronto.edu/~hinton/absps/JMLRdropout.pdf), Convolution layer design [video](https://www.youtube.com/watch?v=FG7M9tWH2nQ).
### How to Make an Image Classifier - Intro to Deep Learning #6 [video](https://www.youtube.com/watch?v=cAICT4Al5Ow), on github [link](https://github.com/llSourcell/how_to_make_an_image_classifier/blob/master/demo.ipynb), live section[link](https://www.youtube.com/watch?v=APmF6qE3Vjc)
## Image classification project on Udacity [link](https://www.youtube.com/watch?v=awEYy2Df3hg)










