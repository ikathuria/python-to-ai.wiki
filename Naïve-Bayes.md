## Overview
Naive Bayes methods are a set of supervised learning algorithms based on applying Bayes’ theorem with the “naive” assumption of conditional independence between every pair of features given the value of the class variable.

Assumptions,
1. Independence among features <img src="https://latex.codecogs.com/svg.image?x_i" title="x_i" /> when class is given

2. The features <img src="https://latex.codecogs.com/svg.image?x_i" title="x_i" /> make an equal contribution to the probability of the class

3. <img src="https://latex.codecogs.com/svg.image?P(x_1,&space;x_2,&space;...,&space;x_n&space;|&space;y)=P(x_1&space;|&space;y)&space;\times&space;P(x_2&space;|&space;y)...&space;\times&space;P(x_n|y)" title="P(x_1, x_2, ..., x_n | y)=P(x_1 | y) \times P(x_2 | y)... \times P(x_n|y)" />

4. Can estimate <img src="https://latex.codecogs.com/svg.image?P(x_i&space;|&space;y_j&space;)" title="P(x_i | y_j )" /> for all <img src="https://latex.codecogs.com/svg.image?x_i" title="x_i" /> and <img src="https://latex.codecogs.com/svg.image?y_j" title="y_j" />

where <img src="https://latex.codecogs.com/svg.image?y" title="y" /> is the class, <img src="https://latex.codecogs.com/svg.image?x_i" title="x_i" /> are the features and <img src="https://latex.codecogs.com/svg.image?P(x_i&space;|&space;y)" title="P(x_i | y)" /> is the probability of the feature <img src="https://latex.codecogs.com/svg.image?x_i" title="x_i" /> given the class <img src="https://latex.codecogs.com/svg.image?y" title="y" />.

### Formula
Posterior probability <img src="https://latex.codecogs.com/svg.image?P(y&space;|&space;x_1&space;,&space;x_2&space;,&space;...,&space;x_n&space;)" title="P(y | x_1 , x_2 , ..., x_n )" /> for all values of <img src="https://latex.codecogs.com/svg.image?y" title="y" /> can be calculated using the Bayes theorem,

<img src="https://latex.codecogs.com/svg.image?P(y&space;|&space;x_1,&space;x_2,&space;...,&space;x_n)&space;=&space;\frac{P(x_1,&space;x_2,&space;...,&space;x_n&space;|&space;y)&space;\times&space;P(y)}{P(x_1,&space;x_2,&space;...,&space;x_n)}" title="P(y | x_1, x_2, ..., x_n) = \frac{P(x_1, x_2, ..., x_n | y) \times P(y)}{P(x_1, x_2, ..., x_n)}" />

## Step by Step Implementation
A drugs dataset ([Kaggle](https://www.kaggle.com/pablomgomez21/drugs-a-b-c-x-y-for-decision-trees)) was used with the columns as,
* Age
* Sex
* BP
* Cholestrol
* Na_to_K
* Drug class (y – dependant variable)

The dataset can be used to classify which person is on which drug. There are 5 classes of drugs – drugY, drugC, drugX, drugA, drugB.

[See implementation in Jupyter Notebook](https://github.com/ikathuria/python-to-ai/blob/main/Na%C3%AFve_Bayes_Classifier/Na%C3%AFve_Bayes_Classifier.ipynb)
