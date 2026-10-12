# genomic-pca

Run PCA and interpret output on a dataset form the 1000 genomes project.

## About the data

- Each of the 995 lines in the file represent an individual.
- The first three columns represent respectively the
individual’s unique identifier, their sex (M=male, F=female) and the population they
belong to.
- See p4dataset2023_decoding.txt for the decodings of these population tags. 
- The subsequent 10101 columns of each
line are a subsample of nucleobases from the individual’s genome.

## About Principal Component Analysis 

PCA reduces the number of dimensions in 
large datasets to principal components that retain most of the original information. 
It does this by finding the main axes of the data (i.e. the eigenvectors). The first main axis ("first principal component") is the axis in which the data varies the most. The scecond main axis ("second pc") is the 
axis with the second largest variation etc.

PCA is typically used for data preprocessing because it can extract the most
informative features from large datasets while preserving the most relevant
information from the initial dataset. In other words, PCA extracts the direction with maximal variance while minimizing 
the corresponding reconstruction error.

## Outline of PCA Process

In PCA, centering is almost always necessary. Standardization (aka scaling) is necessary only when variables
are on different scales or units and should be used with caution as it can make interpretability more difficult. 
After centering and scaling, we compute the eigenvalues and eigenvectors of the data covariance matrix, project
the data onto the principal subspace and undo the standardization to move the projected data back into the original data space.

