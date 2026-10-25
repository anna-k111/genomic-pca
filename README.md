# genomic-pca

Run PCA and interpret output on a dataset from the 1000 genomes project.

## About the data

- Each of the 995 lines in the file represent an individual.
- The first three columns represent respectively the
individual’s unique identifier, their sex (M=male, F=female) and the population they
belong to.
- See p4dataset2023_decoding.txt for the decodings of these population tags. 
- The subsequent 10101 columns of each line are a subsample of nucleobases from the individual’s genome.

## About Principal Component Analysis 

PCA reduces the number of dimensions in 
large datasets to principal components that retain most of the original information. 
It does this by finding the main axes of the data (i.e. the eigenvectors). The first main axis ("first principal component") is the axis in which the data varies the most. The second main axis ("second pc") is the 
axis with the second largest variation etc.

PCA is typically used for data preprocessing because it can extract the most
informative features from large datasets while preserving the most relevant
information from the initial dataset. In other words, PCA extracts the direction with maximal variance while minimizing 
the corresponding reconstruction error.

## Outline of PCA Process

In PCA, centering is almost always necessary. Standardization (aka scaling) is necessary only when variables
are on different scales or units and should be used with caution as it can make interpretability more difficult. 
Here, scaling is unnecessary because we are working with binary values. After centering, we compute the eigenvalues and eigenvectors of the data covariance matrix, project
the data onto the principal subspace and undo the standardization to move the projected data back into the original data space.

## Data Source and Citation

This project is an extension of a homework assignment for Math308 - Intro to Statistical Learning, taught by Archer Y. Yang at McGill University. 
Archer Y. Yang is responsible for the data preparation initially taken from The 1000 Genomes Project.

The 1000 Genomes Project Consortium. A global reference for human genetic variation. Nature 526, 68–74 (2015). https://doi.org/10.1038/nature15393