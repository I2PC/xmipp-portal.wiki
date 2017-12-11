

## classify_analyze_cluster


### Purpose

This program analyzes the compactness of a cluster. It needs the selfile of the images assigned to the cluster, and the cluster representative. Then, it performs a PCA decomposition of the images assigned to the cluster with a given number of PCA components (option -NPCA). The program also allows to align the images in the cluster to the cluster representative and to produce a selfile with the "cluster core" (those images whose Mahalanobis distance to the class representative is not larger than a certain threshold (-maxDist)).
### Usage


```

$ classify_analyze_cluster ...


```

 __Parameters__

* `` Set of images to analyze
* `` Cluster representative
* `` If this flag is set, the images in the cluster will be aligned to the representative and written with the extension given in -oext
* `` Used only if -produceAligned is set.
* ` -NPCA [d`2]= Number of PCA dimensions to analyze the cluster
* ` -iter [N`10]= The PCA algorithm is iterative, this number controls the number of iterations to estimate the PCA basis.
* ` -maxDist [d`2]= Maximum Mahalanobis distance from the cluster representative. Typical values range from 1.5 (more restrictive) to 3 (less restrictive).
* `` By default, the program concentrates on the largest circle inside the image squares. Use this option to consider the whole image.



The [rootname] is the name of the selfile without the last extension (.sel). The output files are`[rootname]_score.txt` (Mahalanobis distance of each image to the cluster representative),`[rootname]_score.txt`,`[rootname]_pca.sel` (selfile with the images within the required distance),`[rootname]_outliers.sel` (selfile with the images outside the required distance),`[rootname]_pcabasis*.xmp` (images representing the directions of maximum variation in the cluster).
### USER's COMMENTS



--[[Main.CoSS]] - 23 Mar 2010
