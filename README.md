# 💳 Credit Card Fraud Detection System

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)

An advanced **Machine Learning project** designed to recognize and predict fraudulent credit card transactions, addressing extreme class imbalance to maximize fraud detection precision and recall.

---

## 📌 Project Overview
Credit card fraud is one of the most critical challenges facing financial institutions today. In this dataset, genuine transactions outnumber fraudulent ones by over 99.8%, creating an extreme class-imbalance problem. This project implements sophisticated data pre-processing, feature scaling, imbalance handling (SMOTE / Random Under-sampling), and robust classification algorithms.

---

## 🎯 Key Highlights
* **Comprehensive Exploratory Data Analysis (EDA)**: Correlation heatmaps, transaction amount distributions, and temporal analysis.
* **Imbalance Handling**: Tackled the low-representation problem of fraud cases via resampled distributions.
* **Model Training & Comparison**:
  * Logistic Regression
  * Decision Trees & Random Forest Classifier
  * XGBoost / Ensemble methods
* **Performance Evaluation**: Evaluated using Precision-Recall AUC, ROC-AUC curve, Confusion Matrix, and F1-score rather than simple accuracy.

---

## 🛠️ Tech Stack & Libraries
* **Language**: Python 3.8+
* **Environment**: Jupyter Notebook
* **Libraries**: `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `imbalanced-learn`

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/vishwasahuja62-maker/Credit-Card-Fraud-Detection-Project.git
cd Credit-Card-Fraud-Detection-Project
```

### 2. Install dependencies
```bash
pip install numpy pandas matplotlib seaborn scikit-learn imbalanced-learn jupyter
```

### 3. Launch the notebook
```bash
jupyter notebook Credit_Card_Fraud_Detection.ipynb
```

---

## 👤 Author
* **Vishwas Ahuja** - [GitHub Profile](https://github.com/vishwasahuja62-maker)
