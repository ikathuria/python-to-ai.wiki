## Overview
A Logistic Regression model is similar to a Linear Regression model, except that the Logistic Regression utilizes a more sophisticated cost function, which is known as the “Sigmoid function” or “logistic function” instead of a linear function. 

### Types of Logistic Regression 
1. **Binary Logistic Regression**: The categorical response has only two 2 possible outcomes. Example: Spam or Not.
2. **Multinomial Logistic Regression**: Three or more categories without ordering. Example: Predicting which food is preferred more (Veg, Non-Veg, Vegan)
3. **Ordinal Logistic Regression**: Three or more categories with ordering. Example: Movie rating from 1 to 5.

### Formula (Sigmoid Function)
<div align="center">
<img src="https://latex.codecogs.com/svg.image?\frac{1}{1&plus;e^{-(w_0&space;&plus;&space;w_1X_1&space;&plus;&space;w_2X_2&space;&plus;&space;...&space;&plus;&space;w_nX_n)}}" title="\frac{1}{1+e^{-(w_0 + w_1X_1 + w_2X_2 + ... + w_nX_n)}}" width=300 />
</div>

Where <img src="https://latex.codecogs.com/svg.image?y" title="y" /> is the dependent variable and <img src="https://latex.codecogs.com/svg.image?X_1,&space;X_2,&space;...,&space;X_n" title="X_1, X_2, ..., X_n" /> are the independent variables.

<div align="center">
<img src="https://editor.analyticsvidhya.com/uploads/445391_XRCJt-5yNXDfzrVbEbh4DA.gif">
</div>

## Step by Step Implementation
The Titanic dataset from [Kaggle](https://www.kaggle.com/c/titanic/data) was used with columns,
* survival
* pclass
* sex
* Age
* sibsp
* parch
* ticket
* fare
* cabin
* embarked

The dataset can be used to predict whether a passenger will survive the titanic or not.

[See implementation in Jupyter Notebook](https://github.com/ikathuria/python-to-ai/blob/main/Logistic_Regression/Logistic_Regression.ipynb)
