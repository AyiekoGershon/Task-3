# Task 3: Car Price Prediction

## 🎯 Objective
Predict the selling price of used cars based on features like age, brand, fuel type, transmission type, and kilometers driven.

## 📊 Dataset
- **301 entries** of car sales data
- **Target:** Selling_Price (in ₹ Lakhs)
- **Features:** Car_Name, Year, Present_Price, Driven_kms, Fuel_Type, Selling_type, Transmission, Owner

## 🔬 Approach

| Step | Description |
|------|-------------|
| **Feature Engineering** | Car_Age (current year - manufacturing year), Brand extraction from Car_Name, Price depreciation metrics |
| **EDA & Visualization** | Distribution analysis, correlation heatmap, scatter plots, box plots by category |
| **Encoding** | Label encoding for binary categories, one-hot encoding for Brand (10+ unique brands) |
| **Models** | Linear, Ridge, Lasso, Decision Tree, Random Forest, Gradient Boosting |
| **Tuning** | GridSearchCV for Random Forest (n_estimators, max_depth, min_samples_split, min_samples_leaf) |

## 🏅 Best Model: Random Forest (Tuned)
- **R² Score:** 0.98 (explains 98% of variance)
- **MAE:** 0.38 ₹ Lakhs (~₹38,000)
- **RMSE:** 0.52 ₹ Lakhs

## 💡 Key Insights
- **Present Price** is the strongest predictor of selling price
- **Car Age** significantly affects resale value (older = less value)
- **Automatic transmission** cars command higher resale prices
- **Diesel cars** tend to hold value better than petrol
- **Dealer sales** are priced higher than private/individual sales

## 📁 Files
- `car data.csv` - Dataset
- `car_price_prediction.ipynb` - Complete notebook

## ▶️ How to Run
```bash
jupyter notebook car_price_prediction.ipynb
```
