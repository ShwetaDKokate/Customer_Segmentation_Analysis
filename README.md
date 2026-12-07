# 🛍️ Customer Segmentation Analysis using K-Means Clustering

> An End-to-End Machine Learning Project to Analyze Customer Behavior and Segment Mall Customers Using K-Means Clustering.

## 📌 Project Overview

Customer Segmentation is an important application of Machine Learning in the retail and marketing industry.

This project focuses on analyzing mall customer data and grouping customers into different segments based on their age, annual income, and spending score using the **K-Means Clustering Algorithm**.

The main objective is to identify meaningful customer groups, understand their purchasing behavior, and generate useful business insights that can help companies improve their marketing strategies and customer engagement.

## 🎯 Project Objectives

- Analyze customer demographics and purchasing behavior.
- Perform Exploratory Data Analysis (EDA).
- Understand relationships between customer attributes.
- Identify meaningful customer groups using K-Means Clustering.
- Determine the optimal number of clusters using the Elbow Method.
- Visualize customer segments through different graphs.
- Generate business insights from customer segmentation.

## 📂 Dataset Information

**Dataset:** Mall Customers Dataset

The dataset contains customer information with the following attributes:

| Column | Description |
|---|---|
| CustomerID | Unique customer identification number |
| Gender | Gender of the customer |
| Age | Age of the customer |
| Annual Income (k$) | Annual income in thousand dollars |
| Spending Score (1-100) | Score assigned based on customer spending behavior |

### Features Selected for Clustering

The following three features were selected:

- Age
- Annual Income (k$)
- Spending Score (1-100)

These features help identify different customer purchasing patterns.

## 🛠️ Technologies & Libraries Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Jupyter Notebook | Development Environment |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| K-Means | Clustering Algorithm |
| StandardScaler | Feature Scaling |

## ⚙️ Project Workflow

1. Data Collection
2. Data Loading
3. Data Cleaning and Preprocessing
4. Exploratory Data Analysis (EDA)
5. Feature Selection
6. Feature Scaling using StandardScaler
7. Finding Optimal Clusters using Elbow Method
8. Applying K-Means Clustering
9. Customer Segmentation
10. Data Visualization
11. Business Insights and Interpretation

## 🔍 Exploratory Data Analysis (EDA)

EDA was performed to understand customer characteristics and identify patterns in the dataset.

The analysis includes:

- Gender Distribution
- Customer Age Distribution
- Annual Income Distribution
- Spending Score Distribution
- Age Outlier Analysis
- Annual Income Outlier Analysis
- Spending Score Outlier Analysis
- Correlation Analysis
- Income vs Spending Score Analysis

## 📊 Data Visualizations

The following visualizations provide a better understanding of customer demographics, income patterns, spending behavior, and clustering results.

### 1. Gender Distribution

![Gender Distribution](images/gender_distribution.webp)

### 2. Customer Age Distribution

![Age Distribution](images/age_distribution.webp)

### 3. Annual Income Distribution

![Income Distribution](images/income_distribution.webp)

### 4. Spending Score Distribution

![Spending Score Distribution](images/spending_score_distribution.webp)

### 5. Age Boxplot

![Age Boxplot](images/age_boxplot.webp)

### 6. Annual Income Boxplot

![Income Boxplot](images/income_boxplot.webp)

### 7. Spending Score Boxplot

![Spending Boxplot](images/spending_boxplot.webp)

### 8. Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.webp)

### 9. Income vs Spending Score

![Income vs Spending](images/income_vs_spending.webp)

### 10. Income vs Spending by Gender

![Income vs Spending Gender](images/income_vs_spending_gender.webp)

### 11. Elbow Method

![Elbow Method](images/elbow_method.webp)

### 12. Customer Segments

![Customer Segments](images/customer_segments.webp)

### 13. Cluster Distribution

![Cluster Distribution](images/cluster_distribution.webp)

