## Overview
A Convolutional Neural Network (ConvNet/CNN) is a Deep Learning algorithm which can take in an input image, assign importance (learnable weights and biases) to various aspects/objects in the image and be able to differentiate one from the other.

The advancements in Computer Vision with Deep Learning has been constructed and perfected with time, primarily over one particular algorithm — a Convolutional Neural Network. What makes CNNs special is their ability to extract features from images.

The basic CNN architecture consists of a convolutional layer followed by pooling layers and fully connected layers.

## Architecture
The convolutional layer is the first layer of a convolutional network. While convolutional layers can be followed by additional convolutional layers or pooling layers, the fully-connected layer is the final layer.

### Convolution Layer
The convolutional layer is the core building block of a CNN, and it is where the majority of computation occurs. It requires a few components, which are input data, a filter, and a feature map.  
We also have a feature detector, also known as a kernel or a filter, which will move across the receptive fields of the image, checking if the feature is present. This process is known as a convolution.  
The feature detector is a two-dimensional (2-D) array of weights, which represents part of the image. While they can vary in size, the filter size is typically a 3x3 matrix.

1. The filter is applied to an area of the image.
2. Dot product is calculated between input pixels and filter which is fed into an output array.
3. The filter shifts by a **stride**, repeating the process until the entire image is covered.
4. The final output from the series of dot products from the input and the filter is known as a feature map or a convolved feature.

There are three hyperparameters which affect the volume size of the output that need to be set before the training of the neural network begins:
- **Stride** is the distance, or number of pixels, that the kernel shifts over the input matrix.
- The **number of filters** affects the depth of the output.
- Zero-padding is usually used when the filters do not fit the input image.  
(There are 3 types: Valid, Same, Full padding)

After each convolution operation, a CNN applies a Rectified Linear Unit (ReLU) transformation to the feature map, introducing nonlinearity to the model.

Since the output array does not need to map directly to each input value, convolutional (and pooling) layers are commonly referred to as “partially connected” layers.

Ultimately, the convolutional layer converts the image into numerical values, allowing the neural network to interpret and extract relevant patterns.

### Pooling Layer
Pooling layers, also known as downsampling, conducts dimensionality reduction, reducing the number of parameters in the input.

The pooling operation, similar to the convolutional layer, sweeps a filter across the entire input, but the instead of weights, the kernel applies an aggregation function to the values.