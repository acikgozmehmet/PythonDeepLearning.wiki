# Basics in Keras

# Objectives:
The following topics are covered.

1. What is Deep learning
2. Application of Deep learning
3. A brief introduction to how Deep Learning works
4. Introduction to Keras library
5. Basic operations in Keras
6. Use case: diabetes prediction

# Overview
#### What is Deep Learning?
Deep Learning is the "set of algorithms in machine learning that attempt to learn in multiple levels, corresponding to different levels of abstraction" (much-debated definition)

#### What is the content of this module?
In this lesson, we are going to have an introduction to Deep Learning programming on Keras. Before to that, we will introduce some of the applications of the Deep Learning in the area of vision and NLP.


# In Class Programming
## 1. Use the use case in the class:
   a.	Add more Dense layers to the existing code and check how the accuracy changes.

[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/SourceCode/Task1.py)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task1.png)

   **The accuracy used to be 0.69 with one Dense layer. Now it is increased to 0.73 by adding 2 more Dense layers to the model.** 



## 2. Change the data source to Breast Cancer dataset * available in the source folder and make required changes

[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/SourceCode/Task2.ipynb)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-1.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%202.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-3.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-4.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-%205.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-%206.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-7.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-%208.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-9.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-2_ICP-1/Documentation/Task2%20-%2010.png)



## 3. Normalize the data before feeding the data to the model and check how the normalization change your accuracy

from sklearn.preprocessing import StandardScaler
sc = StandardScaler()


# References

* https://www.youtube.com/watch?v=yX8KuPZCAMo

* https://www.linkedin.com/pulse/list-useful-links-videos-slides-articles-deep-farshid-pirahansiah?articleId=6274891035365732352#comments-6274891035365732352&trk=prof-post 

* TensorFlow for Machine Intelligence (TFFMI)

* Hands-On Machine Learning with Scikit-Learn and TensorFlow. Chapter 9:  Up and running with TensorFlow

* Fundamentals of Deep Learning. Chapter 3: Implementing Neural Networks in TensorFlow (FODL)

* Deep Learning with Keras: Implementing deep learning models and neural


