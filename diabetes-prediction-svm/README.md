# 🏥 Diabetes Prediction using Support Vector Machine (SVM)

A binary classification model that predicts whether a patient has diabetes using the PIMA Indians Diabetes dataset and a Support Vector Machine (SVM) algorithm.

## 📌 Overview

This project implements a **supervised SVM classifier** to a real-world healthcare dataset. The model learns a hyperplane that separates diabetic from non-diabetic patients, then classifies new data points based on which side of the hyperplane they fall on.

This type of predictive modelling is applicable to **personalised health interventions** and clinical decision-support systems.

## 🗂️ Dataset

- **Source:** PIMA Indians Diabetes Dataset (`diabetes.csv`)
- **Subjects:** Women only
- **Features:** Pregnancies, Glucose, Blood Pressure, Skin Thickness, Insulin, BMI, Diabetes Pedigree Function, Age
- **Target:** Diabetic (1) or Non-Diabetic (0)

## 🔍 What This Project Covers

- Data loading and statistical analysis
- Class distribution analysis (diabetic vs. non-diabetic)
- Feature standardisation using `StandardScaler`
- Train/test split
- Training an SVM classifier
- Evaluating accuracy on both training and test sets
- Making predictions on new patient data

## 🛠 Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core language |
| Pandas / NumPy | Data manipulation |
| scikit-learn | SVM, StandardScaler, accuracy metrics |

## 📈 Results

The SVM classifier achieves strong accuracy on the test set, demonstrating that clinical features are informative predictors of diabetes risk when appropriately scaled.

## 🚀 How to Run

```bash
git clone https://github.com/MbongeniThwala-projects/diabetes-prediction-svm.git
cd diabetes-prediction-svm

pip install scikit-learn pandas numpy

jupyter notebook Diabetes_Prediction_using_SVM.ipynb
```

## 💡 Key Learnings

- Feature standardisation is critical for SVM; the algorithm is sensitive to feature scale
- SVMs are particularly effective for binary classification problems with clear class boundaries
- Healthcare ML requires careful evaluation of both false positives and false negatives given clinical consequences
