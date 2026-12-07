# 🛍️ Customer Segmentation Analysis using K-Means Clustering

<p align="center">
  <strong>Transforming Customer Data into Meaningful Business Insights using Machine Learning</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-blue?logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Machine%20Learning-K--Means-orange" />
  <img src="https://img.shields.io/badge/Scikit--Learn-ML-blue?logo=scikitlearn" />
  <img src="https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas" />
  <img src="https://img.shields.io/badge/Project-Completed-success" />
</p>

---

## 📌 Project Overview

Customer Segmentation is an important application of Machine Learning that helps businesses understand their customers based on demographics, income, and purchasing behavior.

In this project, I developed an end-to-end customer segmentation analysis using **K-Means Clustering**, an unsupervised machine learning algorithm.

The project uses the Mall Customers Dataset to identify hidden customer patterns based on Age, Annual Income, and Spending Score.

By grouping customers into meaningful segments, businesses can develop personalized marketing strategies, improve customer engagement, and make better data-driven decisions.

## 🎯 Project Objectives

- Analyze customer demographics and purchasing behavior.
- Perform Exploratory Data Analysis (EDA).
- Identify patterns and relationships between customer attributes.
- Detect outliers using statistical visualization.
- Apply feature scaling before clustering.
- Determine the optimal number of clusters using the Elbow Method.
- Implement K-Means Clustering.
- Visualize customer groups and cluster centroids.
- Generate actionable business insights.

---

## 📊 Dataset Description

**Dataset:** Mall Customers Dataset

**Total Records:** 200 Customers

| Feature | Description |
|---|---|
| CustomerID | Unique customer identification number |
| Gender | Male/Female |
| Age | Customer age |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1–100) | Score assigned based on customer spending behavior |

### Features Selected for Clustering

- Age
- Annual Income (k$)
- Spending Score (1–100)

---

## 🛠️ Technologies & Tools Used

| Technology | Purpose |
|---|---|
| Python | Core Programming Language |
| Pandas | Data Manipulation and Analysis |
| NumPy | Numerical Computation |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| StandardScaler | Feature Scaling |
| Jupyter Notebook | Development Environment |

---

## ⚙️ Project Workflow

1. **Data Loading:** Imported the dataset using Pandas.
2. **Data Inspection:** Examined dataset structure, columns, and data types.
3. **Data Cleaning:** Checked missing values, duplicates, and consistency.
4. **Exploratory Data Analysis:** Analyzed customer demographics and spending behavior.
5. **Data Visualization:** Created histograms, boxplots, scatter plots, and heatmaps.
6. **Outlier Detection:** Examined numerical features using boxplots.
7. **Correlation Analysis:** Studied relationships between numerical variables.
8. **Feature Selection:** Selected relevant attributes for clustering.
9. **Feature Scaling:** Applied StandardScaler.
10. **Optimal Cluster Selection:** Used the Elbow Method.
11. **Model Building:** Implemented K-Means Clustering.
12. **Cluster Visualization:** Visualized customer groups and centroids.
13. **Business Insights:** Interpreted customer segments and marketing opportunities.

---

# 📈 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to understand customer characteristics, identify patterns, and discover relationships between different variables.

## 1. Customer Demographics

### Gender Distribution

![Gender Distribution](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/gender_distribution.png)

### Customer Age Distribution

![Age Distribution](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/age_distribution.png)

### Annual Income Distribution

![Income Distribution](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/income_distribution.png)

### Spending Score Distribution

![Spending Score Distribution](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/spending_score_distribution.png)

## 2. Outlier Detection

Boxplots were used to examine the distribution of numerical features and identify potential outliers.

### Age Boxplot

![Age Boxplot](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/age_boxplot.png)

### Annual Income Boxplot

![Income Boxplot](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/income_boxplot.png)

### Spending Score Boxplot

![Spending Boxplot](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/spending_boxplot.png)

## 3. Correlation Analysis

The correlation heatmap helps understand relationships between numerical features.

![Correlation Heatmap](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/correlation_heatmap.png)

*Note: CustomerID is an identifier and does not represent a meaningful customer behavior feature.*

## 4. Relationship Analysis

### Annual Income vs Spending Score

![Income vs Spending](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/income_vs_spending.png)

### Annual Income vs Spending Score by Gender

![Income vs Spending by Gender](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/income_vs_spending_gender.png)

---

# 🤖 Machine Learning Model

## K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm that divides a dataset into K different clusters based on similarities between data points.

The algorithm assigns each data point to the nearest cluster centroid and updates the centroids iteratively until the clusters become stable.

### Algorithm Used

- K-Means Clustering
- Euclidean Distance
- StandardScaler
- Elbow Method
- Random State for Reproducibility

## 1. Feature Scaling

StandardScaler was applied to standardize the selected features before clustering.

Feature scaling is important because the selected variables have different measurement ranges.

## 2. Finding the Optimal Number of Clusters

The Elbow Method was used to determine the optimal number of clusters.

It calculates the Within-Cluster Sum of Squares (WCSS) for different values of K.

![Elbow Method](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/elbow_method.png)

**Observation:** The Elbow Method indicates that K = 5 is a reasonable choice for this customer segmentation analysis.

