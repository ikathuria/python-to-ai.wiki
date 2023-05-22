## Overview
K-nearest neighbours (KNN) is a classification algorithm that assigns a new data point to the class of its K-nearest neighbours based on majority voting. It is non-parametric, meaning it doesn't assume anything about the data distribution. While effective for classification, it can be computationally demanding for large datasets.

The value of K, which represents the number of neighbours to consider, is a hyperparameter that needs to be determined before applying the algorithm. Choosing the right value for K is crucial, as a small value may lead to overfitting, while a large value may cause underfitting.

### Formula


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
