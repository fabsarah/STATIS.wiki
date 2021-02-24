Welcome to the STATIS wiki! This document will walk you through the basics of STATIS: what it is, how to run it, and what the results mean. 

***

**Software Requirements:** the STATIS functions from this very GitHub page and Matlab. If you're on the 2015 version of Matlab, you'll get to make some _fun_ edits to the function code.

# What is STATIS
STATIS is a generalization of PCA that allows us to analyze multiple sets of observations on the same data. It is particularly useful when dealing with subjective ratings, and a thorough and delightful background and tutorial can be found [here](https://wwwpub.utdallas.edu/~herve/Abdi-Statis2007-pretty.pdf).

In neuroimaging data, STATIS can be used to quantify individual differences between adjacency matrices (which can be calculated using whichever measure most appropriate to your data. The examples in this tutorial generated using between-brain region Pearson correlations). Each adjacency matrix (A) is decomposed, returning a between-participant similarity matrix (B) that describes how similar a participant’s input matrix is to each other participant. A consensus matrix of centroids (C) is then constructed and describes the weighted grand mean of each input variable. Each participant’s distance from this grand mean point can be calculated, enabling the description of each participant’s deviation from the group consensus using Euclidean distance.

![](https://github.com/fabsarah/STATIS/blob/main/STATIS%20Figure.png)

# How do I run it?
To run STATIS, you need a 3-D array of 2-D adjacency matrices. The example above is done using EEG function connectivity matrices (each individual matrix was one participant's static region-by-region correlations, concatenated across the third dimension. For more on transforming matrices, see [here](https://www.mathworks.com/help/matlab/math/multidimensional-arrays.html)), but as long as it's a square, symmetrical matrix with 1s or 0s along the diagonal, we're good to go (so correlation, similarity, or dissimilarity...no covariance allowed. Yet.). You call the STATIS function using this 3-D array as the only argument:

`result = distatis2(D_control1);`

If this runs, great! See you in the next section. If you're getting a weird array sizing error and are on Matlab 2015 or older, don't panic. There's a dimensionality thing we'll need to do on our own. Go to the `get_sk.m` function and scroll down to the for loop that begins on line 10. We're going to add two new lines. The original code is here:

![](file:///var/folders/q_/1sdrmg1x7gb1q0pcn_pdc1kh0000gn/T/TemporaryItems/NSIRD_screencaptureui_by3Fzf/Screen%20Shot%202021-02-24%20at%201.40.42%20PM.png)

We're going to add new lines after we define the arguments for `rowm` and `colm`. After you define `rowm`, add the following: 
`rowm = repmat(rowm,1,nobs);`
After you define `colm`, repeat, but for `colm`:
`rowm = repmat(rowm,1,nobs);`

Your final code should look something like this:
![](file:///var/folders/q_/1sdrmg1x7gb1q0pcn_pdc1kh0000gn/T/TemporaryItems/NSIRD_screencaptureui_A6MycT/Screen%20Shot%202021-02-24%20at%201.43.53%20PM.png) 

Save it, and go back to `result = distatis2(D_control1);`

# What do these results mean?
If the code has run, you should see a "result" structure array full of delicious, delicious results. There are a lot of things in here, and we'll go through some useful checks before getting to a glossary. 

A good first step is to look at the **similarity matrix**. The similarity matrix (result.C) is a matrix that shows how similar your data is along the third dimension (in the example case, our third dimension is participants, but it could be timepoints, regions, etc.). The similarity matrix is on a scale from 0 (extremely dissimilar) to 1 (identical), and can be plotted like a correlation matrix:

`figure`

`imagesc(result.C)`

`caxis([0 1])`

`colorbar`

`ylabel('Participants')`

`xlabel('Participants')`

`title('Similarity Matrix')`

If you have a wall of yellow, your participants/timepoints/etc. are Very Similar, Indeed. Which isn't necessarily a bad thing! If you're checking a dataset for inconsistencies/outliers and your similarity matrix is very sunny, it's good news.

The next check is plotting the **centroids**. The centroids are the weighted grand mean of your original row-and-column data (dimensions one and two of your original 3-D array). If your input array was region*region, the centroid plot will show you the centroid for each region. For this, we'll be using the function `Splus_plot`, which takes as input your results variable, a cell array of labels, and a title (I've been very original and labelled this one 'Centroid Plot'):

`Splus_plot(result, labels, 'Centroid Plot')`

Still to detail: 
what this plot means
how to see more components
Glitter plot
Euclidean distance
Glossary of results pieces