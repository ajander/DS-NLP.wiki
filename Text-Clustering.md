## Text Clustering

### Outline

* Overview
* Considerations
* Clustering Algorithms: K-Means, Agglomerative, DBSCAN
* Visualizing and Evaluating Clusters
* Resources

### Overview

Clustering is an application of unsupervised learning. The goal is to discover structure in the dataset, rather than to  predict an answer or outcome. Success = the user finds the clusters to be meaningful and useful.

**Terminology**

* Document: An individual sample of text. For example, a tweet, a news article, a consumer complaint.
* Tokens: The units of which a document is composed. Usually token = word.
* Corpus: A collection of documents.
* Vocabulary: The collection of tokens that appear in the corpus.

In text clustering, we try to group similar documents into clusters. Some possible applications:

* Finding topics in issue descriptions that have been categorized as "Other"
* Finding themes in consumer complaint descriptions
* Customer segmentation for marketing
* Clustering genetic sequences to find genes with similar functions

### Considerations

In choosing an algorithm:
* What is the expected structure of the data?
  * Flat vs. hierarchical
  * Clusters defined by shape/size, density, connectivity, ...
  * [Different algorithms work better for different cluster types](http://scikit-learn.org/stable/modules/clustering.html#overview-of-clustering-methods)
* Complete or partial clustering
  * Should all documents be assigned to a cluster, or might there be outliers that should be left unassigned?
* Hard or soft clustering
  * Hard clustering: Each document belongs to only one cluster
  * Soft clustering: Each document is represented by a distribution over clusters

Once an algorithm has been selected:
* Choosing the number of clusters, for algorithms that require it as a parameter
  * An "elbow" method is often suggested but can be problematic to implement (see image below).
  * Often, the choice of number of clusters is based on subjective comparative evaluation of results.
* Choosing a distance measure
  * Euclidean: L<sub>1</sub> norm, L<sub>2</sub> norm
  * Non-Euclidean: Jaccard distance, cosine distance, edit distance
* Perform dimensionality reduction before clustering?
  * e.g., PCA, NMF
  * Reduce sparse vectors with high dimensionality to more dense vectors with lower dimensionality
* How to extract topics from clusters

<img src="https://i.imgur.com/0GwbKSF.png" width="60%" caption="https://youtu.be/VZqn8HHewkY">  

### K-Means Clustering

Algorithm:
1. Randomly select __k__ points as initial cluster centroids
2. Form clusters by assigning each data point to the closest cluster center
3. Recompute the cluster centroids based on the points in the cluster
4. Repeat steps 2 and 3 until the centroids no longer change

[Visualization of the algorithm](http://stanford.edu/class/ee103/visualizations/kmeans/kmeans.html)

Code implementation of k-means on documents preprocessed into tfidf array:


Advantages: Simple and relatively efficient  
Disadvantages: Has trouble with non-spherical clusters or clusters with very different sizes/densities

### Hierarchical Agglomerative Clustering

Algorithm:
1. Initially, define each point as a cluster
2. Compute the proximity between clusters
3. Merge the two closest clusters
4. Repeat steps 2 and 3 until only one cluster remains
5. Retrieve clusters from the desired level of the dendrogram.

![agglomerative clustering](https://i.imgur.com/7n4yczC.png)

How to define distance between clusters: Linkage
* Single, complete, average, ...

Code implementation of agglomerative clustering on documents preprocessed into tfidf array:


Advantages and disadvantages: ...

### DBSCAN

Algorithm:
1. Label all points as core, border, or noise points based on __eps__ and __min_samples__ parameters
2. Eliminate noise points
3. Connect any core points that are within __eps__ of each other
4. Make each group of connected core points into a cluster
5. Assign border points to the cluster of their associated core point

![Core, border, and noise points](https://i.imgur.com/phko0ix.png)

Methods for choosing __eps__ and __min_samples__:
* k-dist:
  * Compute k<sup>th</sup> nearest neighbor distance (k-dist) for all data points for some value of k
  * Plot them in increasing k-dist order
  * Find the k-dist at which a sharp change occurs. Use this for __eps__ and use k for __min_samples__
* Grid search:
  * Repeat DBSCAN clustering with different choices of __eps__ and __min_samples__
  * Select the values that result in a suitable number and size of clusters

### Visualizing and Evaluating Clusters

* Qualitative/subjective
  * Sensible topics
  * Reasonable distribution of documents across topics
* Quantitative
  * Silhouette score: A measure of how close each point in one cluster is to points in the neighboring clusters (ranges from -1 to 1, higher = better)
  * Calinski-Harabaz index: Basically, a ratio of between-cluster dispersion to within-cluster dispersion (higher = better)

### Resources

* [Introduction to Statistical Learning, Chapter 10: Unsupervised Learning](http://www-bcf.usc.edu/~gareth/ISL/ISLR%20Seventh%20Printing.pdf)
* [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/html/htmledition/irbook.html)
* [Introduction to Data Mining, Chapter 8: Cluster Analysis: Basic Concepts and Algorithms](https://www-users.cs.umn.edu/~kumar001/dmbook/ch8.pdf)
* [sklearn User Guide, Section 2.3: Clustering](http://scikit-learn.org/stable/modules/clustering.html)

