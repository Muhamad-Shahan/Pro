# 🩸 GlucoCheck: Comparative Analysis of Diabetes Prediction

[![Model](https://img.shields.io/badge/Best%20Model-SVM-green.svg)]()
[![Accuracy](https://img.shields.io/badge/Accuracy-88%25-blue.svg)]()
[![Course](https://img.shields.io/badge/Course-Data%20Mining-orange.svg)]()

## 📋 Project Overview
This project is a comprehensive Data Mining study aimed at predicting the onset of diabetes based on diagnostic measures. 

The study involved a **Comparative Analysis** of three machine learning algorithms to determine the most effective model for clinical prediction.

## 🔬 Methodology
We evaluated the **Pima Indians Diabetes Dataset** using the following pipeline:
1.  **EDA:** Distribution analysis and correlation matrices.
2.  **Preprocessing:** Handling null values and **Standard Scaling** (crucial for SVM).
3.  **Balancing:** Addressed class imbalance using oversampling.
4.  **Modeling:** Trained KNN, Naive Bayes, and SVM.

## 📊 Results & Model Comparison
As detailed in the [Project Presentation](docs/M-Shahan_Assignment.pptx), Support Vector Machine (SVM) outperformed other models.

| Algorithm | Accuracy | Precision | Recall |
| :--- | :--- | :--- | :--- |
| **K-Nearest Neighbors (KNN)** | 85% | 0.82 | 0.79 |
| **Naive Bayes** | 83% | 0.80 | 0.76 |
| **Support Vector Machine (SVM)** | **88%** | **0.85** | **0.82** |

> 🏆 **Winner:** SVM was selected for the final deployment due to its superior stability and accuracy.

```bash
# Run the application
streamlit run app.py
