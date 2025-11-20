# 🛍️ Customer Segmentation using K-Means Clustering

An unsupervised machine learning project that segments mall customers into distinct groups based on their **spending behaviour and purchase patterns**.

## 📌 Overview

This project applies **K-Means clustering** to discover natural groupings in the data. The objective is to identify segments such as "high spenders" vs "budget-conscious" customers, which can drive targeted marketing strategies.

## 🗂️ Dataset

- **Source:** Mall Customers dataset (`Mall_Customers.csv`)
- **Features:** CustomerID, Gender, Age, Annual Income, Spending Score
- **Target:** None - unsupervised segmentation

## 🔍 What This Project Covers

- Loading and exploring customer data
- Statistical analysis with `.describe()`
- Data visualisation with Seaborn and Matplotlib
- Choosing the optimal number of clusters (Elbow Method)
- Training a K-Means clustering model
- Visualising customer segments in 2D feature space
- Interpreting cluster characteristics (regular vs. non-regular spenders)

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas / NumPy | Data manipulation |
| scikit-learn | KMeans clustering |
| Matplotlib / Seaborn | Cluster visualisation |

## 📈 Results

Customers were successfully segmented into distinct groups. Key segments identified:

- **High income, high spending** (premium targets)
- **High income, low spending** (untapped opportunity)
- **Low income, high spending** (loyalty-focused customers)
- **Average income/spending** (core majority)

## 🚀 How to Run

```bash
git clone https://github.com/MbongeniThwala-projects/customer-segmentation-kmeans.git
cd customer-segmentation-kmeans

pip install scikit-learn pandas numpy matplotlib seaborn

jupyter notebook Customer_Segmentation_using_K_Means_Clustering.ipynb
```

## 💡 Key Learnings

- Unsupervised learning reveals hidden structure without needing labels
- The Elbow Method is a simple but effective way to determine optimal cluster count
- Cluster visualisation is key to communicating insights to business stakeholders
