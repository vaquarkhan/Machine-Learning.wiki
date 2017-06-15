Welcome to the Machine-Learning wiki!

**What is Machine Learning?**

Two definitions of Machine Learning are offered. Arthur Samuel described it as: "the field of study that gives computers the ability to learn without being explicitly programmed." This is an older, informal definition.

Tom Mitchell provides a more modern definition: "A computer program is said to learn from experience E with respect to some class of tasks T and performance measure P, if its performance at tasks in T, as measured by P, improves with experience E."

Example: playing checkers.

E = the experience of playing many games of checkers

T = the task of playing checkers.

P = the probability that the program will win the next game.

In general, any machine learning problem can be assigned to one of two broad classifications:

Supervised learning and Unsupervised learning.



**Type of Machine learning Algo**

- Supervised learning
- Unsupervised learning
- Reinforcement learning recommend-er systems
- Practical advice for applying learning algorithms 


**Supervised Learning**

In supervised learning, we are given a data set and already know what our correct output should look like, having the idea that there is a relationship between the input and the output.

Supervised learning problems are categorized into **"regression"** and **"classification"** problems. In a regression problem, we are trying to predict results within a continuous output, meaning that we are trying to map input variables to some continuous function. In a classification problem, we are instead trying to predict results in a discrete output. In other words, we are trying to map input variables into discrete categories.

Example 1:

Given data about the size of houses on the real estate market, try to predict their price. Price as a function of size is a continuous output, so this is a regression problem.

We could turn this example into a classification problem by instead making our output about whether the house "sells for more or less than the asking price." Here we are classifying the houses based on price into two discrete categories.

Example 2:

(a) Regression - Given a picture of a person, we have to predict their age on the basis of the given picture

(b) Classification - Given a patient with a tumor, we have to predict whether the tumor is malignant or benign

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQsmNBjnJzV89vBCPRHydbko8Xun2jk7NfFP7szSLhWIJyvqkWWtw)



![](https://lh3.googleusercontent.com/-9Z_ULyt76m8/U_TxkCDaLzI/AAAAAAAACHg/tPSa8XRxaDw/w1002-h859/supervised_learning_flowchart.png)

 

**UNSupervised Learning**

supervised learning is where you only have input data (X) and no corresponding output variables.

The goal for unsupervised learning is to model the underlying structure or distribution in the data in order to learn more about the data.

These are called unsupervised learning because unlike supervised learning above there is no correct answers and there is no teacher. Algorithms are left to their own devises to discover and present the interesting structure in the data.

Unsupervised learning problems can be further grouped into clustering and association problems.

Clustering: A clustering problem is where you want to discover the inherent groupings in the data, such as grouping customers by purchasing behavior.
Association:  An association rule learning problem is where you want to discover rules that describe large portions of your data, such as people that buy X also tend to buy Y.
Some popular examples of unsupervised learning algorithms are:

k-means for clustering problems.
Apriori algorithm for association rule learning problems.


**Supervised learning vs Unsupervised learning**

![](http://nyghtowlblog.files.wordpress.com/2014/04/ml_algorithms.png?w=535&h=311)

![](https://image.slidesharecdn.com/bmvass2014breckonml-140709055858-phpapp01/95/machine-learning-fro-computer-vision-a-whirlwind-of-key-concepts-for-the-uninitiated-7-638.jpg?cb=1405575596)

![](http://devzum.com/wp-content/uploads/2015/05/best-machine-learning-cheat-sheets1.jpg)
