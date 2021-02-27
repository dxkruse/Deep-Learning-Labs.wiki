Description: 
![](https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%206/Screenshots/description.JPG)

Objective:
To apply K Means Clustering, Feature Scaling, and PCA

Design/Implementation:
This code does the following...
 - reads in the data
 - removes null values
 - performs the elbow method to find most optimal number of clusters
 - applies K Means Clustering to original data as well as a scaled version and a PCA version of the data.
![](https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%206/Screenshots/Prob1.JPG)

The silhouette scores are as follows:
Unmodified = 0.46
Scaled = 0.26
PCA = 0.57
![](https://github.com/dxkruse/Deep-Learning-Labs/blob/main/Lab%206/Screenshots/results.JPG)

Conclusion:
I learned about using K Means Clustering to group similar clusters together, how to get more accurate results by using PCA to reduce dimensions, and how to scale features.