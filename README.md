📘 Customer Segmentation using K-Means & Bisecting K-Means

Machine Learning — Clustering Lab (Week 13)

This repository contains a complete analysis of clustering techniques applied to a banking customer dataset. The project demonstrates dimensionality reduction with PCA, K-means clustering, Recursive Bisecting K-means, and provides visualizations such as correlation heatmaps, explained variance plots, elbow curves, and silhouette score plots.

✅ Project Overview

The objective of this lab is to apply clustering algorithms to identify hidden customer segments.
Key steps include:

Exploratory Data Analysis

Dimensionality Reduction using Principal Component Analysis (PCA)

Cluster Formation using K-means

Recursive cluster splitting using Bisecting K-means

Choosing optimal clusters using Elbow Method & Silhouette Scores

Interpreting cluster characteristics for business insights

📊 1. Dimensionality Reduction (PCA)

PCA was applied to simplify the dataset and improve visualization.

Why PCA?

Reduces correlated features

Makes clustering more stable

Helps visualize high-dimensional data

Variance Captured:

PC1: 26.24%

PC2: 19.14%

Total (first two PCs): 45.38%

📌 2. Finding the Optimal Number of Clusters

Two metrics were used:

✅ Elbow Method

Inertia significantly reduces until k = 3 or 4

After this, the decrease slows (“elbow” point)

✅ Silhouette Score

For k = 3, silhouette score = 0.39

Indicates moderate cluster separation

📌 Final Choice: k = 3 is a reasonable and balanced option

📂 3. Clustering Results
K-means Cluster Sizes
Cluster	Size
Cluster 0	15,411
Cluster 1	10,541
Cluster 2	19,259

Uneven sizes indicate natural variations in customer groups

Larger clusters → common behavior

Smaller clusters → niche customer types

🔁 4. K-means vs Bisecting K-means

K-Means (k = 3): silhouette score = 0.39

Bisecting K-Means: score not directly available

🥇 Which is better?

Depends on silhouette score.

If Bisecting > 0.39 → better

Otherwise, standard K-means is sufficient
K-means usually works well when clusters are globular and well-separated.

💼 5. Business Insights

This clustering can help banks:

✅ Personalize Marketing Campaigns

Wealthy clusters → investment products

Loan-seeking clusters → credit offers

✅ Develop Customer-Specific Products

✅ Retain At-Risk Customers

Identify low engagement clusters

✅ Understand Customer Behavior Patterns

🎨 6. PCA Scatter Plot Interpretation

Three colored regions represent three customer segments.

✅ Why boundaries appear sharp?

Highly distinct customer profiles

Strong separation in PCA space

✅ Why some boundaries look diffuse?

Overlapping characteristics

Customers share similar financial traits

Mixed or transitional segments

📸 Screenshots Included

The repository includes:

Feature Correlation Matrix

PCA Explained Variance & PCA Scatter Plot

Elbow Curve & Silhouette Score Plot

Cluster Scatter Plot, Centroids, and Silhouette Distribution
