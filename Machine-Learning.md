## ML Key Terms
* **Labels** are the thing we're predicting.
* **Features** are the input variable.
* **Models** define the relationship between features and labels.
* Two phases of a model's life:
    * **Training** means creating or learning the model. 
    * **Inference** means applying the trained model to unlabeled examples.

## Types of Machine Learning
|          | Supervised | Unsupervised | Semi-Supervised | Reinforcement |
|----------|-----------------------------------|--------------|-----------------|---------------|
| Overview | Majority of algorithms. The machine is trained using well-labeled data; inputs and outputs are matched. | Unlabeled data (inputs only) is analyzed. Learning happens without supervision | Some data is labeled, some not. The goal is to get better results than labeled data alone. Good for real-world data. | An agent interacts with its environment by performing an action and learning from errors or rewards. |
| Process | Mapping function takes inputs and matches to outputs, creating a target function. | Inputs are used to create a model of the data. | Combination of the supervised and unsupervised processes. | Follows trial-and-error method.  |
| Subtypes | Classification, Regression  | Clustering, Association | Classification, Regression, Clustering, Association | Reward-based |
| Examples | Linear Regression, Random Forest, SVM | PCA, K-Means | Mixture models, Semi-supervised SVM | Q-Learning |

## Regression vs. Classification
|          | Classification                                | Regression |
|----------|-----------------------------------------------|------------|
| Overview | The task of predicting a discrete class label. | The task of predicting a continuous quantity. |
| Subtypes | The data is labeled into two (binary classification) or more classes (multiclass classification). | The data can have one dependent variable (y) and one (simple regression) or more independent variables (multivariate regression). |
<!--| Examples |  |            |-->

<div align="center">
  <img src="https://static.javatpoint.com/tutorial/machine-learning/images/regression-vs-classification-in-machine-learning.png" width=600>
</div>