### 14. Customer Segment Distribution

![Customer Segment Distribution](images/customer_segment_distribution.webp)

## 🤖 Machine Learning Model

### K-Means Clustering

K-Means is an unsupervised Machine Learning algorithm used to divide data points into a predefined number of clusters.

It groups customers based on similarities in their selected features.

### Feature Scaling

StandardScaler was used to standardize the selected features before applying the K-Means algorithm.

### Elbow Method

The Elbow Method was used to identify the optimal number of clusters by analyzing the Within-Cluster Sum of Squares (WCSS).

The optimal number of clusters selected for this project is **5**.

### Model Implementation

K-Means Clustering was applied using Scikit-learn to group customers into five different segments based on their characteristics.

## 👥 Customer Segments & Business Interpretation

The five customer segments can be interpreted as follows:

| Segment | Customer Category | Business Interpretation |
|---|---|---|
| Cluster 1 | High Income, High Spending | Premium customers with high purchasing potential |
| Cluster 2 | High Income, Low Spending | Customers with income potential but lower spending |
| Cluster 3 | Low Income, High Spending | Customers who spend actively despite lower income |
| Cluster 4 | Low Income, Low Spending | Customers with relatively lower purchasing activity |
| Cluster 5 | Average Customers | Customers with moderate income and spending behavior |

*Note: These are general business interpretations of the cluster profiles. Actual customer categories should be verified against the cluster centroids.*

## 💡 Key Business Insights

- Customer segmentation helps businesses understand different customer groups.
- High-income and high-spending customers can be targeted with premium offers.
- High-income but low-spending customers may respond to personalized promotions.
- Low-income but high-spending customers can be engaged through suitable offers and loyalty programs.
- Low-income and low-spending customers may benefit from budget-friendly promotions.
- Customer segmentation can support better marketing decisions and customer relationship management.

## 📁 Project Structure

```text
Customer-Segmentation-Analysis/
│
├── data/
│   └── Mall_Customers.csv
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
├── notebooks/
│   └── Customer_Segmentation.ipynb
│
├── reports/
│   └── Project_Report.pdf
│
├── src/
│   ├── preprocessing.py
│   ├── clustering.py
│   └── visualization.py
│
├── requirements.txt
│
└── README.md
```

## 🚀 Installation & Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/shwetakokate-cryptoo/Customer-Segmentation-Analysis.git
```

### Step 2: Navigate to Project Folder

```bash
cd Customer-Segmentation-Analysis
```

### Step 3: Install Required Libraries

```bash
pip install -r requirements.txt
```

### Step 4: Launch Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Open the Notebook

Navigate to:

`notebooks/Customer_Segmentation.ipynb`

Run the notebook cells sequentially to explore the dataset, perform EDA, apply K-Means clustering, and visualize the customer segments.

## 📈 Project Outcomes

Through this project, I gained practical experience in:

- Data preprocessing and feature selection.
- Exploratory Data Analysis.
- Statistical data visualization.
- Feature scaling.
- Unsupervised Machine Learning.
- K-Means Clustering.
- Cluster evaluation using the Elbow Method.
- Customer behavior analysis.
- Extracting business insights from data.

## 🔮 Future Improvements

- Develop an interactive customer segmentation dashboard using Streamlit.
- Add more customer behavior features.
- Compare different clustering algorithms.
- Improve cluster evaluation using additional metrics.
- Build a customer segmentation system for real-world retail applications.

## 👩‍💻 Author

**Shweta Devram Kokate**

Artificial Intelligence & Data Science Engineering Student

**Technical Interests:**
- Python Programming
- Data Analytics
- Machine Learning
- Data Visualization
- Artificial Intelligence

🔗 **GitHub:** [shwetakokate-cryptoo](https://github.com/shwetakokate-cryptoo)

---

⭐ If you find this project interesting, consider giving it a star!

**Thank you for visiting my project!**
