#Natural Language Processing in Python using NLTK

# Objectives:
The following topics are covered.

1. NLP (Natural language processing)
2. NLTK (Natural Language Toolkit)



# Overview
#### NLP (Natural language processing)
* Computer aided text analysis of human language
* The goal is to enable machines to understand human language and extract meaning from text
* The “Natural Language Toolkit” is a python module that provides a variety of functionality that will aid us in processing text

#### NLTK (Natural Language Toolkit)
* An open source library which simplifies the implementation of Natural Language Processing(NLP) in Python.
* Text processing like unigram, bigram, trigram, tokenization, pos tagging, lemmatization, normalization, entity extraction, language model. 
* Learning these features will help us for more meaningful project as document classification, spelling corrector, document summarization, etc


# In Class Programming
[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-6/SourceCode/Task1.ipynb)

## 1.	Apply K means clustering in this data set provided below:

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_1.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_2.png)


**•	Remove any null values by the mean.**

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_3.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_4.png)

**•	Use the elbow method to find a good number of clusters with the KMeans algorithm**

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_5.png)

The following pairplot shows in diagonal that the features do not have normal distribution. That is why, silhoutte score is still worse after applying the PCA.

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/pairplot.png)


![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_6.png)

We can conclude that K=3 will be a good value for approximation. 
 
![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/elbow.png)

## 2.	Calculate the silhouette score for the above clustering

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_7.png)

## 3.	Try feature scaling to see if it will improve the Silhouette score

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_8.png)

## 4.	Apply PCA on the same dataset.

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-7/Documentation/Task1_9.png)

# References

https://github.com/wade12/WikiScraper/blob/master/ 

http://www.w3resource.com/python-exercises/ 

https://www.learnpython.org/ 




