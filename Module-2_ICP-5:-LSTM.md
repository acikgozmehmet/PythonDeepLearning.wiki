# Module 2_ICP 5: LSTM

# Objectives:
  We are going to discuss types of ANNs and Recurrent Neural Network.

A recurrent neural network (RNN) is a class of artificial neural networks where connections between nodes form a directed graph along a temporal sequence. This allows it to exhibit temporal dynamic behavior. Derived from feedforward neural networks, RNNs can use their internal state (memory) to process variable length sequences of inputs. This makes them applicable to tasks such as unsegmented, connected handwriting recognition or speech recognition.

The term “recurrent neural network” is used indiscriminately to refer to two broad classes of networks with a similar general structure, where one is finite impulse and the other is infinite impulse. Both classes of networks exhibit temporal dynamic behavior.[5] A finite impulse recurrent network is a directed acyclic graph that can be unrolled and replaced with a strictly feedforward neural network, while an infinite impulse recurrent network is a directed cyclic graph that can not be unrolled.

Both finite impulse and infinite impulse recurrent networks can have additional stored states, and the storage can be under direct control by the neural network. The storage can also be replaced by another network or graph, if that incorporates time delays or has feedback loops. Such controlled states are referred to as gated state or gated memory, and are part of long short-term memory networks (LSTMs) and gated recurrent units. This is also called Feedback Neural Network.

# Overview
* Difference between Feedforward Neural Network (FNN) and Recurrent Neural Network (RNN)
* The importance of context 
  RNN 
  LSTM


# In Class Programming


## 1. Save the model and use the saved model to predict on new text data (ex, “A lot of good things are happening. We are respected again throughout the world, and that's a great thing.@realDonaldTrump”)

[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-5/SourceCode/Task1.ipynb)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-5/Documentation/question1.JPG)




## 2. Apply GridSearchCV on the source code provided in the class

[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-5/SourceCode/Task2.ipynb)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-5/Documentation/question2.JPG)


## 3. Apply the code on spam data set available in the source code (text classification on the spam.csv data set)


[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-5/SourceCode/Task3.ipynb)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-5/Documentation/question3.JPG)


# References
* https://stats.stackexchange.com/questions/181/how-to-choose-the-number-of-hidden-layers-and-nodes-in-a-feedforward-neural-netw

* https://stackoverflow.com/questions/47788799/grid-search-the-number-of-hidden-layers-with-keras

* https://medium.com/@erikhallstrm/hello-world-rnn-83cd7105b767 

* https://towardsdatascience.com/exploring-activation-functions-for-neural-networks-73498da59b02 

* https://medium.com/lingvo-masino/introduction-to-recurrent-neural-network-d77a3fe2c56c 

* http://colah.github.io/posts/2015-08-Understanding-LSTMs/ 

* https://www.slideshare.net/ashraybhandare/deep-learning-cnn-and-rnn?qid=0f39b4da-a290-4e9e-9d31-ed21816598e3&v=&b=&from_search=27 

* https://machinelearningmastery.com/truncated-backpropagation-through-time-in-keras/

* https://medium.com/explore-artificial-intelligence/an-introduction-to-recurrent-neural-networks-72c97bf0912

* https://medium.com/datadriveninvestor/how-do-lstm-networks-solve-the-problem-of-vanishing-gradients-a6784971a577
