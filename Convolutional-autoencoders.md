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

https://towardsdatascience.com/types-of-convolutions-in-deep-learning-717013397f4d

![2D convolution using a kernel size of 3, stride of 1 and padding](https://cdn-images-1.medium.com/max/600/1*1okwhewf5KCtIPaFib4XaA.gif)

## Variational Autoencoders
[Variational Autoencoders Explained](http://anotherdatum.com/vae.html). After reading this post, you'll be equipped with the theoretical understanding of the inner workings of VAE, as well as being able to implement one yourself.


# Literature overview
## Unsupervised learning using Convolutional Autoencoders

[Pre-Training CNNs Using Convolutional Autoencoders](https://www.ni.tu-berlin.de/fileadmin/fg215/teaching/nnproject/cnn_pre_trainin_paper.pdf)

[Stacked Convolutional Auto-Encoders for Hierarchical Feature Extraction](http://people.idsia.ch/~ciresan/data/icann2011.pdf)

## Extension to CAE

- [DEEP AUTOENCODING GAUSSIAN MIXTURE MODEL FOR UNSUPERVISED ANOMALY DETECTION](https://openreview.net/pdf?id=BJJLHbb0-)

![DEEP AUTOENCODING GAUSSIAN MIXTURE MODEL](uploads/86da2a2c929872e6ae944046416803ff/Bildschirmfoto_2019-05-24_um_16.37.36.png)

- [Robust, Deep and Inductive Anomaly Detection](https://arxiv.org/pdf/1704.06743.pdf) "This paper addresses both issues in a single model, the robust autoencoder. This method learns a nonlinear subspace that captures the majority of data points, while allowing for some data to have arbitrary corruption. The model is simple to train and leverages recent advances in the optimisation of deep neural networks. Experiments on a range of real-world datasets highlight the model’s effectiveness." Might be helpfull for improving CAE



Edit: This paper has good information about the autoencders: [autoencoder.pdf](uploads/411552a088ab17a9d2aec521239a54d0/autoencoder.pdf)