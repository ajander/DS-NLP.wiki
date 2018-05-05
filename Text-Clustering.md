## Text Clustering

### Overview

Unsupervised. Trying to discover structure in the dataset, vs. predicting a right/wrong answer.

### Resources

* [Introduction to Statistical Learning, Chapter 10 Unsupervised Learning](http://www-bcf.usc.edu/~gareth/ISL/ISLR%20Seventh%20Printing.pdf)


Two best-known clustering algorithms:
* K-Means 
* Hierarchical 

Considerations:
* What distance measure to use?
* Assign each document to a cluster, or let some remain unassigned?
* Hard vs. soft clustering - hard = each document belongs to one cluster, soft = each document represented by a distribution over clusters
* How to measure goodness of clusters?
* How to label clusters? (e.g., how to find the topic of each cluster)