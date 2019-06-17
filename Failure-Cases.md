# Failure Cases

## Baseline Model

### False Negative
Reasons for false negative:
  - relatively small images with a lot of black space
  - relatively little noise
  - common hands except for the arm without hand (why can the model reconstruct this so good?) and one with only parts of the hand

![baseline_false_negative](uploads/e58ac173a04f7303549d5cb986130d89/baseline_false_negative.png)

### False Positive
Reasons for false positive:
  - a lot of noise around the hand → masking might help
  - Maybe exclude the black image with noise. We can see that the model can distinguish between hands/arms and other things

![baseline_false_positive](uploads/919bded822d82f90cba0fcfb3b40c13f/baseline_false_positive.png)


