This project provides user with a tool of interactive clustering to insight data distribution and cohort discovery. 

#Clustering Algorihtm

In the project, we mainly use spark biult-in clustering algorithm "KMeans". 

#Hierarchical Interactive Clustering 

If one sub-cluster's size is more than given number (e.g.: 100), the sub-cluster would split by "Kmeans". The whole process is a recursive method.

