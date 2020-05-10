# ICP 14 (Apache Spark MLIB)
## Introduction
MLib is Apache Spark's scalable machine learning library. In this ICP, I applied different machine learning algorithms using Mlib on different data sets. Few categories of machine learning algorithm are classification - predict class from observations, clustering - group observations into meaningful groups, regression - predict value from observations. In this ICP, i applied naive bayes, decision tree, random forest, kmeans clustering, linear regression and logistics regression algorithms.

### Input
* Loading adult dataset and creating data-frame. Also changing the schema (casting string to integer for number cols). After that i am creating train and test dataset. 
 ![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/1.PNG)
* Naive Bayes classification algorithms. Creating a multinational naive bayes model and training the model on train dataset. Testing the performance of the model on test dataset and printing the test accuracy. 
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/2.PNG)
* Decision tree classification algorithm. Creating decision tree model, training on train dataset and testing the performance of the model on test dataset.
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/3.PNG) 
* Random forest classification algorithm. Creating random forest classifier model, training on train dataset and testing the performance of the model on test dataset.
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/4.PNG) 
* K-means clustering algorithm. K-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. Performing k-means clustering on diabetic dataset. 
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/5.PNG) 
* Linear regression algorithm. Applied linear regression algorithm on auto imports data. 
 ![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/6.PNG) 
* Logistic regression algorithm. Applied logistic regression algorithm on auto imports data. 
 ![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/6.PNG) 

### Output
* Naive Bayes algorithm output
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out2.PNG)
* Decision tree algorithm output
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out3.PNG)
* Random forest algorithm output
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out4.PNG)
* K-means clustering algorithm output
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out5.PNG)
* Linear regression algorithm ouptput
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out6.PNG)
* Logistic regression algorithm ouptput
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out7.PNG)

## Issues/Limitations
I haven't run into any issues in this ICP. However, few of my test accuracy were low and that can be improved. 
## References
https://spark.apache.org/docs/2.0.0/api/python/pyspark.mllib.html#pyspark.mllib.classification.LogisticRegressionModel
