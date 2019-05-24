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

1.  Use traditional transformation like flipping. Don't move the images because it can result in missing parts of the hand and lead to a not normal hand.

### Papers about data augmentation:

[Data augmentation (medium) introduction](https://medium.com/nanonets/how-to-use-deep-learning-when-you-have-limited-data-part-2-data-augmentation-c26971dc8ced)

[light and heavier augmentation](https://arxiv.org/pdf/1802.07042.pdf)

[Using GANs to generate new data for x-ray](https://www.spiedigitallibrary.org/conference-proceedings-of-spie/10574/105741M/Chest-x-ray-generation-and-data-augmentation-for-cardiovascular-abnormality/10.1117/12.2293971.short?SSO=1)

[Using GANs to improve CNN classification](https://arxiv.org/pdf/1803.01229.pdf)

[Fast classification](https://www.groundai.com/project/fast-classification-of-small-x-ray-diffraction-datasets-using-data-augmentation-and-deep-neural-networks/)

[Data augmentation techniques](https://link.springer.com/chapter/10.1007/978-3-658-25326-4_24)

[Data augmentation techniques II](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5977656/)

[Preprocessing x-ray data](http://www.sustech.edu/staff_publications/20150304095209133.pdf)

- [DOPING: Generative Data Augmentation for Unsupervised Anomaly Detection with GAN](https://arxiv.org/pdf/1808.07632.pdf):

   - "Show that our oversampling pipeline is a unified one: it is generally applicable to datasets with different complex data distributions. To the best of our knowledge, our method is the first data augmentation technique focused on improving performance in unsupervised anomaly detection. "

- [Improved X-Ray Bone Segmentation by Normalization and Augmentation Strategies](https://link-springer-com.emedien.ub.uni-muenchen.de/chapter/10.1007/978-3-658-25326-4_24)

   - Show how augmentation can imporve X-Ray bone segmentation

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