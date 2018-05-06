## Text Clustering

### Overview

Unsupervised. Trying to discover structure in the dataset, vs. predicting a right/wrong answer.

### Applications of Text Clustering

* If one document in a cluster is relevant to your search, we assume the others are, too

### Resources

* [Introduction to Statistical Learning, Chapter 10: Unsupervised Learning](http://www-bcf.usc.edu/~gareth/ISL/ISLR%20Seventh%20Printing.pdf)
* [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/html/htmledition/irbook.html)
* [sklearn User Guide, Section 2.3: Clustering](http://scikit-learn.org/stable/modules/clustering.html)

Considerations:
* What distance measure to use?
  * Euclidean distance
  * Cosine distance
  * Kullback-Leibler divergence
* Assign each document to a cluster, or let some remain unassigned?
* Hard vs. soft clustering - hard = each document belongs to one cluster, soft = each document represented by a distribution over clusters
* Stopping criterion - Clustering is iterative, how to decide when to stop iterations?
* How to measure goodness of clusters?
* How to label clusters? (e.g., how to find the topic of each cluster)
* Connectivity, density-based, ...

Two best-known clustering algorithms:
* K-Means 
* Hierarchical 

### K-Means Clustering

[YouTube animation of k-means clustering](https://youtu.be/5I3Ei69I40s)  
[Visualizing k-means clustering](http://stanford.edu/class/ee103/visualizations/kmeans/kmeans.html) - Importance of choosing number of clusters, impact of random initializations of cluster centers

Need to decide apriori how many clusters you want.
* One way to do this is do fixed number of iterations for various choices of k. Look at RSSmin for each k and find "knee".

Objective: Minimize average squared distance between points and cluster centers (centroids). Assumes input vectors are length-normalized.

Possible stopping criteria:
* Fixed number of iterations
* No change in cluster centers from one iteration to the next
* RSS (residual sum of squares) falls below a threshold
* Decrease in RSS falls below a threshold (RSS begins to decrease more slowly, approaching convergence)

### Hierarchical Agglomerative Clustering

Procedure:
* Start with each point in its own cluster
* Merge the two "closest" clusters
* Repeat

This results in a [dendrogram](https://www.google.com/imgres?imgurl=https%3A%2F%2Fi.ytimg.com%2Fvi%2FXJ3194AmH40%2Fmaxresdefault.jpg&imgrefurl=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DXJ3194AmH40&docid=q3XGWbJ4avq0rM&tbnid=oSx9yxnx5DUgIM%3A&vet=1&w=1280&h=720&bih=934&biw=1920&ved=0ahUKEwiJxsyUs-_aAhUIVN8KHd9jBXMQMwhfKBgwGA&iact=c&ictx=1). Later, decide where to cut the dendrogram.

How to define distance between clusters: Linkage
* Single, complete, average, ...

### Evaluating Clusters

* Internal criteria
  * High intra-cluster similarity and low inter-cluster similarity
* External criteria
  * Purity
  * Normalized mutual information
  * 