# 🌸 Iris Unsupervised Clustering with K-Means

> Discovering natural botanical species clusters using the Elbow Method (WCSS) and K-Means++.

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white) ![Scikit-Learn](https://img.shields.io/badge/scikit--learn-KMeans-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

![🌸 Iris Unsupervised Clustering with K-Means](assets/hero_visual.png)

## 📌 Overview
Applies unsupervised K-Means++ clustering to the classic Iris dataset without using species labels during training. Uses the Elbow Method to mathematically justify K=3 clusters and visualizes cluster separation and centroids.

## 📊 Key Metrics & Findings
| Metric | Value |
| :--- | :--- |
| **Dataset Size** | 150 flowers across 4 sepal/petal dimensions |
| **Optimal Cluster Count** | K = 3 (clear elbow inflection point) |
| **Within-Cluster Sum of Squares (K=3)** | 78.9 |

## 🏗️ Workflow Architecture
```mermaid
flowchart LR
    A[Iris.csv<br/>150 Samples, 4 Features] --> B[Elbow Method<br/>K = 1..10 WCSS Curve]
    B --> C[Select Optimal K = 3]
    C --> D[Fit K-Means++<br/>& Plot Centroids]
```

## 🔧 Code Quality & Fixes Applied
- Fixed case-sensitive `FileNotFoundError` (`'iris.csv'` → `'Iris.csv'`) so the notebook runs reliably on Linux, macOS, and Google Colab.
- Added `.gitignore` and comprehensive README (previously missing).

## 📂 Repository Structure
```text
Iris-clustering/
├── assets/hero_visual.png
├── Iris.csv
├── Iris KMeans_clustring.ipynb
└── README.md
```

## 🚀 Quick Start
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
jupyter notebook "Iris KMeans_clustring.ipynb"
```
