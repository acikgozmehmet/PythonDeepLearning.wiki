# Regression techniques

# Objectives:
The following topics are covered.
1. Linear Regression
2. Multiple Regression

# Overview
a. Linear Regression algorithm 

   In statistics, linear regression is a linear approach to modeling the relationship between a scalar response and one or more explanatory variables. The case of one explanatory variable is called simple linear regression. 

b. Multiple Regression algorithm

   Multiple regression is an extension of simple linear regression. It is used when we want to predict the value of a variable based on the value of two or more other variables. The variable we want to predict is called the dependent variable (or sometimes, the outcome, target or criterion variable).


# In Class Programming
## 1. Delete all the outlier data for the GarageArea field (for the same data set in the use case: House Prices).

[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/SourceCode/task1.py)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/task1_1.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/task1_2.png)


#### Here are the histograms of the feature and target values. It will give us an opinion about the distribution they have and possible outliers.

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/hist_GarageSale.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/hist_SalePice.png)

 * for this task you need to plot GarageArea field and SalePrice in scatter plot, then check which numbers are anomalies. 

#### The data greater than 1200 and at 0 in the "GaragaArea" axis seem to be outliers. That is why, it is good to remove them with the following command

    mask = (df['GarageArea'] <=1200) & (df['GarageArea'] > 0)
    df = df[mask]


####  Here are the scatter plots before and after the removal of the outliers.

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/GarageAreaVsSalePrice_WithOutliers.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/GarageAreaVsSalePrice_Without_Outliers.png)



## 2. Create Multiple Regression for the “wine quality” dataset. In this data set “quality” is the target label.
Evaluate the model using RMSE and R2 score.

[Click here to get the source code](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/SourceCode/task2.py)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/task2_1.png)

![](https://github.com/acikgozmehmet/PythonDeepLearning/blob/master/Module-1_ICP-5/Documentation/task2_2.png)



** You need to delete the null values in the data set

** You need to find the top 3 most correlated features to the target label(quality)




# References

https://towardsdatascience.com/linear-regression-with-example-8daf6205bd49

https://www.dataquest.io/blog/kaggle-getting-started/

https://en.wikipedia.org/wiki/Linear_regression

https://towardsdatascience.com/linear-regression-detailed-view-ea73175f6e86



