# Convolutional Siamese Neural Network in Tensorflow

This is a [Tensorflow](https://www.tensorflow.org/) implementation based on [FaceNet](https://github.com/davidsandberg) and [ft_flowers](https://github.com/bq/uc3m/tree/master/ft_flowers) repositories made by David Sandberg and Juan Abascal and Daniel Gonzalez.

## Compatibility
The code was tested on Ubuntu 16.04 LTS, using Tensorflow r1.7 and Python 3.6.

## News
| Date  | Update |
| ------------- | ------------- |
| 2018-06-21  | First implementation  |

## How it's made

This model has been designed to operate in devices which not require any training step on them. The model is trained before it is used in that kind of hardware. s implementation can be 

This implementation has been done by using a Siamese Neural Network, which consist of a double inference of two images on a same neural network with both equal weight and bias. After that, the outputs are compared between them and it can be obtained a conclusion from the output distances. This is the traditional procedure on how can we implement a Siamese Neural Network, but this project has tested a new way to use this kind of architectures.

To understand it clearly, lets introduce it step by step. The model is basically divided in two blocks: the convolutional and the fully-connected block:

![CSNN](https://drive.google.com/file/d/1XiyfqnLj_zMiaeKs7HuKHHFl9Ka5u3RY/view)

As you can see on the image above, the image inputs are 

## How do use it


