## Text Clustering

### Outline

* Overview
* Considerations
* Clustering Algorithms: K-Means, Agglomerative, DBSCAN
* Visualizing and Evaluating Clusters
* Resources

### Overview

Clustering is an application of unsupervised learning. The goal is to discover structure in the dataset, rather than to  predict an answer or outcome. Success = the user finds the clusters to be meaningful and useful.

Terminology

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

* Choosing the number of clusters, for algorithms that require it as a parameter
  * A "knee" method is often suggested but can be [problematic to implement](https://www.google.com/search?rls=com.microsoft%3Aen-US%3AIE-Address&biw=1920&bih=934&tbm=isch&sa=1&ei=8HjvWtjzHIKyggfmtpvoBw&q=choosing+k+for+clustering&oq=choosing+k+for+clustering&gs_l=img.3...84783.87678.0.87785.25.13.0.0.0.0.433.1785.0j5j1j1j1.8.0....0...1c.1.64.img..17.5.1328...0j0i67k1j0i30k1j0i8i30k1j0i24k1.0.WONbVR5PDPg#imgrc=St7axwm28C9ogM:&spf=1525643646210).
  * Often, the choice is based on subjective evaluation of results for different choices of cluster number.
* Choosing a distance measure
  * Euclidean: L<sub>1</sub> norm, L<sub>2</sub> norm
  * Non-Euclidean: Jaccard distance, cosine distance, edit distance
* Complete or incomplete clustering
  * Should all documents be assigned to a cluster, or might there be outliers that should be left unassigned?
* Hard or soft clustering
  * Hard clustering: Each document belongs to only one cluster
  * Soft clustering: Each document is represented by a distribution over clusters
* How to extract topics from each cluster
  * 
* Connectivity, density-based, ...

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

Advantages:
* Simple and relatively efficient

Disadvantages: 
* Has trouble with non-spherical clusters or clusters with very different sizes/densities

### Hierarchical Agglomerative Clustering

Procedure:
* Start with each point in its own cluster
* Merge the two "closest" clusters
* Repeat

This results in a [dendrogram](https://www.google.com/imgres?imgurl=https%3A%2F%2Fi.ytimg.com%2Fvi%2FXJ3194AmH40%2Fmaxresdefault.jpg&imgrefurl=https%3A%2F%2Fwww.youtube.com%2Fwatch%3Fv%3DXJ3194AmH40&docid=q3XGWbJ4avq0rM&tbnid=oSx9yxnx5DUgIM%3A&vet=1&w=1280&h=720&bih=934&biw=1920&ved=0ahUKEwiJxsyUs-_aAhUIVN8KHd9jBXMQMwhfKBgwGA&iact=c&ictx=1). Later, decide where to cut the dendrogram.

How to define distance between clusters: Linkage
* Single, complete, average, ...

### Visualizing and Evaluating Clusters

* Internal criteria
  * High intra-cluster similarity and low inter-cluster similarity
* External criteria
  * Purity
  * Normalized mutual information

### Resources

* [Introduction to Statistical Learning, Chapter 10: Unsupervised Learning](http://www-bcf.usc.edu/~gareth/ISL/ISLR%20Seventh%20Printing.pdf)
* [Introduction to Information Retrieval](https://nlp.stanford.edu/IR-book/html/htmledition/irbook.html)
* [sklearn User Guide, Section 2.3: Clustering](http://scikit-learn.org/stable/modules/clustering.html)

