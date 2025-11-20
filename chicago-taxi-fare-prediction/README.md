# 🚖 Chicago Taxi Fare Prediction

A regression model that predicts taxi fares from historical trip data using feature engineering and a neural network built with Keras.

## 📌 Overview

An end-to-end machine learning pipeline on the Chicago Taxi dataset, covering raw data exploration through to a trained regression model achieving an **R² of 0.82**.

## 🗂️ Dataset

- **Source:** Chicago Taxi Trips dataset
- **Size:** ~31,694 rows × 18 columns
- **Target Variable:** Taxi fare amount

## 🔍 What This Project Covers

- Exploratory Data Analysis (EDA) and missing value detection
- Feature selection and identification of columns with predictive value
- Feature engineering from distance, trip duration, and time-of-day variables
- Handling missing data (imputation strategies)
- Building and training a neural network regression model using Keras
- Model evaluation using R² and RMSE

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib / Plotly | Visualisation |
| Keras (TensorFlow) | Neural network model |

## 📈 Results

| Metric | Value |
|--------|-------|
| R² Score | **0.82** |
| Improvement | RMSE reduced after feature engineering |

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/MbongeniThwala-projects/chicago-taxi-fare-prediction.git
cd chicago-taxi-fare-prediction

# Install dependencies
pip install pandas numpy matplotlib plotly keras tensorflow

# Launch notebook
jupyter notebook Chicago_Taxi_fare_Prediction.ipynb
```

## 💡 Key Learnings

- Feature engineering on temporal and geographic variables significantly improves regression model performance
- Neural networks can outperform linear models on structured tabular data when features are well-engineered
- Careful handling of missing values is critical to avoid data leakage
