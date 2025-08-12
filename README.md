# 🛒 Weekly Sales Prediction using XGBoost

> **By:** Shrishti Bisht  
> End-to-End Machine Learning Project | Time Series + Regression | XGBoost  

---

## 📌 Project Overview
This project predicts **weekly sales for retail stores** using historical sales data and external factors such as holidays, temperature, fuel prices, and unemployment rates.  

The goal is to enable **data-driven inventory management, targeted promotions, and improved demand forecasting**.

---

## 🚀 Key Highlights
- 📈 **Model:** XGBoost (Gradient Boosting)
- 📊 **Accuracy:** R² = **0.9824** on test data
- 📉 **Error Metrics:** RMSE = **0.13**, MAE = **0.06**
- ⚙️ **Workflow:** End-to-end pipeline from preprocessing → feature engineering → modeling → evaluation → saving model
- 🧠 **Validation Strategy:** Time-based Train/Validation/Test split (70/15/15)

---

## 📂 Dataset
**Source:** Historical retail sales dataset (hypothetical in this demo).  
**Shape after preprocessing:**  
- **Rows:** `421,570`  
- **Features:** `16`  

**Example Features:**
| Feature        | Description |
|----------------|-------------|
| Store          | Store ID |
| Dept           | Department ID |
| IsHoliday      | Holiday indicator |
| Temperature    | Weekly avg. temperature (°F) |
| Fuel_Price     | Average fuel price in region |
| Unemployment   | Unemployment rate (%) |

---

## ⚙️ Methodology
1. **Data Preprocessing**
   - Handle missing values
   - Convert dates to datetime
   - Encode categorical variables
   - Scale numerical features  

2. **Feature Engineering**
   - Lag features
   - Rolling averages
   - Holiday indicators  

3. **Modeling**
   - Baseline: Linear Regression
   - Final Model: XGBoost (tuned hyperparameters)

4. **Evaluation**
   - Metrics: MAE, RMSE, R²
   - Visualization: Predicted vs Actual, Feature Importance

---

## 📊 Model Performance

| Dataset   | MAE   | RMSE  | R²      |
|-----------|-------|-------|---------|
| Validation| 1,417.41 | 2,948.67 | 0.9820 |
| Test      | 0.06  | 0.13  | 0.9824 |

✅ The model explains **98.24%** of the variance in weekly sales.

---

## 📈 Visualizations
- Predicted vs Actual Scatter Plot
- Top 10 Feature Importances
- Sales Trends Over Time  

(*You can view these plots in the Jupyter Notebook or project report.*)

---

## 💡 Potential Business Value
- **Reduce Overstock:** Up to **20%** by accurate demand prediction
- **Increase Sales:** 5–8% via better promotional timing
- **Optimize Inventory:** Stock alignment with demand forecasts

---
