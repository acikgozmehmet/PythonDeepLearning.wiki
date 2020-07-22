# Module 2_ICP 4: LSTM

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


## 1. Follow the instruction below and then report how the performance changed.(apply all at once)


[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/SourceCode/Task1.ipynb)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/model_1.JPG)
![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/model_2.png)
![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/model_3.JPG)

  **Did the performance change?**

The performance in computing takes more time than a simpler model. However, the accuracy of the model has increased to 62.40 %.

## 2. Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/q2.JPG)

## 3. Visualize Loss and Accuracy using the history object


  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/q3_model_accuracy.png)

  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/q3_model_loss.png)


## Bonus Question: 
## Program the question 2 using the saved model (.h5 model)

  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/bonus_1.JPG)
  
  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/bonus_2.JPG)



# References
* https://becominghuman.ai/back-propagation-in-convolutional-neural-networks-intuition-and-code-714ef1c38199

* http://www.wildml.com/2015/12/implementing-a-cnn-for-text-classification-in-tensorflow/

* https://towardsdatascience.com/a-walkthrough-of-convolutional-neural-network-7f474f91d7bd

* http://cs231n.github.io/convolutional-networks/

* https://www.youtube.com/watch?v=AgkfIQ4IGaM

* https://adeshpande3.github.io/adeshpande3.github.io/A-Beginner's-Guide-To-Understanding-Convolutional-Neural-Networks/

* https://www.youtube.com/watch?v=YRhxdVk_sIs

* https://www.youtube.com/watch?v=FmpDIaiMIeA&t=748s

* https://medium.com/@2017csm1006/forward-and-backpropagation-in-convolutional-neural-network-4dfa96d7b37e

* https://brohrer.github.io/how_convolutional_neural_networks_work.html

* https://en.wikipedia.org/wiki/Convolutional_neural_network