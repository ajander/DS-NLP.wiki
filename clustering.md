## Clustering
References: 
*  [Stanford's Mining of Massive Data Sets, Chapter 7](http://infolab.stanford.edu/~ullman/mmds/ch7.pdf)
*  [David Blei's Hierarchical clustering slide deck](http://www.cs.princeton.edu/courses/archive/spr08/cos424/slides/clustering-2.pdf)

### Clustering Strategies
1. Hierarchical - Each point starts in its own cluster. In each step, a choice is made about which clusters to merge. Some criterion must be used to decide when to stop merging. ("Agglomerative" clustering refers to the merging of clusters in this type of bottom-up approach.)
2.  Point Assignment - Points are assigned to the cluster in which they best fit. Requires an initial phase in which initial clusters are estimated. 

### Curse of dimensionality
In high dimensions:
1.  Almost all pairs of points are about the same distance from one another
2.  Almost all pairs of vectors are approximately orthogonal to one another

### Hierarchical Clustering
One must decide how to define intercluster distances, to determine when to merge two clusters. One method is to use distance between cluster centroids. Other options are the distance between the closest points in the two clusters (_single-linkage_), the distance between the furthest points in the two clusters (_complete linkage_) or the average distance between all pairs of points in the two clusters. 

If the space is non-Euclidean (e.g., uses a distance metric such as Jaccard distance), then it is not possible to calculate centroid coordinates. Instead, you would select a cluster member that is most representative of the cluster. This is called the "clustroid". 

Another decision to be made is when to stop clustering. Two common methods are to decide apriori how many clusters you want, or to stop when merging additional clusters no longer provides an improvement in some defined cluster "goodness" metric. You might set a threshold for cluster radius or diameter or for cluster density, or require that average cluster diameter increase only gradually - a sudden jump indicating a bad cluster has been formed. 

The downsides of hierarchical clustering are that it doesn't scale well and that it can't undo what was done in a previous step.

A dendrogram is a way of visualizing the clusters at each step; it is a sequence of mergings. 

### Point Assignment Algorithms

**K-means**

## Recent Approaches

Hierarchical Attention Networks - Achieve good results for document classification

### Topic Modeling

[Topic Modeling with topic coherence pipeline in gensim](https://markroxor.github.io/gensim/static/notebooks/topic_coherence_tutorial.html)

[A longer tutorial on LDA in gensim, end-to-end](https://www.machinelearningplus.com/nlp/topic-modeling-gensim-python/)

#### Evaluating Topic Model

* Don't use perplexity
* Use semantic coherence (gensim has implementation)
  * Need to use a held-out reference corpus. For example, Wikipedia (if your own data should have topics similar to those you'd find on Wikipedia)
  * [jhlau on github, topic interpretability](https://github.com/jhlau/topic_interpretability), from paper Machine Reading Tea Leaves: Automatically Evaluating Topic Coherence and Topic Model Quality
  * [Exploring the Space of Topic Coherence Measures](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.662.7267&rep=rep1&type=pdf), [palmetto on GitHub](https://github.com/dice-group/Palmetto)
* Can try word intrusion, but it relies on human assessment

#### Visualizing Topic Model

pyLDAvis


