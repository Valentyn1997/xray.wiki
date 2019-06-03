# General
* 90min meeting every 2 weeks
  * sprint planning
  * sprint review
  * (sprint retrospective)
* SCRUM
  * Determine SCRUM master
  * Do sprint planning (in GitLab)
* Time Tracking:
  * Take it serious
  * Do always connect /estimate to some comment above, where you briefly explain what you did
  * Keep tasks connected to /estimate as small as possible (and feasible)
* Testing / Continuous Integration
  * py.test
  * unittest
  * doctest
  * ...
  * Setup Code Coverage Badge
  * coherent Codestyle, e.g. using pycodestyle / PEP8 -> include into continuous integration
  * consider static code analysis as part of pipeline, e.g. using https://www.pylint.org/
  * Forbid merging when pipeline fails
* GitLab Flow Branching
  * master
  * feature branches (short-living; 1:1 correspondence to issues)
* Documentation
  * In code: 
     * every method: general purpose, (some details), parameter and their types, return value(s) and their types. Use type annotations
     * every class
  * In README.md: General project structure; how to install; how to use
  * GitLab Wiki: More technical details; Links to papers, analyses, ...
* Reproducibility:
  * dvc / mlflow

# TODO
* Get familar with Python (@everyone)
* Get familar with numpy (@everyone)
* Get familar with pytorch (@everyone)
* Setup project structure, e.g. using Cookiecutter
* Setup DVC
* Setup OpenStack
* Setup MLFlow
* Setup Continuous Integration with your Gitlab project; use an OpenStack machine as worker.
* Read about the dataset (this dataset is actually a superset of those used for the practical course); https://arxiv.org/pdf/1712.06957.pdf
* Familarise with CNNs (e.g. using http://cs231n.stanford.edu/ )
* Do some research about convolutional auto-encoders (also denoising, variational)
* Download dataset from https://syncandshare.lrz.de/dlpw/fiNA6i7eUvFAf9T75uzytEBq/.zip (Password is "bdss2019")
* Preprocessing:
  * Crop to x-ray image medium (by detecting rectangle, cf. https://www.pyimagesearch.com/2016/02/08/opencv-shape-detection/ ? )
  * Histogram Equalisation (improves readability for humans, cf. https://en.wikipedia.org/wiki/Histogram_equalization#Full-sized_image)
  * Some manual preprocessing, to localise and center the hand, cf. https://www.vision.rwth-aachen.de/media/course/WS/2016/computer-vision/cv16-part03-image-processing2.pdf
  * Do you need to resample? crop? augment? registration? normalise? 
  * Data preparation to feed into network
* Think about approach; mock-up implementation 
  * Use case example: https://doi.org/10.1117/12.2292276 (abstract only) 
* Think about how to evaluate (i.e. metrics)
* Train initial baseline model(s)
* [ ] Additional Data Augmentation: e.g. Shearing, Rotation, Brightness Adjustment, Contrast, Smoothing, ...
   * https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html
   * https://blog.keras.io/building-powerful-image-classification-models-using-very-little-data.html
   * https://github.com/aleju/imgaug
   * https://mipt-oulu.github.io/solt/Medical_Data_Augmentation_CXR14.html
* [ ] Improve baseline architecture
* [ ] Spatial Transformer: https://arxiv.org/pdf/1506.02025.pdf / https://eccv2018.org/openaccess/content_ECCV_2018/papers/Zhixin_Shu_Deforming_Autoencoders_Unsupervised_ECCV_2018_paper.pdf

## New  
* [ ] Analyse your baseline model quantitatively, i.e. how does your evaluation measure behave w.r.t. to hyperparameters; output is a document/Wiki page of your findings, including suggestions in which areas to further tune the model, e.g. # of layers, encoding dimensionality, etc.
* [ ] Analyse effect of data normalisation (cropping hand, removing labels). Does this influence training progress, e.g. models converges faster, with fewer parameters, etc.; does it benefit in your downstream task, i.e. improve the evaluation measure for outlier detection; again, output is a document/Wiki page
* [ ] analyse effect of data augmentation: similar to point before
* [ ] repeat the above mentioned qualitatively, i.e. can you see changes in the quality of the reconstruction, on the types of detected outliers, etc
* [ ] another preprocessing option: try to obtain a rough pixelwise mask of the hand using "classic, hand-designed" image (greyscale/binary) preprocessing, i.e. (dynamic/local/global) thresholding plus morphological operators (opening, closing). Then, train with masked reconstruction error, i.e. evaluate loss only for pixels within the mask. see also :
   * http://www.vision.rwth-aachen.de/media/course/WS/2016/computer-vision/cv16-part02-image-processing1.pdf
   * https://docs.opencv.org/2.4/doc/tutorials/imgproc/erosion_dilatation/erosion_dilatation.html
   * https://docs.opencv.org/2.4/doc/tutorials/imgproc/opening_closing_hats/opening_closing_hats.html
   * https://docs.opencv.org/2.4/doc/tutorials/imgproc/histograms/back_projection/back_projection.html
   * https://docs.opencv.org/trunk/d7/d4d/tutorial_py_thresholding.html
* [ ] if you decide on using GANs / generative models -> apply and evaluate them.