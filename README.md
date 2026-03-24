# Medical Survival Prediction System: Breast Cancer Analysis
### Machine Learning Classification & Regression | University of Westminster

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.4-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.26-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)

---

## 🚀 Pipeline Overview
This project develops a robust predictive system for breast cancer patient outcomes, focusing on both **mortality classification** and **survival time regression**. By leveraging clinical datasets, the system aims to provide data-driven insights for medical prognosis.

<p align="left">
  <a href="./_Notebook1.ipynb">
    <img src="https://img.shields.io/badge/Step_1:_Data_Cleaning_&_EDA-00599C?style=for-the-badge&logo=jupyter&logoColor=white" alt="Notebook 1" />
  </a>
  <a href="./_Notebook2.ipynb">
    <img src="https://img.shields.io/badge/Step_2:_Classification_Models-007ACC?style=for-the-badge&logo=jupyter&logoColor=white" alt="Notebook 2" />
  </a>
  <a href="./_Notebook3.ipynb">
    <img src="https://img.shields.io/badge/Step_3:_Regression_&_Ensembles-0086D6?style=for-the-badge&logo=jupyter&logoColor=white" alt="Notebook 3" />
  </a>
</p>

---

## 📌 Key Features
* **Rigorous Preprocessing:** Comprehensive data cleaning pipeline including outlier detection, missing value imputation, and feature scaling (Notebook 1).
* **Classification Suite:** Implementation of **k-Nearest Neighbors (k-NN)**, **Logistic Regression**, and **Decision Trees** to predict patient mortality.
* **Hyperparameter Optimization:** Utilized `GridSearchCV` to fine-tune model parameters for maximum sensitivity and F1-score.
* **Survival Time Regression:** Developed regression models to estimate patient survival duration in months.
* **Ensemble Learning:** Built an ensemble classifier to aggregate model strengths and improve overall predictive stability.

---

## 🛠️ Methodology & Tech Stack
* **Preprocessing:** `Scikit-Learn` (StandardScaler, OneHotEncoder), `Pandas`.
* **Algorithms:** k-NN, Logistic Regression, Decision Tree Classifiers/Regressors.
* **Validation:** K-Fold Cross-Validation and Confusion Matrix analysis.
* **Optimization:** Exhaustive grid search for parameter tuning.

---

## 📂 Repository Structure
* `_Notebook1.ipynb`: **Data Engineering.** Focuses on "Cleaning stuff," handling categorical encoding, and initial exploratory data analysis.
* `_Notebook2.ipynb`: **Classification Workflow.** Comparison of baseline models and initial performance metrics.
* `_Notebook3.ipynb`: **Advanced Modeling.** Final optimization, regression analysis, and the implementation of the ensemble classifier.


