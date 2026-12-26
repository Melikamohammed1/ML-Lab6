# Lab 6: Clustering, anomaly detection and PCA

Machine learning lab on unsupervised learning. It groups service users with k-means and hierarchical clustering, visualizes them with PCA, and flags unusual transactions with Isolation Forest.

## Files

- `Lab_6.ipynb`: notebook with code, outputs, explanations and reflection answers
- `datasets/service_usage_unsupervised_900.csv`: 900 service users, 4 features
- `datasets/transaction_patterns_anomaly.csv`: 725 transaction cases, 3 features

## How to run

```
python -m pip install numpy pandas matplotlib seaborn scikit-learn scipy ipykernel
```

Open `Lab_6.ipynb` in VS Code or Jupyter and click **Run All**. Keep the `datasets` folder next to the notebook.

## Method

1. Inspect the data and drop the ID column
2. Fill missing values with the median and standardize the features
3. Run k-means for k = 2 to 8 and compare inertia and silhouette
4. Profile the clusters in original units
5. Compare with Ward hierarchical clustering
6. Reduce to two dimensions with PCA
7. Flag unusual transactions with Isolation Forest

## Results

- **Chosen k:** 4 (silhouette 0.523, elbow also at 4)
- **K-means and Ward agreement:** ARI 0.953, 16 of 900 users differ
- **PCA:** the first two components keep 90.7% of the variance
- **Anomalies:** 22 of 725 cases flagged at 3% contamination

| Cluster | Users | Requests | Hours | Satisfaction |
|---|---|---|---|---|
| Low use, slow | 232 | 1.87 | 7.91 | 1.48 |
| High use, slow | 201 | 8.10 | 8.01 | 2.11 |
| Middle | 252 | 5.60 | 4.97 | 4.02 |
| High use, fast | 215 | 8.01 | 2.23 | 6.93 |

## Limitations

- There are no labels, so the clusters cannot be checked against a correct answer.
- The 3% contamination is an assumption and sets how many cases are flagged.
- A flag means a case is unusual. It is not proof of wrongdoing.
