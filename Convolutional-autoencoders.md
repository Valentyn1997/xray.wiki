# Articles & Tutorials
## Intro
[Building Autoencoders in Keras](https://blog.keras.io/building-autoencoders-in-keras.html).
In this tutorial, we will answer some common questions about autoencoders, and we will cover code examples of the following models:

- a simple autoencoder based on a fully-connected layer
- a sparse autoencoder
- a deep fully-connected autoencoder
- a deep convolutional autoencoder
- an image denoising model
- a sequence-to-sequence autoencoder
- a variational autoencoder

[08_AE.pdf](uploads/a2e67850026e829f45b12e6e1a838635/08_AE.pdf) Slides to get the basic idea of AE.

## Types of convolutions

First we need to agree on a few parameters that define a convolutional layer.

![2D convolution using a kernel size of 3, stride of 1 and padding](https://cdn-images-1.medium.com/max/600/1*1okwhewf5KCtIPaFib4XaA.gif)

**Kernel Size**: The kernel size defines the field of view of the convolution. A common choice for 2D is 3 — that is 3x3 pixels.
**Stride**: The stride defines the step size of the kernel when traversing the image. While its default is usually 1, we can use a stride of 2 for downsampling an image similar to MaxPooling.
**Padding**: The padding defines how the border of a sample is handled. A (half) padded convolution will keep the spatial output dimensions equal to the input, whereas unpadded convolutions will crop away some of the borders if the kernel is larger than 1.
**Input & Output Channels**: A convolutional layer takes a certain number of input channels (I) and calculates a specific number of output channels (O). The needed parameters for such a layer can be calculated by I*O*K, where K equals the number of values in the kernel.

## Variational Autoencoders
[Variational Autoencoders Explained](http://anotherdatum.com/vae.html). After reading this post, you'll be equipped with the theoretical understanding of the inner workings of VAE, as well as being able to implement one yourself.

# Literature overview
## Unsupervised learning using Convolutional Autoencoders

[Pre-Training CNNs Using Convolutional Autoencoders](https://www.ni.tu-berlin.de/fileadmin/fg215/teaching/nnproject/cnn_pre_trainin_paper.pdf)