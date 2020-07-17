# Module 2_ICP 4: Image Classification with CNN
# Objectives:
  We are going to discuss Image classification with CNN.

In deep learning, a convolutional neural network (CNN, or ConvNet) is a class of deep neural networks, most commonly applied to analyzing visual imagery. They are also known as shift invariant or space invariant artificial neural networks (SIANN), based on their shared-weights architecture and translation invariance characteristics. They have applications in image and video recognition, recommender systems,[4] image classification, medical image analysis, natural language processing, and financial time series.

CNNs are regularized versions of multilayer perceptrons. Multilayer perceptrons usually mean fully connected networks, that is, each neuron in one layer is connected to all neurons in the next layer. The "fully-connectedness" of these networks makes them prone to overfitting data. Typical ways of regularization include adding some form of magnitude measurement of weights to the loss function. CNNs take a different approach towards regularization: they take advantage of the hierarchical pattern in data and assemble more complex patterns using smaller and simpler patterns. Therefore, on the scale of connectedness and complexity, CNNs are on the lower extreme.

Convolutional networks were inspired by biological processes in that the connectivity pattern between neurons resembles the organization of the animal visual cortex. Individual cortical neurons respond to stimuli only in a restricted region of the visual field known as the receptive field. The receptive fields of different neurons partially overlap such that they cover the entire visual field.

CNNs use relatively little pre-processing compared to other image classification algorithms. This means that the network learns the filters that in traditional algorithms were hand-engineered. This independence from prior knowledge and human effort in feature design is a major advantage.

# Overview
* Quick Review of Previous Topics and NNs 
* Convolutional Neural Networks (CNN)
* Hyperparameters of CNN
* Image classification with CNN


# In Class Programming


## 1. Follow the instruction below and then report how the performance changed.(apply all at once)


[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/SourceCode/Task1.ipynb)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/model_1.JPG)
![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/model_2.PNG)
![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/model_3.JPG)

  **Did the performance change?**

    The performance in computing takes more time than a simpler model. However, the accuracy of the model has increased to 
62.40 %.

## 2. Predict the first 4 image of the test data. Then, print the actual label for those 4 images (label means the probability associated with them) to check if the model predicted correctly or not

  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/q2.JPG)

## 3. Visualize Loss and Accuracy using the history object


  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/q3_model_accuracy.png)

  ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-4/Documentation/q3_model_loss.png)


## Bonus Question: Program the question 2 using the saved model (.h5 model)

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