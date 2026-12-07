# 🛍️ Customer Segmentation Analysis using K-Means Clustering

<p align="center">
  <strong>Turning Customer Data into Actionable Business Insights using Machine Learning</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Machine%20Learning-K--Means-orange" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-blue?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Status-Completed-success" />
</p>

---

## 📌 Project Overview

Customer segmentation is an important technique in data analytics that helps businesses understand different types of customers based on their behavior, preferences, and purchasing patterns.

This project implements an **unsupervised machine learning approach using K-Means Clustering** to divide mall customers into meaningful groups based on their demographic and spending characteristics.

Using the Mall Customers dataset, the project explores customer age, annual income, and spending scores to identify behavioral patterns and discover distinct customer segments.

The analysis transforms raw customer data into meaningful insights that can support targeted marketing campaigns, customer retention strategies, and business decision-making.

## 🎯 Project Objectives

- Understand customer demographics and purchasing behavior.
- Perform data cleaning and exploratory data analysis.
- Identify patterns and relationships between customer attributes.
- Detect outliers using statistical visualization techniques.
- Determine the optimal number of clusters using the Elbow Method.
- Apply K-Means Clustering to identify customer segments.
- Visualize clusters and their centroids.
- Generate actionable business recommendations.

---

## 📊 Dataset Description

**Dataset:** Mall Customers Dataset

**Total Records:** 200 Customers

**Features Used:**

| Feature | Description |
|---|---|
| CustomerID | Unique customer identification number |
| Gender | Customer gender |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1–100) | Score assigned based on customer spending behavior |

The dataset contains demographic and spending-related information that helps identify different customer groups.

---

## ⚙️ Project Workflow

The project follows a complete data science workflow:

1. **Data Collection:** Load the Mall Customers dataset using Pandas.
2. **Data Inspection:** Examine data types, dimensions, and statistical summaries.
3. **Data Cleaning:** Check missing values, duplicate records, and data consistency.
4. **Exploratory Data Analysis:** Understand customer demographics and spending patterns.
5. **Data Visualization:** Generate histograms, scatter plots, boxplots, and heatmaps.
6. **Outlier Detection:** Identify unusual observations using boxplots.
7. **Correlation Analysis:** Examine relationships between numerical variables.
8. **Feature Selection:** Select Age, Annual Income, and Spending Score for clustering.
9. **Feature Scaling:** Apply StandardScaler to normalize the selected features.
10. **Optimal K Selection:** Use the Elbow Method to determine the number of clusters.
11. **Model Building:** Implement K-Means Clustering.
12. **Cluster Visualization:** Display customer groups and cluster centroids.
13. **Business Interpretation:** Analyze customer segments and derive business recommendations.

---

## 📈 Exploratory Data Analysis (EDA)

EDA helps understand the structure, distribution, and characteristics of customer data before applying machine learning.

### 1. Customer Demographics

**Gender Distribution**

![Gender Distribution](images/gender_distribution.webp)

**Customer Age Distribution**

![Age Distribution](images/age_distribution.webp)

**Annual Income Distribution**

![Income Distribution](images/income_distribution.webp)

**Spending Score Distribution**

![Spending Score Distribution](images/spending_score_distribution.webp)

### 2. Statistical Analysis & Outlier Detection

Boxplots are used to understand data spread, identify potential outliers, and examine the distribution of numerical features.

| Age Boxplot | Annual Income Boxplot |
|---|---|
| ![Age Boxplot](images/age_boxplot.webp) | ![Income Boxplot](images/income_boxplot.webp) |

**Spending Score Boxplot**

![Spending Score Boxplot](images/spending_boxplot.webp)

### 3. Correlation Analysis

The correlation heatmap displays relationships between numerical features and helps understand how variables are associated.

![Correlation Heatmap](images/correlation_heatmap.webp)

*Note: CustomerID is an identifier and should not be interpreted as a meaningful behavioral feature. Its correlation with other variables is not useful for customer behavior analysis.*

### 4. Relationship Analysis

**Annual Income vs Spending Score**

![Income vs Spending](images/income_vs_spending.webp)

**Annual Income vs Spending Score by Gender**

![Income vs Spending by Gender](images/income_vs_spending_gender.webp)

---

## 🤖 Machine Learning: K-Means Clustering

### What is K-Means?

K-Means is an unsupervised machine learning algorithm that divides a dataset into K groups based on similarity.

It works by assigning data points to the nearest cluster centroid and repeatedly updating the centroids until the clusters become stable.

### Algorithm Used

- K-Means Clustering
- Euclidean Distance
- StandardScaler
- Five Customer Clusters
- Random State for Reproducibility

### 1. Finding the Optimal Number of Clusters

