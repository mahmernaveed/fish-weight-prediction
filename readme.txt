# 🐟 Fish Weight Prediction using Regression Analysis.

## 📌 Overview
This project performs a comprehensive regression analysis to predict the weight of fish using easily measurable physical characteristics such as length, height, and width. The study compares multiple regression models and selects the best-performing model based on prediction accuracy.

---

## 🎯 Objective
To build and evaluate regression models that can accurately estimate fish weight, helping improve decision-making in fisheries and fish markets.

---

## 📊 Dataset
- Fish Market Dataset  
- 158 samples of Northern European freshwater fish  
- Features include:
  - Length1, Length2, Length3
  - Height
  - Width
  - Species
  - Weight (target variable)

---

## 🛠️ Tools & Technologies
- Python  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  

---

## 🔍 Data Preprocessing
- Removed invalid data point (weight = 0 g)  
- Outlier detection using IQR method  
- Removed 3 extreme outliers  
- Handled multicollinearity:
  - Dropped Length1 & Length2 (high correlation > 0.99)  
- One-hot encoded categorical variable (Species)  
- Train-test split: 80/20  

---

## 📈 Models Implemented

### 1️⃣ Linear Regression
- Standard additive model  
- RMSE:
  - Test: 73.04 g  
  - Full Dataset: 74.62 g  

---

### 2️⃣ Interaction Regression (Best Model ✅)
- Includes interaction terms:
  - Length × Height  
  - Length × Width  
  - Height × Width  
- Captures real-world volumetric relationships  

**Performance:**
- Test RMSE: 46.45 g  
- Full RMSE: 39.08 g  

---

### 3️⃣ Logarithmic Regression
- Applied log transformation to target variable  
- RMSE:
  - Test: 106.28 g  
  - Full Dataset: 118.23 g  

---

## 🏆 Final Model Selection
The **Interaction Regression Model** performed best with the lowest RMSE.

✔ ~36% improvement over linear regression  
✔ ~56% improvement over logarithmic model  

---

## 📌 Key Insights
- Fish weight is strongly influenced by **Length, Height, and Width**
- Weight follows a **multiplicative (volume-based) relationship**
- Interaction terms significantly improve prediction accuracy
- Multicollinearity must be handled carefully in regression models

---

## 🔮 Prediction Example
For a Perch fish:
- Length3 = 41.9 cm  
- Height = 12.8 cm  
- Width = 6.9 cm  

👉 Predicted Weight: **~871 g**

---

## ⚠️ Limitations
- Small dataset (155 samples after cleaning)  
- Imbalanced species distribution  
- Results may vary with different train-test splits  

---

## 🚀 Future Improvements
- Polynomial Regression  
- Ridge / Lasso Regression  
- Gradient Boosting Models  
- Larger and more balanced dataset  

---

## ▶️ How to Run
1. Install required libraries:
   ```bash
   pip install pandas numpy scikit-learn matplotlib
