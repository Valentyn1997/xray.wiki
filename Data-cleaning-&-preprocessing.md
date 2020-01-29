Basic scheme: https://drive.google.com/file/d/1ooGtgptBMmHt6cuFXs1TAkPeOpHFMQOL/view?usp=sharing

## Augmentation: artificially increase the train data

### Possible approaches to transform the data

The first one is to transform the current images. The second one is to use GANs to produce new images

- **Different styles of transformation:** 

light augmentation: only flipping etc.
heavier augmentation (see [light and heavier augmentation](https://arxiv.org/pdf/1802.07042.pdf))

- **GAN:**

Use GAN to produce new images similar to the current images to feed them in the model.

### 2 possible approaches to use augmentation:

- **offline augmentation**: Extend the present data set. The images will be transformed (for example with numpy) and stored.
- **online augmentation (augmentation on the fly)**: Extend the data set on each mini-batch. The transformed images won't be stored physically and will be used in a subset in mini-batches. Set seed to make it reproducible.

### Approaches to this project:

1.  Use traditional transformation like flipping.

### Papers about data augmentation:

- [Data augmentation (medium) introduction](https://medium.com/nanonets/how-to-use-deep-learning-when-you-have-limited-data-part-2-data-augmentation-c26971dc8ced)
   - "The first option is known as offline augmentation. This method is preferred for relatively smaller datasets, as you would end up increasing the size of the dataset by a factor equal to the number of transformations you perform (For example, by flipping all my images, I would increase the size of my dataset by a factor of 2).
The second option is known as online augmentation, or augmentation on the fly. This method is preferred for larger datasets, as you can’t afford the explosive increase in size. Instead, you would perform transformations on the mini-batches that you would feed to your model. Some machine learning frameworks have support for online augmentation, which can be accelerated on the GPU."

- [light and heavier augmentation](https://arxiv.org/pdf/1802.07042.pdf)
   - "In this paper we build upon recent research that suggests that explicit regularization may not be as important as widely believed and carry out an abla- tion study that concludes that weight decay and dropout may not be necessary for object recognition if enough data augmentation is introduced."

- [Using GANs to generate new data for x-ray](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/10574/105741M/Chest-x-ray-generation-and-data-augmentation-for-cardiovascular-abnormality/10.1117/12.2293971.short?SSO=1)
   - " However, standard augmentation methods that produce new examples of data by varying lighting, field of view, and spatial rigid transformations do not capture the biological variance of medical imaging data and could result in unrealistic images. Generative adversarial networks (GANs) provide an avenue to understand the underlying structure of image data which can then be utilized to generate new realistic samples."
   - Using as an input for CNN

- [Using GANs to improve CNN classification](https://arxiv.org/pdf/1803.01229.pdf)
   - "The classification performance using only classic data augmentation yielded 78.6% sensitivity and 88.4% specificity. By adding the synthetic data augmentation the results increased to 85.7% sensitivity and 92.4% specificity."

- [Data augmentation techniques](https://link.springer.com/chapter/10.1007/978-3-658-25326-4_24)
   - "In this work, we employ various data augmentation techniques that address X-ray-specific image charac- teristics and evaluate them on lateral projections of the femur bone. We combine those with data and feature normalization strategies that could prove beneficial to this domain. We show that instance normalization is a viable alternative to batch normalization and demonstrate that con- trast scaling and the overlay of surgical tools and implants in the image domain can boost the representational capacity of available image data."

- [Data augmentation techniques II](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5977656/)
   - "This work compares augmentation strategies and shows that the extent to which an augmented training set retains properties of the original medical images determines model performance. Specifically, augmentation strategies such as flips and gaussian filters lead to validation accuracies of 84% and 88%, respectively. On the other hand, a less effective strategy such as adding noise leads to a significantly worse validation accuracy of 66%. Finally, we show that the augmentation affects mass generation."
   - CNN

[Preprocessing x-ray data](http://www.sustech.edu/staff_publications/20150304095209133.pdf)

- [DOPING: Generative Data Augmentation for Unsupervised Anomaly Detection with GAN](https://arxiv.org/pdf/1808.07632.pdf):

   - "Show that our oversampling pipeline is a unified one: it is generally applicable to datasets with different complex data distributions. To the best of our knowledge, our method is the first data augmentation technique focused on improving performance in unsupervised anomaly detection. "


### Practical implementation:

[Image Augmentation Examples in Python: Medium. Numpy](https://towardsdatascience.com/image-augmentation-examples-in-python-d552c26f2873)

[Types of Data Augmentation: MXNet](https://mxnet.incubator.apache.org/versions/master/tutorials/python/types_of_data_augmentation.html)

[DATA AUGMENTATION TECHNIQUES AND PITFALLS FOR SMALL DATASETS](https://snow.dog/blog/data-augmentation-for-small-datasets)

[Building powerful image classification models using very little data: Keras](https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html)

[Data augmentation in PyTorch: Forum](https://discuss.pytorch.org/t/data-augmentation-in-pytorch/7925/13)

[Data augmentation : boost your image dataset with few lines of Python: skimage](https://medium.com/@thimblot/data-augmentation-boost-your-image-dataset-with-few-lines-of-python-155c2dc1baec)

[Data Augmentation for Computer Vision with PyTorch (Part 1: Image Classification)](https://colab.research.google.com/drive/109vu3F1LTzD1gdVV6cho9fKGx7lzbFll)

[Data Augmentation and Sampling for Pytorch](https://modelzoo.co/model/data-augmentation-and-sampling-for-pytorch)


## Cropping 

In order to crop XRAY images, preprocessing is done using the __opencv__ library.

Rectangle shapes are found by using the opencv method __findContours__.

### Properties

- Skewed rectangles are found and accepted by the algorithm as well.
- In case when a rectangle is skewed or part of the shape is not in the image, the minimal area rectangle is found around the shape to crop.

### Limitations

- When a big part of a rectangle is not in the image frames, there are problems with detecting it.

### References
[Shape detection tutorial](https://www.pyimagesearch.com/2016/02/08/opencv-shape-detection/)  
[Cropping found shape](https://jdhao.github.io/2019/02/23/crop_rotated_rectangle_opencv/)

## Data normalisation

Right before feeding image batches are normalized in the following way:
1. **Histogram equalisation**. After histogram equalisation, the values in image are on scale [0, 255]. With HE, model is observed to train faster.
2. **Min-max normalisation**. For scaling all values to [0, 1] range.
![\bar{img} = \frac{img - \min{(img)}}{\max{(img)} - \min{(img)}}](https://render.githubusercontent.com/render/math?math=%5Cbar%7Bimg%7D%20%3D%20%5Cfrac%7Bimg%20-%20%5Cmin%7B(img)%7D%7D%7B%5Cmax%7B(img)%7D%20-%20%5Cmin%7B(img)%7D%7D)

Result will look like:
![image](uploads/849dec0ca84727bf38b0457968cda368/image.png)

References: http://cs231n.github.io/neural-networks-2/#datapre, https://en.wikipedia.org/wiki/Histogram_equalization#Full-sized_image
