To find anomalies **without any supervision** is not exactly an easy task.

We need to ask our computer to do this without any single label:

![image](uploads/de6365afa642d1c3914bbf42c55baed7/image.png)

*Source: Stanford's own result with supervised learning*


However, after carefully examining a lot of supervised algorithms and a lot of different segmentation techniques, we came up with one solution that seems to works (sometimes).

To detect the anomalies:
1.  We first loaded the image into grayscale format:

![image](uploads/226836b0f2e28d4f1fdf1778ae0903cf/image.png)

2. Then we factorise the image as a **product** of **weight** and **influence** by using *Non negative matrix factorisation*:

![image](uploads/4e2f35b73834865edaa597fe6947730b/image.png)

This **image above** is reconstructed by using **50 features**. Reducing the features reduces the sensitivity of algorithms.

**10 features** reconstruction:

![image](uploads/f8bc024bbf902da4d792cf870eef3ca7/image.png)

3. Now, we analyse the **weight** matrix:

![image](uploads/9305954d2bcceac1caba7344d58c2498/image.png)

We can see that there are some **anomalies** at the **bottom**.
We find these anomalies(or outliers) by using the *DBSCAN* algorithm.

Similarly, we analysed the **influence** matrix.

After combining both weight and influence and detecting the anomalies, we came up with the following result:

![image](uploads/9101cbe0638794c006d52e70007244da/image.png)

On the right, there is the original image.
On the left, you can see the portions cut by the algorithm where it felt that something is not right.