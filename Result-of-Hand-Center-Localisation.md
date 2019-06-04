**Issue:** Locate the center of hand

**Algorithm:**

-Find the hand

-Crop the image and save it



**Problem: **How to find the hand?

**Solution performed: **

-Created a TensorFlow object detection model

-Labelled around 100+ hands manually

-Trained the model using a CNN




**Result:**

Something like this:

![Screenshot_2019-05-25_at_11.41.06_PM](uploads/7c09a055966869c02690ff88c4f3021e/Screenshot_2019-05-25_at_11.41.06_PM.png)

After running the script on 4500+ images, we managed to keep only the required part in the image:

Before:

![image1](uploads/b61543ca343fb99960f6796e3ac71ce3/image1.png)


After:

![image1_cropped](uploads/c1fa026dfdded16f994607d037466730/image1_cropped.png)

Before:

![image1](uploads/2f6a177ac5bd9b34f7dfdd6bc1b7ade0/image1.png)

After:

![image1_cropped](uploads/d3f9651e5bbeede6fac0c869a3923582/image1_cropped.png)

But it does not always work like this:

Before:

![image3](uploads/c1f01f9937f3ee3b4e1a18b0cf80fe44/image3.png)

After:

![image3_cropped](uploads/6ac8cae6331563475c1f46ba4189461b/image3_cropped.png)

**Because:**

-Image is tilted

-Label is too close to hand

-Model created a much bigger box