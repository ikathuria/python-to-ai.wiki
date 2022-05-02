## Overview
A Convolutional Neural Network (ConvNet/CNN) is a Deep Learning algorithm that can take in an input image, assign importance (learnable weights and biases) to various aspects/objects in the image, and be able to differentiate one from the other.

The advancements in Computer Vision with Deep Learning have been constructed and perfected with time, primarily over one particular algorithm — a Convolutional Neural Network. What makes CNNs special is their ability to extract features from images.

The basic CNN architecture consists of a convolutional layer followed by pooling layers and fully connected layers.

## Architecture
The convolutional layer is the first layer of a convolutional network. While convolutional layers can be followed by additional convolutional layers or pooling layers, the fully-connected layer is the final layer.

### Convolution Layer
* The convolutional layer is the first layer of a convolutional network.
* It requires a few components, which are input data, a filter, and a feature map.
* The feature detector, also known as a kernel or a filter, which will move across the receptive fields of the image, checking if the feature is present. This process is known as a convolution.
* A feature detector which is a two-dimensional (2-D) array of weights, represents part of the image.
* While they can vary in size, the filter size is typically a 3x3 matrix; this also determines the size of the receptive field.
* The filter is then applied to an area of the image, and a dot product is calculated between the input pixels and the filter. This dot product is then fed into an output array.
* Afterwards, the filter shifts by a stride, repeating the process until the kernel has swept across the entire image.
* The final output from the series of dot products from the input and the filter is known as a feature map, activation map, or a convolved feature.


There are three hyperparameters which affect the volume size of the output that need to be set before the training of the neural network begins. These include:
* The **number of filters** affects the depth of the output. For example, three distinct filters would yield three different feature maps, creating a depth of three. 
* **Stride** is the distance, or number of pixels, that the kernel moves over the input matrix. While stride values of two or greater is rare, a larger stride yields a smaller output.
* **Zero-padding** is usually used when the filters do not fit the input image. This sets all elements that fall outside of the input matrix to zero, producing a larger or equally sized output. There are three types of padding:
    * Valid padding: This is also known as no padding. In this case, the last convolution is dropped if dimensions do not align.
    * Same padding: This padding ensures that the output layer has the same size as the input layer
    * Full padding: This type of padding increases the size of the output by adding zeros to the border of the input.

<img src="Convolutional-Layer-1.webp">

After each convolution operation, a CNN applies a Rectified Linear Unit (ReLU) transformation to the feature map, introducing nonlinearity to the model.

Since the output array does not need to map directly to each input value, convolutional (and pooling) layers are commonly referred to as “partially connected” layers.

Ultimately, the convolutional layer converts the image into numerical values, allowing the neural network to interpret and extract relevant patterns.

### Pooling Layer
* Pooling layers, also known as downsampling, conduct dimensionality reduction, reducing the number of parameters in the input.
* Like the convolutional layer, the pooling operation sweeps a filter across the entire input, but the difference is that this filter does not have any weights.
* Instead, the kernel applies an aggregation function to the values within the receptive field, populating the output array.
* **Max pooling**: As the filter moves across the input, it selects the pixel with the maximum value to send to the output array. As an aside, this approach tends to be used more often compared to average pooling.
* **Average pooling**: As the filter moves across the input, it calculates the average value within the receptive field to send to the output array.

While a lot of information is lost in the pooling layer, it also has several benefits for CNNs. They help to:
* Reduce complexity
* Improve efficiency
* Limit the risk of overfitting

### Fully connected (FC) layer
* The pixel values of the input image are not directly connected to the output layer in partially connected layers (convolution and pooling layers).
* However, in the fully connected layer, each node in the output layer connects directly to a node in the previous layer.
* This layer performs the task of classification based on the features extracted through the previous layers and their different filters.
* While convolutional and pooling layers tend to use ReLu functions, FC layers usually leverage a softmax activation function to classify inputs appropriately, producing a probability from 0 to 1.
