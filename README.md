# 🏠 House Price Prediction — Advanced Regression

> Predicting residential property prices using advanced feature engineering and ensemble regression models.

![Python](https://img.shields.io/badge/Python-3.9-blue) ![XGBoost](https://img.shields.io/badge/GradientBoosting-Ensemble-orange) ![R²](https://img.shields.io/badge/R²-0.92-brightgreen) ![Status](https://img.shields.io/badge/Status-Complete-brightgreen)

---

## 🎯 Problem Statement

Predict the final sale price of residential homes in Ames, Iowa based on 79 explanatory variables describing every aspect of the property. This is a classic regression challenge requiring deep feature engineering and model selection.

---

## 📊 Results

| Model | RMSE | R² Score |
|-------|------|----------|
| Ridge Regression | 0.1312 | 0.884 |
| Lasso Regression | 0.1287 | 0.888 |
| ElasticNet | 0.1290 | 0.887 |
| **Gradient Boosting** | **0.1143** | **0.921** |

**Prediction accuracy:** ~±$12,000 on median homes (~7% error rate)

---

## 🔧 Feature Engineering Highlights

| Feature | Description | Impact |
|---------|-------------|--------|
| `TotalSF` | Sum of all floor areas + basement | Top predictor |
| `TotalBath` | Weighted bathroom count | Strong predictor |
| `HouseAge` | Years since construction | Negative correlation |
| `OverallScore` | Quality × Condition composite | Non-linear effect |
| `IsRemodeled` | Binary remodel flag | +8-15% price premium |

---

## 🔍 Key Findings

- **Overall Quality** is the single strongest predictor — each quality grade adds ~12% to price
- **Log-transforming SalePrice** reduced skew from 1.88 → 0.12, significantly improving model performance
- **Engineered TotalSF** outperforms individual floor measurements as a price predictor
- **Neighborhood** captures significant location-based variance unexplained by physical features
- **78 skewed features** were log-transformed for better linear model performance

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| `pandas`, `numpy` | Data wrangling, feature engineering |
| `scipy` | Statistical tests, skewness detection |
| `scikit-learn` | Ridge, Lasso, ElasticNet, GBM |
| `matplotlib`, `seaborn` | Visualizations |

---

## 📁 Project Structure

```
house-price-prediction/
├── house_price_prediction.ipynb  # Main notebook
├── price_distribution.png        # Target variable analysis
├── model_results.png             # Evaluation plots
├── feature_importance.png        # Top price drivers
└── README.md
```

---

## 🚀 How to Run

```bash
git clone https://github.com/yourusername/house-price-prediction.git
cd house-price-prediction
pip install pandas numpy scikit-learn scipy matplotlib seaborn jupyter

# Download dataset from:
# https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques
# Place train.csv and test.csv in project root

jupyter notebook house_price_prediction.ipynb
```

---

## 📬 Contact

Built by [Your Name] | [LinkedIn](https://linkedin.com) | [GitHub](https://github.com)
