# econ3916-lab22-clustering

# Clustering Economies with K-Means

## Objective

I used K-Means clustering to group economies based on their development indicators and compared the results with the World Bank's income groups.

## Methodology

- Loaded 10 World Bank development indicators and kept 209 economies.
- Filled missing values with the median, including 18.2% of the Gini index values.
- Standardized the features using `StandardScaler`.
- Applied K-Means with K=4 and compared the results for K from 2 to 10 using the elbow method and silhouette scores.
- Used PCA to visualize the clusters in two dimensions.
- Compared the clusters with the World Bank's income groups.
- Used AI to generate a function that selects the best K by silhouette score and checked its results over two rounds.

## Key Findings

- With K=4, the four clusters contained 53, 11, 51, and 94 economies.
- K=2 had the highest silhouette score of 0.2729, compared with 0.2065 for K=4. However, the low scores suggest that the clusters were not clearly separated.
- The first two principal components explained 54.8% of the total variance.
- The middle-income cluster included 27 high-income economies. This shows that high income does not always mean high development in other areas. Missing values and median imputation may also affect the results.
- Both rounds of AI-generated code matched the original results with a 0% difference. An additional test showed that changing `n_init` from `'auto'` to `10` changed the best K from 4 to 5 when testing K from 3 to 10. This helped me understand why model settings matter.
