# Genomic PCA

Principal component analysis on 995 human genomes from the 1000 Genomes Project, run from scratch with NumPy. 
With no labels given to it, PCA recovers two kinds of structure in the data: geographic ancestry and sex.

<img src="./figures/pc1_pc2_pop.png" alt="Description" width="800">

## About Principal Component Analysis 

PCA reduces the number of dimensions in large datasets to principal components that retain most of the original information. 
It does this by finding the main axes of the data (i.e. the eigenvectors). The first main axis ("first principal component") is the axis in which the data varies the most. The second main axis ("second pc") is the 
axis with the second-largest variation etc.

PCA is typically used for data preprocessing because it can extract the most
informative features from large datasets while preserving the most relevant
information from the initial dataset. In other words, PCA extracts the direction with maximal variance while minimizing 
the corresponding reconstruction error.

## Outline of PCA Process

In PCA, centering is almost always necessary. Standardization (aka scaling) is necessary only when variables
are on different scales or units and should be used with caution as it can make interpretability more difficult. 
Here, scaling is unnecessary because we are working with binary values. After centering, we compute the eigenvalues and eigenvectors of the data covariance matrix and project
the data onto the principal subspace.

## About the data
- Each of the 995 lines in the file represent an individual.
- The first three columns represent respectively the
individual’s unique identifier, their sex (M=male, F=female) and the population they
belong to.
- See `data/p4dataset2023_decoding.txt` for the decodings of these population tags. 
- The subsequent 10101 columns of each line are a subsample of nucleobases from the individual’s genome.

## Findings

**PC1 -> admixture**
- Populations ACB (sampled in Barbados) and ASW (sampled in Southwest US)
stretch out as long streaks rather than tight clusters, while the five continental African populations
stay compact. 
- This reflects the differences in African vs non-African ancestry.

**PC2 -> geography within Africa**
- The way the population clusters fall on the plot resembles the position of their corresponding sampling countries on the map.
- GWD sampled in Gambia, and MSL sampled in Sierra Leone lie at one end and YRI and ESN both sampled in Nigeria lie at the other end.
YRI and ESN overlap as they were both sampled in Nigeria.

**PC3 -> sex**
- PC3 splits the sample into two clean bands. 
- Using the sign of PC3 recovers 
an individual's sex for 98.9% of individuals against a 51% baseline from always guessing male.

Together, these three components account for 1.41% of total variance. Although this sounds
small, variance spread evenly across 995 individuals would mean each component would contribute about 0.10%.

## Locating the sex signal

The PC3 loadings are concentrated almost entirely in positions 9610-10101. 
Removing these ~490 columns and re-running PCA on a clipped matrix resulted in sex predictions 
dropping from 98.9% to 48.3% i.e. random guessing. The new PC3 was highly correlated with the original PC4 and separates LWK (Kenya)
the only East African population in the data from the West African ones.

## How much population information do three numbers carry?

Using the clipped matrix with PCA fitted inside five cross-validation to prevent leakage, three models were evaluated:

| Model            | Accuracy |
|------------------|----------|
| k-NN (k=5)       | 71.5%    |
| Nearest centroid | 69.4%    |
| LDA              | 69.0%    |

These scores should be viewed relative to the following baselines:
Uniform random guessing acros seven populations: 14%
Always guessing the largest population (YRI, 182 of 995): 18%

So three PCs carrying about 1.38% of the variance can correctly identify one of seven populations approximately 70% of the time.

Across populations, accuracy was uneven with MSL being the only correctly identified population by all three models. 
Nearest centroid and LDA had similar results when it came to incorrectly classifying populations as shown in the table below.

| True Pop -> Predicted Pop | Nearest centroid | k-NN | LDA |
|---|---:|---:|---:|
| **ACB -> ASW** | 8 | 20 | 8 |
| ACB -> YRI | 12 | 6 | 8 |
| ACB -> MSL | 0 | 0 | 1 |
| **ASW -> ACB** | 52 | 39 | 52 |
| **ESN -> YRI** | 152 | 115 | 150 |
| ESN -> ACB | 0 | 2 | 0 |
| **GWD -> MSL** | 75 | 54 | 79 |
| LWK -> ACB | 2 | 1 | 5 |
| YRI -> ACB | 1 | 13 | 4 |
| **YRI -> ESN** | 2 | 34 | 1 |
| **Total** | **304** | **284** | **308** |

Although all three algorithms classify ASW as ACB and ESN as YRI, k-NN's absorption is not as extreme. For example, the classification of ACB as ASW and YRI as ESN still have significant numbers for k-NN.

Moreover, the nature of how each algorithm represents a population contributes to why nearest centroid and LDA made similar classification errors. Nearest centroid represents each population by a single point and LDA uses straight boundaries, both using one shape to try to separate a class. On the other hand, k-NN uses k closest points (in this case k=5) to decide the population of the query data point, better allowing it to recover information within the overlapped clusters themselves.

This is not to suggest the models are failing; it's just that the mixed up pairs (YRI, ESN), (ACB, ASW) and (GWD, MSL) are not separable at the examined resolution. It's no surprise that the stated populations were mixed up: YRI and ESN were both sampled in Nigeria, GWD and MSL in coastal West African countries.

## Limitations
- All seven populations are African or of African descent meaning that the claim PC1 accounts for admixture can't truly be tested until an out-of-Africa reference group is incorporated.
- Identifying the nucleobase indices in positions 9610-10101 as linked to sex was a conclusion derived from their behavior rather than from 1000 Genomes position metadata.

## Next Steps
Currently, the three PCs are chosen from the exploratory analysis. Incorporating more PCs and tuning the weights that each PC contributes to the prediction could improve the model.

## Running it

```bash
pip install numpy pandas matplotlib scikit-learn 
jupyter notebook main.ipynb 
```

The ful analysis, including the code behind above figure is in `main.ipynb`

## Data Source and Citation

This project is an extension of a homework assignment for Math 308 - Intro to Statistical Learning, taught by Archer Y. Yang at McGill University. 
Archer Y. Yang is responsible for the data preparation initially taken from The 1000 Genomes Project.

The 1000 Genomes Project Consortium. A global reference for human genetic variation. Nature 526, 68–74 (2015). https://doi.org/10.1038/nature15393