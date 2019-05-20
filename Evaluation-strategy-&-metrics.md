## Train/validation/test split

Ideal  train-validation-test split will look like: 
- each subset has different patients
- training only on normal images
- ideally: the same nuber of positives/negatives in validation/test dataset
![image](uploads/59326721b896e64d384fdc1cc6b5557d/image.png)

But if we want balanced number of labels in validation-test subset, the train set will be really small (50% only). Remember the distribution of labels:
![image](uploads/a437100a4a25c739d08e81e9fa58e9ef/image.png)

1. **Train subset**. 
   - Size: 3855
   - Percentage from original data: 0.695471766191593
   - Percentage of negative samples in subset: 1.00. So that we train on normal images.
   - Number of patients in subset: 1381
2. **Validation subset**. 
   - Size: 859
   - Percentage from original data: 0.15497023272596067
   - Percentage of negative samples in subset: 0.11525029103608847
   - Number of patients in subset: 294
3. **Test subset**
   - Size: 829
   - Percentage from original data: 0.14955800108244632
   - Percentage of negative samples in subset: 0.12665862484921592
   - Number of patients in subset: 295

## Evaluation metric
- In validation/test subset - sort all images by MSE values.
- Define threshold by ROC analysis, calculate AUC
- Calculate F1-score:

```math
{\displaystyle F_{1}=\left({\frac {\mathrm {recall} ^{-1}+\mathrm {precision} ^{-1}}{2}}\right)^{-1}=2\cdot {\frac {\mathrm {precision} \cdot \mathrm {recall} }{\mathrm {precision} +\mathrm {recall} }}}.
```