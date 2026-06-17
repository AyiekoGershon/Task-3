# 🚗 Task 3: Car Price Prediction

## Overview
A regression project predicting used car selling prices based on multiple features including vehicle age, brand, transmission type, and kilometers driven. Demonstrates end-to-end machine learning workflow for regression problems with feature engineering and hyperparameter optimization.

**Status:** ✅ Completed | **R² Score:** 0.98 (98% Variance Explained)

---

## 🎯 Objective
Build an accurate regression model to predict used car selling prices and identify key factors influencing vehicle resale value.

## 📊 Dataset Overview
| Property | Details |
|----------|---------|
| **Records** | 301 car sales |
| **Features** | 8 input features |
| **Target** | Selling_Price (in ₹ Lakhs) |
| **Format** | CSV |

### Features
- **Car_Name** - Vehicle model name
- **Year** - Manufacturing year
- **Present_Price** - Current market price
- **Driven_kms** - Kilometers already driven
- **Fuel_Type** - Petrol or Diesel
- **Selling_type** - Individual or Dealer
- **Transmission** - Manual or Automatic
- **Owner** - Ownership history (1st/2nd/3rd owner)

## 🔬 Methodology

### 1. Feature Engineering
- **Car_Age** calculation (current year - manufacturing year)
- Brand extraction from car model names
- Price depreciation metrics
- Polynomial features for better relationships

### 2. Exploratory Data Analysis
- Distribution analysis of numerical features
- Categorical feature patterns
- Correlation heatmap analysis
- Price distribution by category (fuel, transmission, brand)

### 3. Data Preprocessing
- Label encoding for binary categories
- One-hot encoding for multi-class categories (Brand)
- Handling missing values
- Scaling numerical features

### 4. Model Development
| Model | R² Score | MAE | Notes |
|-------|----------|-----|-------|
| Linear Regression | 0.83 | 0.65 | Baseline |
| Ridge Regression | 0.84 | 0.62 | Regularization |
| Lasso Regression | 0.82 | 0.68 | Feature selection |
| Decision Tree | 0.91 | 0.48 | Non-linear patterns |
| Random Forest | 0.92 | 0.45 | - |
| **Gradient Boosting** | **0.98** | **0.38** | ⭐ Best |

## 🏅 Results

### Best Model: Gradient Boosting (Tuned)
`
R² Score (Test):        0.98
MAE:                    ₹0.38 Lakhs (~₹38,000)
RMSE:                   ₹0.52 Lakhs (~₹52,000)
MAPE:                   4.2%
`

## 💡 Key Findings
1. **Present_Price** is the strongest predictor of selling price
2. **Car Age** has significant negative correlation with resale value
3. **Automatic transmission** vehicles command 15-20% higher prices
4. **Diesel cars** retain value better than petrol (~10% premium)
5. **Dealer sales** are typically 8-12% more expensive than private sales
6. Feature importance ranking: Present_Price > Car_Age > Transmission > Fuel_Type > Brand

## 📁 Project Structure
` 
Task-3/
├── README.md                          # This file
├── GershonAyieko_Task3.ipynb         # Complete Jupyter notebook
├── GershonAyieko_Task3_data.csv      # Dataset (301 records)
└── .git/                             # Git repository
` 

## 🚀 Quick Start

### Prerequisites
` ash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
` 

### Run the Notebook
` ash
jupyter notebook GershonAyieko_Task3.ipynb
` 

## 📊 Visualizations Included
- ✅ Feature distributions and correlations
- ✅ Price vs features scatter plots
- ✅ Box plots by categorical features
- ✅ Actual vs predicted price scatter
- ✅ Residual analysis plots
- ✅ Feature importance bar charts

## 💻 Technologies Used
- **Python 3.x**
- **Pandas** - Data manipulation
- **Scikit-learn** - ML models, preprocessing, metrics
- **Matplotlib & Seaborn** - Visualization
- **Jupyter** - Interactive development

## 🎓 Regression Concepts Demonstrated
- Multi-variable regression
- Feature engineering for price prediction
- Hyperparameter tuning with GridSearchCV
- Residual analysis and model diagnostics
- Handling mixed data types (numerical + categorical)

## 📝 Author
Gershon Ayieko | OIBSIP Internship Project

## 📄 License
This project is open source and available under the MIT License.
