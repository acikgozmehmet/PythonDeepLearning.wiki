# Module 2_ICP 4: Image Classification with CNN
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

 We have to define 3 neurons ( there are 3 target types- neg, pos, unsup) in the output layer with "softmax" activation. 

The "softmax" is used for classifications with more than 3 classes, namely it is used for multi-class classification.

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task1.png)


## 2. Add embedding layer to the model, did you experience any improvement?

  [Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/SourceCode/Task2.ipynb)


  By adding embedding layer to the model, the accuracy of the model increases. However, it requires a lot of computing power to do the iterations. With my limited computed power, I could only run 3 epocs. 


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task2.JPG)


## Bonus Questions

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/model_accuracy.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/model_loss.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task2_bonus2.JPG)


## 3. Apply the code on 20_newsgroup data set we worked in the previous classes


  [Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/SourceCode/Task3.ipynb)



 ![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-3/Documentation/Task3.JPG)


# References
* https://deeplearning4j.org/word2vec.html 

* https://towardsdatascience.com/tagged/word2vec 

* https://medium.com/@Aj.Cheng/word2vec-3b2cc79d674 

* https://medium.com/tag/word2vec 

* https://www.analyticsvidhya.com/blog/2017/06/word-embeddings-count-word2veec/ 

* http://mccormickml.com/2016/04/19/word2vec-tutorial-the-skip-gram-model/ 

* https://becominghuman.ai/how-does-word2vecs-skip-gram-work-f92e0525def4

* https://machinelearningmastery.com/prepare-text-data-deep-learning-keras/ 

* https://en.wikipedia.org/wiki/Word_embedding
