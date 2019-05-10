# First look at dataset

[Report of unusual cases - notebook](https://gitlab.lrz.de/random_state42/xray/blob/19-presentation-for-08-05-2019-global-meeting/notebooks/dataset/Dataset%20analysis.ipynb)

## Goal project

- Detect anomalies in hand xray images
- Should work on unlabeled data &rarr; can't use classification task
- First step: to detect obvious anomalies like metal plates (e.g.)

![Example_obvious anomalies](uploads/abcd5e2ddc52aef2fa1c52fd8d8ebfa2/Example_metal.png)

## Context dataset

Data is a subset of this dataset: [MURA](https://arxiv.org/pdf/1712.06957.pdf). "Study is manually labeled by ra- diologists as either normal or abnormal. To evaluate models robustly and to get an estimate of radiologist performance, we collect additional labels from six board- certified Stanford radiologists on the test set, consisting of 207 musculoskeletal studies. On this test set, the majority vote of a group of three radiologists serves as gold standard" (see abstract).

## Overview over dataset

### Images per person and study

![Distribution_img_per_person_study](uploads/99964d23a2ef7bf23f06aed13ba8742e/Distribution_img_per_person_study.png)

The range of amount of image ranges from 1 to 5 per study. One person can have more than one study. Most of the studies consist of 2-3 images.

### Distribution label

![label_distribution](uploads/cad9a041de322dc8f92033c451115937/label_distribution.png)

More than 1400 studies are normal. About 500 studies are not normal.

## Possible problems

- The images have a frame around the hand &rarr; can influence the model

![patient00008](uploads/6f3ea3d3ce76ba7d9e556967d2a311a0/image1.png)

- The frame can vary

![patient00050](uploads/2fc32650efa66748cd0a59b61b06580b/image1.png)
![patient00135](uploads/a0bc51e80ad4bcd1aed9e1a98bb16483/image1.png)
![patient01853](uploads/6e8e5560762ff89415b898a24b2860c2/image2.png)

- Background color is not fixed

![patient00256](uploads/47261d8d250c6261386e72ea755245a1/image1.png)
![patient00370](uploads/f8318f63a2131e55ddd7f2e1d9ac08cb/image1.png)
![patient00551](uploads/7af66a52d099d5a0d6047acd7533f644/image2.png)
![patient5463](uploads/fc939975ef17a47595512d48e89edd09/image1.png)

- Noisy

![patient00262](uploads/b70039e999554d572e03cee449e3ad06/image1.png)

- Text labels, sometimes more than one

![patient00485](uploads/1adc68edc708957273c9ad3e26d00218/image2.png)

- Arrow in the image

![patient10147](uploads/54f305171dfdffb006eb830637f8a5b8/image3.png)
![patient10839](uploads/0b4ac509130312a9de2b18a0bd3b13e9/image2.png)

- Different size

![image1](uploads/3a8a4ec9f1015c99b1c41c2345323754/image1.png)


## Unusual cases

### 1. Different contrast levels/colours

![patient00218](uploads/b3aee24edae0bffdadd0938b56449caa/patient00218.png)
![patient00218_3](uploads/6f9fc8663aa8814357c9e385fb3a1b0f/patient00218_3.png)

### 2. Not whole hand in a picture / part of other body part in the picture

![patient00457_3](uploads/5486a1e36b37fbcdeb350144cb97e55d/patient00457_3.png)
![patient02186](uploads/ebc181ec77d7f675bbeaefec044c8fee/image2.png)
![patient02699](uploads/b6c33efc82580c260232512307e84b9b/image3.png)
![patient02919](uploads/34168eb0f7d08b8d617b5a15ee879345/image1.png)

### 3. Different odd objects

![patient00483](uploads/6b51088d26cdad360c05d3605dd3c900/patient00483.png)
![patient00608](uploads/5c146970ff68df4471bb3c2812df40b7/image3.png)
![patient00725](uploads/c33c5915e1de4c89534e073d6d020ba8/image1.png) is classified as normal
![patient00831](uploads/a76ab800e253065124e44f35e09d0730/image1.png)
![patient03475](uploads/3e3f72a933be1eb0b92a5c18b77cd4e7/image1.png)


### 4. Quality of images is different

![patient00485_3](uploads/ec15d991ee5aa8125bf8b18a4ccf4608/patient00485_3.png)
![patient01344](uploads/305b9ce9223a42e1f35e893907781b2e/image1.png)
![patient02465](uploads/92132294673047669397f50adfcfde6f/image1.png)

#### Angles are different

![patient00565_1](uploads/df2ab6c1ad036c9a85cefe6779606642/patient00565_1.png)
![patient00934](uploads/0bbdb9782bb6b32dca2d9a1d0b806c00/image2.png)

#### Double hands

![patient00588](uploads/41fbb5f306efd7f10d3ff608dd3b287c/patient00588.png)
![patient03761](uploads/89f8576914aab4d8298ce80d430ddfbe/image1.png)

#### For the same view point positions are different

![patient00648_2](uploads/a03bec36f7d602fb5e126a214af9e0bf/patient00648_2.png)
![patient00604_3](uploads/366c55a2ab86d25d49495f131b77451f/patient00604_3.png)
![patient00608](uploads/8358d46e61f4322966f3950bf0a1f865/patient00608.png)

#### Only parts of a hand

![patient00218](uploads/7afa0147f6a23f70b78cde49fa82f93b/image1.png)

#### Wired position

![patient00376](uploads/a284d4cafbfe09f8c44db89fdf103172/image2.png)
![patient10149](uploads/b5569eb6efb1ccc256612855f066b871/image3.png)

#### Part of other hand in the image

![patient03947](uploads/fe3202404aa2845ce88427c6748b417b/image2.png)

#### 2 images next to another in the same scan

![patient09769](uploads/c597a14f5187001d54aad2e77dcbb201/image2.png)

### 5. Misclassification? 

![patient02015](uploads/5ecfa3d4c7be7b5772197a82ca85f025/image1.png) 
![patient02560](uploads/7961ce0023d94816dccc64c139dd8bcb/image1.png)
![patient10754](uploads/68a96b80d5ddf1325a77830fa806673c/image1.png)

