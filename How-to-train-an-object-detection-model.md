Training your model is an easy task if all steps are performed precisely.

It is a 3 major-step process:

**1. Install tensorflow:**
https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/install.html#tf-install

**2. Install tensorflow models:**
https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/install.html#tf-models-install

2.1 Protobuf Installation:
For this, you need a script (for linux only) and a protoc tool (for all platforms).

2.2 Setting Envt Variable:
This step is important as you need to set up path for "Slim"

2.3 Cocoapi installation is not necessary

2.4 Prepare your workspace as shown in link

*2.5 Label your images:*
(see [tutorial](https://youtu.be/K_mFnvzyLvc?t=9m13s))

**3. Start Training**
Link: https://tensorflow-object-detection-api-tutorial.readthedocs.io/en/latest/training.html

3.1 After labelling images and setting up workspaces, you need to create a label map. You can find this file in dvc: /workspace/trainind_demo/annotations/label_map.pbtxt

3.2 Then you need to create records.
Py file for this: dvc: /scripts/preprocessing

3.3 Pipeline
Already configured training pipeline is in dvc: /workspace/training_demo



4. After model training, you'd want to test your model. You can find object detection jupyter notebook in gitlab's notebook folder.

Reason for above scripts in DVC and not in gitlab: They are supposed to be run in the environment and not independently.
The whole envt is over 2GB large.
Putting the files away from required files would lead to unnecessary clutter.