## Baseline Model 


### With Histogram Equalization
- **General parameter:**

| Parameter                    | Metrics                             |
| -----------------------------| ----------------------------------- |
| batch_size: 32               | f1-score: -         |
| hist_equalization: True      | mse: -                   |
| image_resolution:(512, 512)  | optimal mse threshold: -|
| num_epochs: 1000             | roc-auc: 0.4541                     |

### Without Histogram Equalization
- **General parameter:**

| Parameter                    | Metrics                             |
| -----------------------------| ----------------------------------- |
| batch_size: 32               | f1-score: -         |
| hist_equalization: True      | mse: -                   |
| image_resolution:(512, 512)  | optimal mse threshold: -|
| num_epochs: 1000             | roc-auc: 0.4541                     |


## Augmentation Effects

### Augmentation 1: 5 different methods

- **General parameter:**

| Parameter                    | Metrics                             |
| -----------------------------| ----------------------------------- |
| batch_size: 32               | f1-score: 0.737247353224254         |
| hist_equalization: True      | mse: 0.0024145432                   |
| image_resolution:(512, 512)  | optimal mse threshold: 0.00030937084|
| num_epochs: 1000             | roc-auc: 0.4567827733624078         |

- **Augmentation parameter:**

| Chance | Parameter                    | Augmentation               |
| -------| -----------------------------| ---------------------------|
| 1      | iaa.Fliplr(0.5)              | Flip horizontally with 50% |
| 1      | iaa.Flipud(0.1)              | Flip vertically with 10%   | 
| 0.5    | iaa.Affine(rotate=(-15, 15)) | Rotate from -15° to 15°    |
| 0.5    | iaa.Multiply((0.8, 1.2))     | Multiply Values from 0.8 to 1.2 &rarr; augment brighness | 
| 0.5    | iaa.Affine(scale=(0.8, 1.2)))| Zoom in and out from 0.8 to 1.2 |

- **Last image:**
![augmentation_1_last_image](uploads/9dba33756d1f300f720ac954c5eaa9c3/epoch999.png)

- **Loss**
   - Does not overfit.
   - Some peaks in the training loss
   - Validation loss is twice as high as training loss &rarr; train longer

![Loss_Augmentation_1](uploads/657c3d4ccbe3283070868d46029452c0/Unknown.png)

- **False positive: highest MSE**
   - Have a lot of noisy space around the hand
   - Not common angles
   - Black image

![false_positive_augmentation_1](uploads/0a8c490382dc4f091ce507805579cf8e/Unknown-3.png)

- **False negative: lowest MSE**
   - Common angles
   - Space around the hand is not to noisy 

![false_negative_augmentation_1](uploads/50bbfe454485bc5a88bc9de4c70d3cb7/Unknown-5.png)

- **True negative: lowest MSE**

![true_negative_augmentation_1](uploads/98d06dc02051b6496a53d5aa40b94792/Unknown-4.png)

- **True positive: highest MSE**
   - Images with a lot of noise
   - Uncommon angles

![true_positive_augmentation_1](uploads/04572a3056e870999b593b61176f3ad7/Unknown-2.png)

### Augmentation 2: Flip Hand

- **General parameter:**

| Parameter                    | Metrics                             |
| -----------------------------| ----------------------------------- |
| batch_size: 32               | f1-score: 0.7373493975903614         |
| hist_equalization: True      | mse: 0.0021393178                   |
| image_resolution:(256, 256)  | optimal mse threshold: 0.0005970913|
| num_epochs: 500              | roc-auc: 0.45168714041362146         |

- **Augmentation parameter:**


| Parameter                    | Augmentation               |
| -----------------------------| ---------------------------|
| iaa.Fliplr(0.5)              | Flip horizontally with 50% |

- **Last image**

![augmentation_2_last_image](uploads/667f323f1a6314712d6ec1f1479d9f0c/epoch499.png)
 
- **Loss**
   - Does not overfit.

![Loss_Augmentation_2](uploads/cd5491a18db2079812f8cae70cd669e2/Unknown-5.png)

- **False positive: highest MSE**
   - Have a lot of noisy space around the hand
   - Not common angles
   - Black image

![false_positive_augmentation_2](uploads/a768a3a3f3f3d2fcbf88b9069868d3ac/Unknown-3.png)

- **False negative: lowest MSE**
   - Common angles
   - Space around the hand is not to noisy 

![false_negative_augmentation_2](uploads/90917cdfd599d6a211fc6ae543d61822/Unknown.png)

- **True negative: lowest MSE**

![true_negative_augmentation_2](uploads/daac1f562e09060969355ab62997060f/Unknown-2.png)

- **True positive: highest MSE**
   - Images with a lot of noise
   - Uncommon angles

![true_positive_augmentation_2](uploads/234307d0c4ce96cc8d603c4854317bc2/Unknown-4.png)