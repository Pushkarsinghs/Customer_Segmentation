# 🎯 Customer Segmentation & Retention Engine

An end-to-end Machine Learning pipeline and Business Intelligence dashboard identifying high-value customer cohorts to drive targeted marketing and retention strategies.

---

## 📖 Executive Summary

Treating all customers the same leads to wasted marketing spend and high churn rates. This project analyzes over **540,000 retail transactions** to mathematically identify distinct purchasing behaviors. By engineering an **RFM (Recency, Frequency, Monetary)** matrix and applying a K-Means clustering algorithm, the customer base was partitioned into 4 actionable business segments. The resulting data was operationalized into an interactive Power BI dashboard for executive decision-making.

## 🛠️ Technology Stack

- Language & Environment:Python 3, Jupyter Notebooks, VS Code
- Data Engineering & Math: Pandas, NumPy
- Machine Learning: Scikit-Learn (K-Means Clustering, StandardScaler)
- Data Visualization: Matplotlib, Seaborn
- Business Intelligence: Power BI (DAX, Interactive Slicers, Custom Tooltips)

---

## ⚙️ The Data Pipeline & Methodology

### 1. Data Ingestion & Preprocessing

- Source: Extracted 541,909 rows of raw transactional data from the [UCI Online Retail Dataset](https://archive.ics.uci.edu/ml/datasets/online+retail).
- Cleaning: Removed missing `CustomerID`s, filtered out canceled orders (Invoice numbers starting with 'C'), and eliminated negative or zero quantity/price anomalies.

### 2. Feature Engineering (RFM Analysis)

Transactional data cannot be clustered directly. The data was rolled up to the customer level to generate three distinct behavioral metrics:

- Recency: Days since the customer's last recorded purchase.
- Frequency: Total number of distinct orders placed.
- Monetary: Total lifetime financial value of the customer.

### 3. Mathematical Optimization & Machine Learning

- Scaling: Applied logarithmic transformations (`np.log1p`) to handle severe right-skewness in retail spend, followed by standardizing the variance (`StandardScaler`) to ensure Euclidean distances were calculated accurately.
- Optimization: Deployed the Elbow Method to calculate within-cluster variance (Inertia) across 10 iterations, mathematically determining **k=4** as the optimal number of segments.
- Clustering: Fit the K-Means algorithm to label every customer into a specific group.

---

## 📊 Business Intelligence & Strategy

The K-Means model output was loaded into Power BI, where custom DAX measures were written to power an interactive dashboard.

(🖼️ Insert a screenshot or GIF of your Power BI Dashboard here)

### The 4 Customer Personas

1. 🟢 Loyal Champions: High spend, frequent buyers, recent purchases.
   - Strategy: VIP early access, loyalty programs, and high-tier upsells.
2. 🔴 At-Risk High Spenders: High lifetime spend, but haven't purchased recently.
   - Strategy:Aggressive win-back campaigns, "We miss you" targeted discounts.
3. 🔵 Bargain Hunters: Low spend, but frequent and recent buyers.
   - Strategy: Bundle deals, volume discounts, and low-friction product recommendations.
4. ⚪ New / Dormant Leads: Low spend, infrequent, long time since last purchase.
   - Strategy: Automated onboarding drip campaigns and re-engagement surveys.

---
