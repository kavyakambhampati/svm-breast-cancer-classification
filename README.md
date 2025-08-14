# SVM Breast Cancer Classification

## 📌 Overview
This project implements **Support Vector Machines (SVM)** for **binary classification** on the Breast Cancer dataset using both **Linear** and **RBF kernels**.  
It includes **visualization of decision boundaries** (in 2D using PCA), **hyperparameter tuning**, and **cross-validation** to evaluate performance.

---

## 📂 Repository Link
🔗 [GitHub Repository](https://github.com/kavyakambhampati/svm-breast-cancer-classification/tree/main)

---

## 🛠 Tools & Libraries Used
- **Python 3**
- **Scikit-learn** – Model training, dataset handling
- **NumPy** – Numerical operations
- **Matplotlib** – Visualization
- **PCA** – Dimensionality reduction for 2D plotting

---

## 🚀 Features
- Loads the **Breast Cancer** dataset from `sklearn.datasets`
- Standardizes features using `StandardScaler`
- Reduces dimensions to 2 using **PCA** for easy visualization
- Trains:
  - **Linear SVM**
  - **RBF Kernel SVM**
- Plots decision boundaries for both kernels
- Evaluates model performance using **5-fold cross-validation**
- Easy to modify **C** and **gamma** for hyperparameter tuning

---

## 📊 Results
The project outputs:
1. **Cross-validation accuracy** for both Linear and RBF models
2. **Decision boundary plots** for visual understanding of classification

Example:
![Linear SVM Decision Boundary](linear_svm_plot.png)
![RBF SVM Decision Boundary](rbf_svm_plot.png)


