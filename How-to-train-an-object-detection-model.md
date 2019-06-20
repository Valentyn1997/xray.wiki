Training your model is an easy task if all steps are performed precisely.

It is a 3 major-step process:

**1. Install [tensorflow](https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/install.html#tf-install):**

`pip install --ignore-installed --upgrade tensorflow==1.9`

**2. Install tensorflow [models](https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/install.html#tf-models-install):**


2.1 Protobuf Installation:

Download the [protobuf](https://github.com/google/protobuf/releases) for your pc:
(For mac it is already in dvc)

Then paste it into /TensorFlow/ folder of dvc.

Then Open Terminal:
`cd into TensorFlow/models/research`

Then shoot up this command:
`python ../../../../src/model_creation/use_probuf.py object_detection/protos/ ../../protoc-3.8.0-osx-x86_64/bin/protoc`

(Non-mac: please update the protoc_folder_name in above command)


2.2 Setting Envt Variable:
This step is important as you need to set up path for "Slim"

`export PYTHONPATH=$PYTHONPATH:/Users/hitansh/Documents/dvc_new/xray/data/TensorFlow/models/research/object_detection`

`export PYTHONPATH=$PYTHONPATH:/Users/hitansh/Documents/dvc_new/xray/data/TensorFlow/models/research:/Users/hitansh/Documents/dvc_new/xray/data/TensorFlow/models/research/slim`


Then test your installation:

# From within *TensorFlow/models/research/object_detection*

*jupyter notebook*
Then run object_detection_tutorial


2.3 Cocoapi installation is not necessary

2.4 Prepare your workspace as shown in the link

*2.5 Label your images:*
(see [[tutorial](https://youtu.be/K_mFnvzyLvc?t=9m13s)])

It is already done for our project.

**3. Start [Training](https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/training.html)**

3.1 After labelling images and setting up workspaces, you need to create a label map. 
It is already done for our project.

3.2 Then you need to create records: 
It is already done for our project.

3.3 Pipeline: 
It is already done for our project.