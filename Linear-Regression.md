## Overview
Linear regression is a method to find the straight line that best fits a set of data points. It helps us understand how one variable (dependent variable) changes as another variable (independent variable) changes. By estimating the slope and intercept of the line, we can make predictions and analyze the relationship between the variables.

### Formula
$$\hat{y} = b_0 + b_1x$$

$\hat{y}$ represents the predicted value of the dependent variable, $x$ represents the independent variable, and $b_0$ and $b_1$ represent the estimated intercept and slope coefficients, respectively.

$$b_1 = \frac{\sum_{i=1}^n (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^n (x_i - \bar{x})^2}$$


$$b_0 = \bar{y} - b_1\bar{x}$$

## Step-by-Step Implementation
A drugs dataset ([Kaggle](https://www.kaggle.com/mirichoi0218/insurance)) was used with the columns as,
* age
* sex
* bmi
* children
* smoker
* region
* charges (y – dependent variable)

The dataset can be used to classify what were the medical costs billed by health insurance for a particular person. There are no classes in this since this is a _**regression**_ method which means the output is a continuous value. ([[Learn more about regression | Machine-Learning#Supervised-Learning]])

[See implementation in Jupyter Notebook](https://github.com/ikathuria/python-to-ai/blob/main/Machine%20Learning/S4%20Linear_Regression/Linear_Regression_1.ipynb)