The Elbow Method is used to determine the appropriate number of clusters.

It calculates the Within-Cluster Sum of Squares (WCSS) for different values of K.

![Elbow Method](images/elbow_method.webp)

**Observation:** The WCSS decreases as the number of clusters increases. The curve shows a noticeable bend around K = 5, making five clusters a reasonable choice for this analysis.

### 2. Customer Segmentation Visualization

The K-Means model identifies five distinct customer groups based on annual income and spending behavior.

![Customer Segments](images/customer_segments.webp)

**Black markers represent cluster centroids**, indicating the center of each identified customer group.

### 3. Customer Distribution Across Clusters

![Cluster Distribution](images/cluster_distribution.webp)

The model distributes the 200 customers across five clusters:

| Cluster | Number of Customers |
|---|---:|
| Cluster 0 | 20 |
| Cluster 1 | 54 |
| Cluster 2 | 40 |
| Cluster 3 | 39 |
| Cluster 4 | 47 |
| **Total** | **200** |

---

## 💼 Business Insights & Customer Segmentation

Based on customer income and spending behavior, five business-oriented customer segments are identified.

### Customer Segment Distribution

![Customer Segment Distribution](images/customer_segment_distribution.webp)

### 1. High Income – Low Spending Customers

- Have relatively high annual income.
- Show comparatively low spending behavior.
- Represent potential customers for targeted promotions.
- Business Strategy: Personalized offers, premium product recommendations, and loyalty incentives.

### 2. VIP Customers

- Represent a valuable customer group.
- Can be targeted with exclusive offers and premium services.
- Business Strategy: VIP membership, loyalty rewards, and personalized shopping experiences.

### 3. Young High Spenders

- Show relatively high spending scores.
- Represent an opportunity for engagement-focused campaigns.
- Business Strategy: Trend-based promotions, social media campaigns, and exclusive deals.

### 4. Regular Customers

- Demonstrate moderate spending behavior.
- Can be encouraged to increase their purchase frequency.
- Business Strategy: Seasonal discounts, product recommendations, and loyalty programs.

### 5. Budget Customers

- Represent customers with comparatively budget-conscious purchasing behavior.
- May respond well to value-oriented offers.
- Business Strategy: Affordable product bundles, discounts, and promotional campaigns.

**Business Value:** These segments help businesses design targeted marketing strategies instead of applying the same marketing approach to every customer.

*Note: These are business-oriented interpretations of the segments. The cluster IDs and descriptive segment names should not be treated as interchangeable without verifying the cluster centroids.*

---

## 🛠️ Technologies & Tools

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Scikit-learn | Feature scaling and K-Means clustering |
| Jupyter Notebook | Interactive development and analysis |

---

## 📂 Project Structure

```text
Customer-Segmentation-Analysis/
│
├── data/
│   └── Mall_Customers.csv
│
├── notebooks/
│   └── Customer_Segmentation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── clustering.py
│   └── visualization.py
│
├── images/
│   ├── age_boxplot.webp
│   ├── age_distribution.webp
│   ├── cluster_distribution.webp
│   ├── correlation_heatmap.webp
│   ├── customer_segment_distribution.webp
│   ├── customer_segments.webp
│   ├── elbow_method.webp
│   ├── gender_distribution.webp
│   ├── income_boxplot.webp
│   ├── income_distribution.webp
│   ├── income_vs_spending.webp
│   ├── income_vs_spending_gender.webp
│   ├── spending_boxplot.webp
│   └── spending_score_distribution.webp
│
├── reports/
│   └── Project_Report.pdf
│
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/Customer-Segmentation-Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Customer-Segmentation-Analysis
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the following notebook:

```text
notebooks/Customer_Segmentation.ipynb
```

Run the cells to explore the complete analysis and clustering implementation.

---

## 🔮 Future Enhancements

- Implement PCA for dimensionality reduction.
- Evaluate clustering quality using Silhouette Score.
- Compare K-Means with DBSCAN and Hierarchical Clustering.
- Develop an interactive dashboard using Power BI.
- Build an interactive customer segmentation application using Streamlit.
- Explore customer recommendation strategies.

---

## 👩‍💻 Author

**Shweta Kokate**

Artificial Intelligence & Data Science Engineering Student

Interested in Data Science, Machine Learning, Artificial Intelligence, and Data Analytics.

This project represents my practical learning experience in exploratory data analysis, unsupervised machine learning, data visualization, and translating analytical results into business insights.

---

<p align="center">
  ⭐ If you found this project interesting, consider giving this repository a star!
</p>

<p align="center">
  <strong>Turning Data into Insights. Turning Insights into Decisions.</strong>
</p>
