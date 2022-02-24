## What are Neural Networks?
Neural networks are a type of machine learning model which are designed to operate similarly to biological neurons and the human nervous system.  
They have the following properties:
1. The core architecture of a Neural Network model is comprised of a large number of simple processing nodes called **Neurons** which are interconnected and organized in different layers.

2. An individual node in a layer is connected to several other nodes in the previous and the next layer. The inputs from one layer are received and processed to generate the output which is passed to the next layer.

3. The first layer of this architecture is often named the **input layer** which accepts the inputs, the last layer is named as the **output layer** which produces the output and every other layer between input and output layer is named as a **hidden layer**.

---



---

## Input neurons
This is the number of features your neural network uses to make its predictions.

## Output neurons
This is the number of predictions you want to make. For regression tasks, this can be one value or for multi-variate regression, it is one neuron per predicted value. For binary classification, we use one output neuron per positive class. For multi-class classification, we have one output neuron per class.

## Hidden Layers and Neurons per Hidden Layers
- The number of hidden layers is highly dependent on the problem and the architecture of your neural network. It is a method of trial and error to achieve the perfect neural network.
- Using the same number of neurons for all hidden layers is sufficient most of the time. For some datasets, having a large first layer and following it up with smaller layers will lead to better performance as the first layer can learn a lot of lower-level features that can feed into a few higher-order features in the subsequent layers.
- Generally, 1–5 hidden layers and 1–100 neurons will serve well for most problems. You can start with this number and slowly add more layers and neurons until the model starts overfitting.
- Choosing a smaller number of layers/neurons might cause the model to not be able to learn the underlying patterns in your data and thus be useless.

## Dropout
Dropout is a regularization technique that gives you a massive performance boost for how simple the technique actually is.  

All dropout does is randomly turn off a percentage of neurons at each layer, at each training step. This makes the network more robust because it can’t rely on any particular set of input neurons for making predictions. The knowledge is distributed amongst the whole network.

- A good dropout rate is between 0.1 to 0.5; 0.3 for RNNs, and 0.5 for CNNs. Use larger rates for bigger layers.
- Increasing the dropout rate decreases overfitting, and decreasing the rate is helpful to combat under-fitting.

## Activation Function
Activation functions are used in neural networks to compute the weighted sum of input and biases, which is used to decide if a neuron can be fired or not. They can be linear or non-linear depending on the function it represents, and are used to control the outputs of neural networks.

In general, the performance from using different activation functions improves in this order (from lowest → highest performing):  
logistic → tanh → ReLU → Leaky ReLU → ELU → SELU

### Output Layer Activation
- **Regression**
    - Regression problems don’t require activation functions for their output neurons because we want the output to take on any value.  
    - In cases where we want output values to be bounded into a certain range, we can use tanh for [-1, 1] values and logistic function for [0, 1] values.
    - In cases where we’re only looking for positive output, we can use softplus activation.

- **Classification**
    - Use the sigmoid activation function for binary classification to ensure the output is between 0 and 1.
    - Use softmax for multi-class classification to ensure the output probabilities add up to 1.

Detailed overview of [[Activation Functions | Activation-Functions]]

## Loss/Cost Function
Loss and cost functions are used interchangeable but have one key difference. A loss function is for a single training example/input. A cost function, on the other hand, is the average loss over the entire training dataset.

Loss functions are minimized while training to train the neural network.

Detailed overview of [[Loss Functions | Loss-Functions]]

## Learning Rate


## Early Stopping


## Batch Size


## Number of epochs


## Different Neural Networks Cheatsheet
<div align="center">
<img src="https://github.com/ikathuria/python-to-ai/blob/main/.resources/neural%20network%20cheatsheet.png" height=1000>
</div>