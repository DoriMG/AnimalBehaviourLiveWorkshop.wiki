Once you have expressed your vocalizations as vectors of manual or latent features, you can use these features to more easily do a bunch of analyses. Here, we'll focus on two: clustering and classification

## Clustering
Clustering describes finding clusters of points that are similar to each other. There are tons of different algorithms to do clustering (see an overview [here](https://scikit-learn.org/stable/modules/clustering.html)). For an interesting study on clustering of baboon vocalization data, which is graded, see [Wadewitz et al (2015)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0125785).

### K-means
Probably the most-used clustering algorithm. In short, the way it works is it initialize K different points as putative mean cluster points and assigns all points to the mean it is closest too. Then, from the points a new mean for each of the clusters is calculated, and the points are re-assigned. Again, a new mean is calculated, and this is iterated until the mean doesn't change any further. The algorithm requires the number of clusters as an input. 

### HDBSCAN
HDBSCAN is a density-based type of clustering, which aims to find points that are close together in space. It doesn't require all points to have a common centroid, which allows for clusters that are differently shaped, like a ring. In addition, it is a fuzzy type of clustering, meaning each point gets a likelihood score for belonging to each cluster. This is useful for analysing more graded data (see [Wadewitz et al (2015)](https://journals.plos.org/plosone/article?id=10.1371/journal.pone.0125785)). 

## Classification
Classification allows you to predict a class (e.g. call type, caller ID) from the vocalization features. This may be useful to investige what information is contained within the vocalizations. Again, there's tons of ways to do this (see [here](https://scikit-learn.org/stable/auto_examples/classification/plot_classifier_comparison.html)). We'll focus on a random forest classifier.

### Random forest classifier
A random forest classifier is a group of decision trees (basically fancy flowcharts) that you fit onto your data. It works well for non-linear problems and is good at avoiding overfitting, making it useful for bioacoustics problems. In addition, by looking at the relative feature importance, it can tell you what feature is most informative about a certain characteristic.