## 3. Customer Segmentation

The K-Means model was implemented to group customers into five different clusters based on their characteristics.

![Customer Segments](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/customer_segments.png)

The visualization displays different customer groups using color-coded clusters and their centroids.

## 4. Cluster Distribution

The following visualization represents the distribution of customers across the identified clusters.

![Cluster Distribution](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/cluster_distribution.png)

## 5. Customer Segment Distribution

![Customer Segment Distribution](https://raw.githubusercontent.com/ShwetaDKokate/Customer_Segmentation_Analysis/main/images/customer_segment_distribution.png)

---

# 💼 Business Insights & Customer Segmentation

The clustering analysis identifies five customer segments based on income and spending behavior.

### 1. High Income – High Spending Customers

**Characteristics:**
- Higher annual income.
- Higher spending score.
- Strong purchasing potential.

**Business Strategy:**
- Premium membership programs.
- Exclusive offers.
- Personalized shopping experiences.
- VIP loyalty rewards.

### 2. High Income – Low Spending Customers

**Characteristics:**
- Higher annual income.
- Lower spending score.
- Potential for increased customer engagement.

**Business Strategy:**
- Personalized product recommendations.
- Special promotional offers.
- Targeted marketing campaigns.

### 3. Average Income – Average Spending Customers

**Characteristics:**
- Moderate annual income.
- Moderate spending behavior.
- Regular purchasing patterns.

**Business Strategy:**
- Seasonal discounts.
- Loyalty programs.
- Product recommendations.

### 4. Low Income – High Spending Customers

**Characteristics:**
- Lower annual income.
- Higher spending score.
- Active purchasing behavior.

**Business Strategy:**
- Value-based promotions.
- Special shopping deals.
- Customer engagement campaigns.

### 5. Low Income – Low Spending Customers

**Characteristics:**
- Lower annual income.
- Lower spending score.
- Relatively lower purchasing engagement.

**Business Strategy:**
- Budget-friendly products.
- Affordable product bundles.
- Discount campaigns.

### Business Benefits

Customer segmentation helps businesses:

- Personalize marketing campaigns.
- Improve customer retention.
- Increase customer engagement.
- Identify valuable customer groups.
- Optimize promotional strategies.
- Make better business decisions.

*Note: These are general business interpretations. Actual cluster IDs should be mapped to their respective centroids before assigning individual segment names.*

---

# 📂 Project Structure

```text
Customer_Segmentation_Analysis/
│
├── data/
│   └── Mall_Customers.csv
│
├── images/
│   ├── age_boxplot.png
│   ├── age_distribution.png
│   ├── cluster_distribution.png
│   ├── correlation_heatmap.png
│   ├── customer_segment_distribution.png
│   ├── customer_segments.png
│   ├── elbow_method.png
│   ├── gender_distribution.png
│   ├── income_boxplot.png
│   ├── income_distribution.png
│   ├── income_vs_spending.png
│   ├── income_vs_spending_gender.png
│   ├── spending_boxplot.png
│   └── spending_score_distribution.png
│
├── notebooks/
│   └── Customer_Segmentation.ipynb
│
├── src/
│   ├── preprocessing.py
│   ├── clustering.py
│   └── visualization.py
│
├── reports/
│   └── Project_Report.pdf
│
├── requirements.txt
│
└── README.md
```

---

# 🚀 Getting Started

Follow these steps to run the project on your local machine.

### 1. Clone the Repository

```bash
git clone https://github.com/ShwetaDKokate/Customer_Segmentation_Analysis.git
```

### 2. Navigate to the Project Directory

```bash
cd Customer_Segmentation_Analysis
```

### 3. Install Required Libraries

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open the Notebook

Navigate to:

`notebooks/Customer_Segmentation.ipynb`

Run the notebook cells sequentially to explore the complete analysis and machine learning implementation.

---

# 📌 Project Highlights

- End-to-End Data Science Project.
- Data Cleaning and Preprocessing.
- Exploratory Data Analysis (EDA).
- Statistical Analysis.
- Data Visualization.
- Outlier Detection.
- Correlation Analysis.
- Feature Selection and Scaling.
- Elbow Method.
- K-Means Clustering.
- Customer Segmentation.
- Business Insights and Recommendations.

---

# 🔮 Future Enhancements

- Apply PCA for dimensionality reduction.
- Evaluate clustering performance using Silhouette Score.
- Compare K-Means with DBSCAN and Hierarchical Clustering.
- Develop an interactive dashboard using Power BI.
- Deploy the project using Streamlit.
- Explore customer recommendation systems.

---

# 👩‍💻 Author

**Shweta Devram Kokate**

Artificial Intelligence & Data Science Engineering Student

**Technical Interests:**
- Data Science
- Machine Learning
- Artificial Intelligence
- Data Analytics
- Python Programming

🔗 **GitHub Profile:** [ShwetaDKokate](https://github.com/ShwetaDKokate)

---

<p align="center">
  ⭐ If you found this project interesting, consider giving this repository a star!
</p>

<p align="center">
  <strong>Turning Data into Insights. Turning Insights into Decisions.</strong>
</p>
