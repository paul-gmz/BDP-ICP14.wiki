# ICP 14 (Apache Spark MLIB)
## Introduction
MLib is Apache Spark's scalable machine learning library. In this ICP, I implemented different machine learning algorithm using Mlib. Few categories of machine learning algorithm are classification - predict class from observations, clustering - group observations into meaningful groups, regression - predict value from observations. In this ICP, i implemented naive bayes, decision  tree, random forest, kmeans, linear regression and logistics regression.

### Input
* Loading adult dataset and creating data-frame. Also changing the schema (casting string to integer for number cols). After that i am creating train and test dataset. 
 ![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/1.PNG)
* Naive Bayes classification algorithms. Creating a multinational naive bayes model and training the model on train dataset. Testing the performance of the model on test dataset and printing the test accuracy. 
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/2.PNG)

### Output
* Naive Bayes algorithm output
![](https://github.com/paul-gmz/BDP-ICP14/blob/master/Documentation/out2.PNG)

## Issues/Limitations
I haven't run into any issues in this ICP. However, few of my test accuracy were low and that can be improved. 
## References
https://spark.apache.org/docs/2.0.0/api/python/pyspark.mllib.html#pyspark.mllib.classification.LogisticRegressionModel
