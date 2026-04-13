# 🏠 Boston Housing Price Analysis

## 📖 Overview
This project focuses on analyzing the Boston Housing dataset to understand the key factors influencing house prices. It includes data preprocessing, exploratory data analysis (EDA), visualization, and building a Linear Regression model for prediction.

---

## 📊 Dataset
- Source: Kaggle
- The dataset contains various features related to housing such as:
  - Crime rate (CRIM)
  - Number of rooms (RM)
  - Pollution level (NOX)
  - Tax rate (TAX)
  - Lower income population (LSTAT)
- Target Variable: **MEDV (Median House Price)**

---

## 🧹 Data Cleaning
- Identified missing values in columns like CRIM, ZN, INDUS, CHAS, AGE, LSTAT
- Handled missing data using:
  - Mean / Median imputation
- Verified dataset consistency and structure

---

## 📈 Exploratory Data Analysis (EDA)

### Visualizations used:
- Histograms → distribution of features
- Heatmap → correlation between features
- Scatter plots → feature vs price relationship
- Boxplots → outlier detection

---

## 🔍 Key Insights

- 📈 **RM (number of rooms)** has the strongest positive impact on price  
- 📉 **LSTAT (low-income population)** has the strongest negative impact  
- 🌫️ **NOX (pollution)** reduces house prices  
- 🚔 **CRIM (crime rate)** negatively affects property value  
- 🎓 **PTRATIO (education quality)** influences pricing  

---

## 🤖 Model: Linear Regression

- Split data into training and testing sets (80/20)
- Trained a Linear Regression model
- Predicted house prices using test data

---

## 📊 Results

- Model achieved an R² score of approximately **0.7 – 0.8**
- Successfully captured relationships between features and price

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## ▶️ How to Run

1. Clone the repository
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn
