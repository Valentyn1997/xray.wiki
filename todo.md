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