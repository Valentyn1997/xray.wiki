# First look at dataset

## Goal project

- Detect anomalies in hand xray images
- Should work on unlabeled data &rarr; can't use classification task
- First step: to detect obvious anomalies like metal plates (e.g.)

![Example_obvious anomalies](uploads/abcd5e2ddc52aef2fa1c52fd8d8ebfa2/Example_metal.png)

## Context dataset

Data is a subset of this dataset: [MURA](https://arxiv.org/pdf/1712.06957.pdf). 

## Overview over dataset

### Images per person and study

![Distribution_img_per_person_study](uploads/99964d23a2ef7bf23f06aed13ba8742e/Distribution_img_per_person_study.png)

The range of amount of image ranges from 1 to 5 per study. One person can have more than one study. Most of the studies consist of 2-3 images.

### Distribution label

![label_distribution](uploads/cad9a041de322dc8f92033c451115937/label_distribution.png)

More than 1400 studies are normal. About 500 studies are not normal.

## Possible problems

- The images have a frame around the hand &rarr; can influence the model

## Unusual cases

### 1. Different contrast levels/colours

![patient00218](uploads/b3aee24edae0bffdadd0938b56449caa/patient00218.png)
![patient00218_3](uploads/6f9fc8663aa8814357c9e385fb3a1b0f/patient00218_3.png)

### 2. Not whole hand in a picture

![patient00457_3](uploads/5486a1e36b37fbcdeb350144cb97e55d/patient00457_3.png)

### 3. Different odd objects

![patient00483](uploads/6b51088d26cdad360c05d3605dd3c900/patient00483.png)

### 4. Quality of images is different

![patient00485_3](uploads/ec15d991ee5aa8125bf8b18a4ccf4608/patient00485_3.png)

#### Angles are different

![patient00565_1](uploads/df2ab6c1ad036c9a85cefe6779606642/patient00565_1.png)

#### Double hands

![patient00588](uploads/41fbb5f306efd7f10d3ff608dd3b287c/patient00588.png)

#### For the same view point positions are different

![patient00648_2](uploads/a03bec36f7d602fb5e126a214af9e0bf/patient00648_2.png)

![patient00604_3](uploads/366c55a2ab86d25d49495f131b77451f/patient00604_3.png)

![patient00608](uploads/8358d46e61f4322966f3950bf0a1f865/patient00608.png)