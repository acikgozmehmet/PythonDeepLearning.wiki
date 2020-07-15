# Module 2_ICP 3: Word Embedding

# Objectives:
The following topics are covered.

1. Overfitting 
2. Dropout
3. Data augmentation
4. Callbacks
5. Cost/Loss Functions
6. Word Embeddings (representation of text data)

# Overview
#### Why do we use word embeddings in NLP ?

Natural language processing (NLP) is a sub-field of machine learning (ML). Dealing with text data is problematic, since our computers, scripts and machine learning models can’t read and understand text in any human sense

Word embedding is the collective name for a set of language modeling and feature learning techniques in natural language processing (NLP) where words or phrases from the vocabulary are mapped to vectors of real numbers. Conceptually it involves a mathematical embedding from a space with many dimensions per word to a continuous vector space with a much lower dimension.

Methods to generate this mapping include neural networks, dimensionality reduction on the word co-occurrence matrix, probabilistic models,explainable knowledge base method, and explicit representation in terms of the context in which words appear.

Word and phrase embeddings, when used as the underlying input representation, have been shown to boost the performance in NLP tasks such as syntactic parsing and sentiment analysis.

# In Class Programming


## 1. In the code provided there are three mistake which stop the code to get run successfully; find those mistakes and explain why they need to be corrected to be able to get the code run


[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/SourceCode/Task1.ipynb)

 Please find below the 3 corrections done in the code. 
 input_dim: is the max review length, in this case it is 2470
 We have to define 3 neurons ( there are 3 target types- neg, pos, unsup) in the output layer with "softmax" activation. The softmax is used for 
 classifications with more than 3 classes, namely it is used for multi-class classification.

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task1.png)


## 2. Add embedding layer to the model, did you experience any improvement?

  [Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/SourceCode/Task2.ipynb)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task2.JPG)


## BONUS QUESTIONS

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/model_accuracy.PNG)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/model_loss.PNG)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task2_bonus2.JPG)




## 3. We had used 2 hidden layers and Relu activation. Try to change the number of hidden layer and the activation to tanh or sigmoid and see what happens

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-2/Documentation/model2.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-2/Documentation/question3.JPG)

  **When we add some more hidden layers, we see that the accuracy seems to increase.**

## 4. Run the same code without scaling the images, how the accuracy changes?

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-2/Documentation/question4.JPG)

  When we run the same code without scaling the data (without normalizing the data), it takes relatively longer time for learning and convergence. 
  So we can say that normalizing the data generally speeds up learning and leads to faster convergence. There is a decrease in the accuracy as well.

# References

* https://www.youtube.com/watch?v=aircAruvnKk&t=866s

* https://medium.com/@14prakash/back-propagation-is-very-simple-who-made-it-complicated-97b794c97e5c

* https://www.youtube.com/watch?v=aircAruvnKk

* https://en.wikipedia.org/wiki/Artificial_neural_network#:~:text=An%20artificial%20neural%20network%20is,to%20the%20input%20of%20another.
