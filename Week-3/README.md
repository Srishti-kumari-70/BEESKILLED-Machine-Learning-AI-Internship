🌸 Week 3 – Iris Flower Clustering Using K-Means

![Python](https://img.shields.io/badge/Python-3-blue)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Unsupervised-orange)
![Algorithm](https://img.shields.io/badge/Algorithm-KMeans-green)

## 📌 Project Overview

This project focuses on implementing an unsupervised machine learning algorithm, K-Means Clustering, to group Iris flowers based on their physical characteristics.

The project includes data preprocessing, feature scaling, optimal cluster analysis, dimensionality reduction, visualization, and model evaluation.

## 🎯 Objectives

- Understand unsupervised learning.
- Perform exploratory data analysis.
- Implement K-Means clustering.
- Apply the Elbow Method to analyze cluster selection.
- Use PCA for dimensionality reduction.
- Evaluate clustering performance using ARI.

## 📊 Dataset Information

| Parameter | Details |
|---|---|
| Dataset | Iris.csv |
| Total Records | 150 |
| Total Columns | 6 |
| Input Features | 4 |
| Flower Species | 3 |
| Missing Values | 0 |

### Input Features

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Flower Species

- Iris-setosa
- Iris-versicolor
- Iris-virginica

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Pickle

## ⚙️ Project Workflow

1. Dataset loading and exploration.
2. Statistical analysis.
3. Missing value detection.
4. Removal of unnecessary ID column.
5. Feature and label separation.
6. Feature standardization using StandardScaler.
7. Elbow Method analysis.
8. K-Means clustering with K = 3.
9. Dimensionality reduction using PCA.
10. Cluster visualization.
11. Clustering performance evaluation.
12. Model and processed dataset serialization.

## 🤖 Machine Learning Algorithms

### K-Means Clustering

Groups similar flower samples into three clusters based on their feature values.

### Principal Component Analysis (PCA)

Reduces four input features into two principal components for visualization.

### Elbow Method

Analyzes inertia values for different numbers of clusters (K = 1 to 10).

## 📈 Model Performance

| Metric | Result |
|---|---:|
| Total Samples | 150 |
| Number of Clusters | 3 |
| PCA Components | 2 |
| Adjusted Rand Index | **0.6201** |

## 🔍 Key Findings

- The dataset contained no missing values.
- Feature standardization was successfully performed.
- K-Means divided the dataset into three clusters.
- PCA enabled two-dimensional cluster visualization.
- The achieved ARI score indicates partial agreement between predicted clusters and actual flower species.

## 💾 Saved Model Files

- `iris_kmeans_model.pkl` – Trained clustering model.
- `iris_scaler.pkl` – Feature standardization model.
- `iris_pca.pkl` – Dimensionality reduction model.
- `Iris_Processed.csv` – Processed dataset with cluster labels and PCA components.

## 🧠 Skills Gained

- Unsupervised Machine Learning
- Data Preprocessing
- Feature Engineering
- K-Means Clustering
- PCA
- Data Visualization
- Model Evaluation
- Model Serialization

## 🚀 Conclusion

Successfully implemented an unsupervised machine learning pipeline using K-Means clustering and PCA. The model achieved an Adjusted Rand Index of 0.6201, demonstrating its ability to identify meaningful patterns in the Iris dataset.

---

**Part of the BEESKILLED Machine Learning & AI Internship.** 🐝
