Welcome to the STATIS wiki! This document will walk you through the basics of STATIS: what it is, how to run it, and what the results mean. 

***

**Software Requirements:** the STATIS functions from this very GitHub page, [the pls toolbox](https://github.com/McIntosh-Lab/PLS), and Matlab. If you're on the 2015 version of Matlab, you'll get to make some _fun_ edits to the function code.

# What is STATIS
STATIS is a generalization of PCA that allows us to analyze multiple sets of observations on the same data. It is particularly useful when dealing with subjective ratings, and a thorough and delightful background and tutorial can be found [here](https://www.researchgate.net/profile/Dominique-Valentin/publication/239547120_The_STATIS_Method/links/54a979900cf2eecc56e6c3f0/The-STATIS-Method.pdf) and a recent paper on STATIS for neuroimaging is [here](https://apertureneuro.org/article/124518-covstatis-a-multi-table-technique-for-network-neuroscience).

In neuroimaging data, STATIS can be used to quantify individual differences between adjacency matrices (which can be calculated using whichever measure most appropriate to your data. The examples in this tutorial were generated using between-brain region Pearson correlations). Each adjacency matrix (A) is decomposed, returning a between-participant similarity matrix (B) that describes how similar a participant’s input matrix is to each other participant. A consensus matrix of centroids (C) is then constructed and describes the weighted grand mean of each input variable. Each participant’s distance from this grand mean point can be calculated, enabling the description of each participant’s deviation from the group consensus using Euclidean distance.

![](https://github.com/fabsarah/STATIS/blob/main/SBetter%20STATIS%20Figure.png)

# How do I run it?
To run STATIS, you need a 3-D array of 2-D adjacency matrices. The example above is done using EEG functional connectivity matrices (each individual matrix was one participant's static region-by-region correlations, concatenated across the third dimension. For more on transforming matrices, see [here](https://www.mathworks.com/help/matlab/math/multidimensional-arrays.html)), but as long as it's a square, symmetrical matrix with 1s or 0s along the diagonal, we're good to go (so correlation, similarity, or dissimilarity...no covariance allowed. Yet.). You call the STATIS function using this 3-D array as the only argument:

`result = distatis2(D_control1);`

If this runs, great! See you in the next section. If you're getting a weird array sizing error and are on Matlab 2015 or older, don't panic. There's a dimensionality thing we'll need to do on our own. Go to the `get_sk.m` function and scroll down to the for loop that begins on line 10. We're going to add two new lines. The original code is here:

![](https://github.com/fabsarah/STATIS/blob/main/Old%20Code.png)

We're going to add new lines after we define the arguments for `rowm` and `colm`. After you define `rowm`, add the following: 
`rowm = repmat(rowm,1,nobs);`
After you define `colm`, repeat, but for `colm`:
`rowm = repmat(rowm,1,nobs);`

Your final code should look something like this:
![](https://github.com/fabsarah/STATIS/blob/main/New_Code.png)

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

![Screenshot 2024-11-19 at 2 10 06 PM](https://github.com/user-attachments/assets/e8b98e85-068e-46c5-9e1b-5227e3d4a46d)

The next check is plotting the **centroids**. The centroids are the weighted grand mean of your original row-and-column data (dimensions one and two of your original 3-D array). If your input array was region*region, the centroid plot will show you the centroid for each region. For this, we'll be using the function `Splus_plot`, which takes as input your results variable, a cell array of labels, and a title (I've been very original and labelled this one 'Source Centroids'):

`Splus_plot(result, labels, 'Source Centroids (Colour by Region)')`

![Screenshot 2024-11-19 at 2 15 30 PM](https://github.com/user-attachments/assets/8f9c9eff-f3da-4e9e-ac91-d73b74bcbfd9)

This plot is showing the distribution of your **original input variables**. Here, I had brain region functional connectivity matrices, so my centroids are brain regions. This plot is showing the **weighted grand mean** of these variables. As many centroid columns exist as participants (or whatever is in your third dimension of input data), and we can decide how many of these components to use manually. This plotting function will default to giving you the first two, but it can be changed by going into the `Splus_plot` code and changing the values to display the components you want to see:

![](https://github.com/fabsarah/STATIS/blob/main/Splus_mods.png)

The eigenvalues (component scores) for your centroids are in the results variable under `result.compromise.eigen`. The second column are the values. 

# Individual Differences
Now that you have the centroids plotted, it's time to add the individuals back in. A fun (according to me) way to show the utter chaos of individual variability is with the `glitter_plot` function. Running:

`glitter_plot(result, [1 2], labels,'p','Glitter Plot')`

will get you something that looks like this:

![Screenshot 2024-11-19 at 2 27 54 PM](https://github.com/user-attachments/assets/063ce1f2-1680-4129-bbb5-0ca3c19f6940)
  
What this shows is your participants' distance from the centroids. As amazing and beautiful as this is, it's a bit messy, so why don't we get the Euclidean distance of each participant from each centroid and plot it in a way that makes a little more sense. You can extract these from the results file's F matrix like so:

`part = result.plotting.npart;% # of participants`

`obs = result.plotting.nobs;% # of observations`

`euclid_matrix = nan(obs,part);% pre-allocating the matrix`

`for p = 1:part %participant`

        for i = 1:length(result.F)%pieces

            x = [result.F(i,1),result.F(i,2)];

            y = [result.plotting.RF(i,1,p),result.plotting.RF(i,2,p)];

            z = pdist([x; y],'euclidean');

            euclid_matrix(i,p) = z;

        end

`end`

`clear x y z i r testvec p`

Change the column index for F to see different groups of components like we discussed above. From here, you can plot the Euclidean distances:

`figure`

`imagesc(euclid_matrix)`

`colormap(flipud(parula))% Flip the order to have lower numbers showing warmer colours`

`colorbar`

`yticks(1:obs)`

`yticklabels(source_labs)% sub in your own labels here`

`xticks(1:part)`

`xlabel('Participant')`

`set(gcf,'Color','w')`

`set(gca,'FontSize',14)`

`title('Euclidian Distance','FontSize',16)`

Which will get you something like this:

![Screenshot 2024-11-19 at 2 30 14 PM](https://github.com/user-attachments/assets/bb3164d7-f08f-4892-a682-bf393c42089e)

# Glossary of results array
The STATIS function compiles all its results into a structure array. Here's what all the bits and pieces mean!
1. **plotting**: this is YET ANOTHER structure array that contains information useful for the plotting functions in STATIS. Plotting contains:

     a) **npart**: this is the number of matrices you have (the length of the third dimension in the input array)

     b) **nobs**: this is the dimensions of each square input matrix

     c) **RF**: this is the original input matrix weighted by the projection matrix
2. **SK**: this is the double-centred version of our input matrix
3. **C**: this is the graph/metrix-level similarity matrix for our data. It describes how similar each 2-D matrix is along the third dimension. In this example, this is participant-wise similarity.
4. **compromise**: Surprise! It's another structure array! Compromise contains:

    a) **cmat**: this is the "compromise" matrix: the normalized input matrix weighted by the eigen decomposition of our similarity matrix C

    b) **eigen**: a cell array where the first cell are the column scores for C, and the second column are the singular values. You can plot the second column as a scree/elbow plot and use it to determine how many components to interpret like PCA/SVD

    c) **eigenvec**: the column scores for the compromise matrix

    d) **eigenval**: the eigenvalues for the compromise matrix
5. **F**: F is the centroid values that we use in the centroid plot
6. **RProj**: this is the projection matrix, a matrix of weights that we "project" our input matrix through