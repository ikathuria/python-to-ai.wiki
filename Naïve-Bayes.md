## Overview
Naive Bayes methods are a set of supervised learning algorithms based on applying Bayes’ theorem with the “naive” assumption of conditional independence between every pair of features given the value of the class variable.

Assumptions,
1. Independence among features $ x_i $ when class is given.
2. The features $ x_i $ make an equal contribution to the probability of the class.
3. $ P(x_1, x_2, ..., x_n | y)=P(x_1 | y) \times P(x_2 | y)... \times P(x_n|y) $
4. Can estimate $ P(x_i | y_j ) $ for all $ x_i $ and $ y_j $

where $ y $ is the class, $ x_i $ are the features and $ P(x_i | y) $ is the probability of the feature $ x_i $ given the class $ y $.

### Formula
Posterior probability $ P(y | x_1 , x_2 , ..., x_n ) $ for all values of $ y $ can be calculated using the Bayes theorem,
$$
P(y | x_1, x_2, ..., x_n) = \frac{P(x_1, x_2, ..., x_n | y) \times P(y)}{P(x_1, x_2, ..., x_n)}
$$

## Step by Step Implementation
A drugs dataset ([Kaggle](https://www.kaggle.com/pablomgomez21/drugs-a-b-c-x-y-for-decision-trees)) was used with the columns as,
* Age
* Sex
* BP
* Cholestrol
* Na_to_K
* Drug class (y – dependant variable)

The dataset can be used to classify which person is on which drug. There are 5 classes of drugs – drugY, drugC, drugX, drugA, drugB.

[See implementation in Jupyter Notebook](https://github.com/ikathuria/ml-algorithms/blob/main/Naïve_Bayes_Classifier/lab2.ipynb)
