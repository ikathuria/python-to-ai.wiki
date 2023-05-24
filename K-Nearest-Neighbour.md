## Overview
K-nearest neighbours (KNN) is a classification algorithm that assigns a new data point to the class of its K-nearest neighbours based on majority voting. It is non-parametric, meaning it doesn't assume anything about the data distribution. While effective for classification, it can be computationally demanding for large datasets.

The value of K, which represents the number of neighbours to consider, is a hyperparameter that needs to be determined before applying the algorithm. Choosing the right value for K is crucial, as a small value may lead to overfitting, while a large value may cause underfitting.

### Algorithm
The algorithm follows a few basic steps no matter the value of _k_ or the formula you use to calculate distance.

1. **Calculate Distance**: Compute the distance between the new data point (query point) and all the data points in the training set. The most commonly used distance metric is the Euclidean distance, but other metrics like Manhattan distance or Minkowski distance can also be used.
1. **Select Neighbors**: Identify the K data points from the training set closest to the query point based on the calculated distances. These K data points are the "nearest neighbours."
1. **Determine Majority**: Determine the majority class label among the K nearest neighbours. This can be done through a simple majority voting scheme, where each neighbour's class label contributes to the decision.
1. **Assign Class**: Assign the majority class label as the predicted class label for the query point.

### Common distance formulae
1. **Euclidean Distance** $=|x-y|=\sqrt{\sum_{i} {(x_i - y_i)^2}}$  
where $i$ goes from 1 to the number of dimensions.
1. **Manhattan Distance** $=\sum_{i} {|x_i - y_i|}$  
where $i$ goes from 1 to the number of dimensions.
1. **Minkowski Distance** $=\left(\sum_{i}|x_i - y_i|^p\right)^{\frac{1}{p}}$  
where $i$ goes from 1 to the number of dimensions and  
p is the power parameter such that $p = 1$ corresponds to Manhattan distance and $p = 2$ corresponds to Euclidean distance.


## Step-by-Step Implementation
A drugs dataset ([Kaggle](https://www.kaggle.com/datasets/wenruliu/adult-income-dataset)) was used with the columns as,
* age
* workclass
* fnlwgt
* education
* education-num
* marital-status
* occupation
* relationship
* race
* sex
* capital-gain
* capital-loss
* hours-per-week
* native-country
* income (y – dependent variable)

The dataset can be used to determine what the person's income is out of the 2 possibilities: >50K, <=50K

[See implementation in Jupyter Notebook](https://github.com/ikathuria/python-to-ai/blob/main/Machine%20Learning/S2%20KNN/KNN.ipynb)
