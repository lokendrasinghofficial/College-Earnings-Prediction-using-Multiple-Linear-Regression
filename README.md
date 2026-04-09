# 📊 College Earnings Prediction using Multiple Linear Regression

## 📌 Overview
This project analyzes how college characteristics influence post-graduation earnings using Multiple Linear Regression (MLR).

The main objective is to understand the impact of:
- Cost of education
- Student debt
- Graduation rate
- Location (City, Suburb, Town, Rural)

---

## 📂 Dataset
The dataset is a simplified version of the U.S. College Scorecard.

### Features:
- School – Institution name  
- Earnings – Median earnings after graduation  
- Cost – Average cost of attendance  
- Debt – Median student loan debt  
- Grad – Graduation rate  
- City_Rural, City_Suburb, City_Town – Location dummy variables (City is baseline)

---

## ⚙️ Data Preprocessing
- Removed missing and inconsistent values  
- Converted all relevant columns to numeric format  
- Created a unified Cost variable  
- Applied dummy encoding for location  

---

## 📊 Exploratory Data Analysis (EDA)
- Distribution plots showed right-skewness in Earnings and Cost  
- Correlation heatmap indicated:
  - Graduation rate has the strongest positive correlation with earnings  
- Scatter plots showed:
  - Weak relationships: Cost, Debt  
  - Strong relationship: Graduation rate  
- Boxplots revealed:
  - City colleges tend to have slightly higher earnings  

---

## 📈 Model 1: Basic Regression
Variables used:
- Cost
- Debt
- Grad  

**Results:**
- R² = 0.308  
- Graduation rate is the most significant predictor  
- Cost has weak statistical significance  

---

## 📈 Model 2: Regression with Location
Variables used:
- Cost
- Debt
- Grad
- City_Rural
- City_Suburb
- City_Town  

**Results:**
- R² = 0.312  
- Slight improvement after adding location  
- Rural and Town colleges show lower earnings compared to City  

---

## 🔍 Key Insights
- Graduation rate is the strongest predictor of earnings  
- Debt has moderate influence  
- Cost has weak impact  
- Location has a small but noticeable effect  

---

## 📌 Conclusion
Adding location-based dummy variables improves the model slightly. However, the overall R² (~31%) indicates that additional factors not included in the model also affect post-college earnings.

---

## 🛠️ Technologies Used
- Python  
- Pandas  
- Matplotlib  
- Seaborn  
- Statsmodels  

---

## 🚀 How to Run
1. Clone the repository  
2. Open the notebook in Google Colab or Jupyter Notebook  
3. Run all cells step-by-step  

---

## 👤 Author
Lokendra Singh  
AI & ML Student  
