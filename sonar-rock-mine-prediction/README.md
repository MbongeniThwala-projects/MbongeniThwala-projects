# 🛡️ Sonar Rock vs Mine Prediction

A binary classification model that analyses sonar signal data to predict whether an underwater object is a **rock** or a **mine**, simulating a submarine radar scanner.

## 📌 Overview

This project uses **Logistic Regression** to classify sonar returns. The dataset contains 60 sonar frequency features with no column headers, making feature interpretation a central challenge. The model is evaluated on its ability to correctly distinguish between the two object types.

## 🗂️ Dataset

- **Source:** Sonar Data (`Sonar Data.csv`)
- **Samples:** 208 observations
- **Features:** 60 continuous sonar frequency readings (unlabelled)
- **Target:** Rock (R) or Mine (M)

## 🔍 What This Project Covers

- Loading an unlabelled dataset and interpreting its structure
- Statistical analysis with `.describe()` and value counts
- Handling datasets without named feature columns
- Train/test split with stratification
- Training a Logistic Regression classifier
- Evaluating accuracy on training and test data
- Predicting object type for new sonar readings

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas / NumPy | Data handling |
| scikit-learn | Logistic Regression, train/test split, accuracy_score |

## 📈 Results

The Logistic Regression model achieves good accuracy, demonstrating that even without labelled features, frequency patterns carry sufficient signal to distinguish rocks from mines.

## 🚀 How to Run

```bash
git clone https://github.com/MbongeniThwala-projects/sonar-rock-mine-prediction.git
cd sonar-rock-mine-prediction

pip install scikit-learn pandas numpy

jupyter notebook Sonar_Rock_and_Mine_Predictions.ipynb
```

## 💡 Key Learnings

- Unlabelled feature data is common in real-world ML - domain knowledge is needed to interpret what features represent
- Logistic Regression is a strong, interpretable baseline for binary classification
- High-dimensional data (60 features) can still be modelled effectively with classic algorithms before reaching for deep learning
