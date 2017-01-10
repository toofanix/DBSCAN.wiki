Welcome to the DBSCAN wiki!
This is the DBSCAN algorithm for cluster detection. It essentially classifies all the points in the dataset into points that are either noise, or points on the periphery of a cluster or points that are in the interior of a cluster.

Furthermore, points that are not noise are also separated in to different clusters based on reachability/linkage.

This code is implementation of the paper: Martin Ester, Hans-Peter Kreigel, jorg Sander, Xiaowei Xu, " A Density-Based Algorithm for Discovering Clusters in Large Spatial Databases with Noise", Proceedings of 2nd International Conference on Knowledge Discovery and Data Mining, 1996.

The script 'Test_DBSCAN.m' uses the 'test1.txt' dataset for the cluster analysis.

Raw Data:
![Raw_data](https://github.com/toofanix/DBSCAN/blob/master/Raw_data.png)

In the script I have used k = 50 and eps = 0.26. One has to be careful while selecting these parameters.
DBSCAN is not very flexible in the sense that if the clusters varied too much in size or density, then the algorithm may mis-classify the clusters. In such cases, HDBSCAN or OPTICS algorithms can be used, as they are more flexible.

In my case, for the current example my clusters do not vary too much in terms of local density and hence DBSCAN works well.

Classification of points based on DBSCAN:
![Overall_image_with_noise](https://github.com/toofanix/DBSCAN/blob/master/Overall_DBSCAN.png)

Image after removing the noise:
![After_removing_noise](https://github.com/toofanix/DBSCAN/blob/master/Cluster_DBSCAN.png)

Here is an example of the cluster selected by DBSCAN:
![Example_cluster](https://github.com/toofanix/DBSCAN/blob/master/Excample_cluster_DBSCAN.png)

Advantages:
 1. Unlike K-Means you don't have to know numbers of clusters beforehand.
 2. Helps in estimating and removing noise.




