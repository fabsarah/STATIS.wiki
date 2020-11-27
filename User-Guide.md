Welcome to the STATIS wiki! This document will walk you through the basics of STATIS: what it is, how to run it, and what the results mean. 

***

**Software Requirements:** the STATIS functions from this very GitHub page and Matlab. If you're on the 2015 version of Matlab, you'll get to make some _fun_ edits to the function code.

# What is STATIS
STATIS is a generalization of PCA that allows us to analyze multiple sets of observations on the same data. It is particularly useful when dealing with subjective ratings, and a thorough and delightful background and tutorial can be found [here](https://wwwpub.utdallas.edu/~herve/Abdi-Statis2007-pretty.pdf).

In neuroimaging data, STATIS can be used to quantify individual differences between adjacency matrices (which can be calculated using whichever measure most appropriate to your data. The examples in this tutorial generated using between-brain region Pearson correlations). Each adjacency matrix (A) is decomposed, returning a between-participant similarity matrix (B) that describes how similar a participant’s input matrix is to each other participant. A consensus matrix of centroids (C) is then constructed and describes the weighted grand mean of each input variable. Each participant’s distance from this grand mean point can be calculated, enabling the description of each participant’s deviation from the group consensus using Euclidean distance (D).

![Visualization of the STATIS workflow![(https://drive.google.com/file/d/1ShRJLbexsijg_u0Fb2ljW0ejm5q7TiTH/view?usp=sharing)]

# How do I run it?