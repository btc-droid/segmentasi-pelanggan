# Customer Segmentation with K-Means

Customer segmentation of the Mall Customers dataset using K-Means clustering, built in Google Colab.

## Dataset

`Mall_Customers.csv` — 200 customers with CustomerID, Gender, Age, Annual Income (k$), and Spending Score (1-100). The dataset is uploaded manually in Colab and is not included in this repository.

## Method

- Features: Annual Income (k$) and Spending Score (1-100)
- Scaling with `StandardScaler`
- Elbow method for K = 1-10 to choose the number of clusters
- Final model: `KMeans(n_clusters=5, random_state=42, n_init=10)`
- Visualizations: scatter plot before clustering, elbow curve, clustered scatter plot with centroids, and customers per cluster

## Results

| Cluster | Customers | Mean Annual Income (k$) | Mean Spending Score |
| --- | ---: | ---: | ---: |
| 0 | 81 | 55.30 | 49.52 |
| 1 | 39 | 86.54 | 82.13 |
| 2 | 22 | 25.73 | 79.36 |
| 3 | 35 | 88.20 | 17.11 |
| 4 | 23 | 26.30 | 20.91 |

In short: cluster 1 is high income / high spending, cluster 3 is high income / low spending, cluster 2 is low income / high spending, cluster 4 is low income / low spending, and cluster 0 sits in the middle. A sample new customer with income 70k$ and spending score 50 is assigned to cluster 0.

## How to Run

Open `Clustering.ipynb` in Google Colab or Jupyter, upload `Mall_Customers.csv`, and run all cells. Requires pandas, numpy, matplotlib, seaborn, and scikit-learn.

## License

MIT
