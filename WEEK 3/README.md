# Customer Segmentation Using K-Means Clustering

## 1. Project Overview

This project implements the K-Means Clustering algorithm using Python to group customers based on their annual income and spending behaviour.

The main aim is to identify different customer segments that can help businesses understand customer behaviour and improve marketing strategies.

## 2. Objective

- Understand the K-Means Clustering algorithm.
- Perform Exploratory Data Analysis (EDA).
- Analyze customer annual income and spending score.
- Apply feature scaling.
- Identify the optimal number of clusters using the Elbow Method.
- Train a K-Means Clustering model.
- Visualize customer segments.
- Evaluate clustering performance using the Silhouette Score.

## 3. Dataset Details

- **Dataset Name:** Mall Customer Segmentation Data
- **Dataset File:** Mall_Customers.csv
- **Source:** Kaggle

**Features Used:**
- Annual Income (k$)
- Spending Score (1-100)

## 4. Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 5. Project Implementation

### Step 1: Data Loading
Load the Mall Customers dataset using Pandas.

### Step 2: Exploratory Data Analysis
- Display the first five records.
- Check dataset shape and information.
- Identify missing values and duplicate records.
- Generate descriptive statistics.
- Analyze feature distributions using histograms and box plots.

### Step 3: Feature Selection
Select Annual Income and Spending Score for customer segmentation.

### Step 4: Feature Scaling
Apply StandardScaler to scale the selected features.

### Step 5: Elbow Method
Use the Elbow Method to identify the optimal number of clusters.

### Step 6: Model Training
Apply the K-Means Clustering algorithm with 5 clusters.

### Step 7: Visualization
Visualize customer groups using a scatter plot and display cluster centroids.

### Step 8: Model Evaluation
Evaluate clustering performance using the Silhouette Score.

## 6. Results

- Total Customers: 200
- Number of Clusters: 5
- Silhouette Score: 0.5547

The K-Means algorithm successfully grouped customers into five different segments based on their annual income and spending behaviour.

## 7. Customer Segmentation

1. **Cluster 0 – Average Customers:** Medium income and medium spending.
2. **Cluster 1 – Premium Customers:** High income and high spending.
3. **Cluster 2 – High Spending Customers:** Low income and high spending.
4. **Cluster 3 – Careful Spenders:** High income and low spending.
5. **Cluster 4 – Low Spending Customers:** Low income and low spending.

## 8. Conclusion

This project demonstrates how K-Means Clustering can be used for customer segmentation.

By analyzing annual income and spending score, customers are grouped into five segments. The Silhouette Score of 0.5547 indicates reasonably good clustering performance.

This project helps understand unsupervised machine learning and its practical applications in customer behaviour analysis.

**Project:** Machine Learning – Week 3 Task

**Topic:** Customer Segmentation Using K-Means Clustering
