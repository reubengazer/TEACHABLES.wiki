### Article Takeaways:

* there are multiple ways of computing a value of "correlation" between variables
* a correlation coefficient reveals limited information about the "association" between two variables
* two variables can be clearly associated, but have a correlation coefficient of 0
* correlation coefficients are a poor way of determining variable association 

**Update: In the time since I've written this, I came across [an article](https://towardsdatascience.com/rip-correlation-introducing-the-predictive-power-score-3d90808b9598) that tackles this exact concept and provides a more universal measure of "related-ness" than linear correlation.**

## Introduction
We often compute the _correlation_ between two features/variables to produce some metric of "similarity" or "association" between the features. More colloquially, we might say that two features are _correlated_ if there is some recognizable pattern between the values in one and the other. We confirm this by Googling the definition of _correlation_, and find:

> Correlation: a mutual relationship or connection between two or more things. 
>> Eg. "research showed a clear correlation between recession and levels of property crime"

Correlation is often sought in the form of a _correlation matrix_, where an ML engineer would examine the relationships between a number of features in a model, and attempt to remove features which are _highly correlated_ with other features (more on this later). Each cell in this matrix houses a single number, somehow defining the "correlation" between the two features at that place in the matrix. But how is this number computed, and how should we interpret it? Are there different ways of computing correlation? And, how large does correlation have to be to be enough to remove a feature from a model?

This article answers the following questions, related to the generic concept of _correlation_:

1. What exactly _is_ correlation?
2. **Why** would we compute correlation between two features?
3. **How** does one actually compute the correlation?
4. **What** does the value of the correlation statistic(s) tell us?
5. Why should we **be careful in interpreting correlation**?

## What is correlation?

There are two definitions of _correlation_, depending on whether we are speaking colloquially or statistically. Given two variables X and Y of length _n_, one might say that two features are _correlated_ if:

**Generic English-ey Definition**: there is some "association" between the variables, in that they are related to each other _in some unspecified way_, but are nonetheless related (eg. you plot them in the X, Y plane and there is some visual pattern)

**Specific Statistical Definition**: the value of tsome "correlation coefficient" is non-zero

There are different ways of computing a single number that represents correlation, called a _correlation coefficient_. We begin with the most popular: _Pearson's Correlation Coefficient_, _r_<sub>xy</sub>. 

**Pearson's Correlation Coefficient, r<sub>xy</sub>**

The default "correlation method" for pandas DataFrame objects is _df.corr()_. This produces a correlation matrix, where in each cell resides a number between -1 and 1. This number is the Pearson Correlation Coefficient for the two features that comprise that particular cell. 

The formula to compute the _Pearson's correlation coefficient_ between two features X and Y is:

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/2b9c2079a3ffc1aacd36201ea0a3fb2460dc226f)

where _n_ is sample size, x<sub>i</sub>, y<sub>i</sub> are the individual sample points and the "barred" values are the means of those features. 

But what does the Pearson Correlation Coefficient actually tell us about the relationship of X and Y? Check out the following image of various X, Y plots with the associated r<sub>xy</sub>:

![](https://upload.wikimedia.org/wikipedia/commons/0/02/Correlation_examples.png)

The above image is certainly surprising. Specifically, the third row - these plots show clear visual patterns between the X and Y variables, in that we would colloquially state, "these variables are clearly related to each other". Yet their Pearson correlation coefficient is exactly 0. **This is because Pearson's correlation coefficient, r<sub>xy</sub>, denotes the _linear similarity_ of two features.** The closer two variables are to representing a linear relationship, the closer their respective r<sub>xy</sub> value will be to either +1 or -1 (+1 for positive slope, -1 for negative slope). The key takeaways are:

<p align=center>
<b>Pearson's Correlation Coefficient (r<sub>xy</sub>) only tells us if two features are <u>linearly related</u>.</b>
</p>

and, that:

<p align=center>
<b>Two features can be clearly related in a non-linear way and have a r<sub>xy</sub> ~ 0.</b>
</p>

## Can we compute correlation for non-linear relationships?
If two variables X and Y are clearly related in a non-linear pattern (eg. third row of image above), is there some other easily-computable value that tells us "how related" they are? In general, no: there is no catch-all, easily-computable number that tells us whether two features are related. In some ways, this is the goal of machine learning - to _learn_ arbitrary patterns between variables. However, there is another correlation coefficient that tests the _monotonicity_ of the relationship of X and Y, no matter whether the relationship is linear or not. A monotonic relationship between two variables exists when, as X increases, Y _strictly increases OR decreases, but not both._ Like this:

![](https://statistics.laerd.com/statistical-guides/img/spearman-1-small.png)

## Okay, so what?

In machine learning, some number of features are used to predict the value of some target variable. _However, the accuracy of a predictive model decreases if any of the features in the model are _correlated_ with each other (typically, this widens the confidence interval of the &beta; values)_. An ML engineer might produce a correlation matrix of all of the features, which produces a "correlation coefficient" for each pair of variables that describes how _correlated_ any pair of features is, like this:

![](http://www.sthda.com/sthda/RDoc/figure/ggplot2/ggplot2-correlation-matrix-heatmap-add-correlation-coefficients-1.png)