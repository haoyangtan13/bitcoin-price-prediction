# Bitcoin Price Prediction

Machine learning project predicting Bitcoin prices from historical market indicators, built for the WIA1007 (Data Science) course at Universiti Malaya.

## Overview

This project uses a **Random Forest Regressor** to forecast Bitcoin prices based on trading volume, moving averages, momentum indicators, and other technical features. It walks through the full data science pipeline: data cleaning, exploratory data analysis, feature engineering, model training, and evaluation.

## Repository Structure

```
.
├── notebooks/
│   └── bitcoin_price_prediction.ipynb   # Main analysis and modeling notebook (Colab)
├── data/
│   ├── uncleaned_btc_data.csv           # Raw dataset (sourced from Kaggle)
│   └── cleaned_btc_data.csv             # Cleaned/preprocessed dataset
├── reports/
│   ├── WIA1007_Assignment_Report.docx   # Full written report
│   └── Bitcoin_Price_Prediction.pdf     # Project summary poster
└── README.md
```

## Dataset

The dataset includes daily Bitcoin market data with the following features:

- **Price data:** Open, High, Low, Close (Price), Volume
- **Technical indicators:** Moving Averages (MA10, MA50, MA200), RSI, Momentum (MOM_S), Volatility (VOL_T), T_OSC
- **Derived metrics:** BPI, daily percentage change

Data cleaning steps included handling missing values and outliers (via IQR), fixing inconsistent date formats, converting data types, and removing irrelevant/duplicate columns.

## Methodology

1. **Data Preprocessing** — cleaning, type conversion, outlier detection
2. **Exploratory Data Analysis (EDA)** — trend analysis, volatility patterns, correlation between indicators and price movement
3. **Model Training** — Random Forest Regressor with feature/target separation, train-test split, and hyperparameter tuning
4. **Evaluation** — MAE, MSE, RMSE, R² Score, and cross-validation for robustness

## Key Insights

- Moving averages (MA10, MA50, MA200) and trading volume help identify Bitcoin's price trends.
- Bitcoin's volatility is driven largely by low market liquidity and speculative trading.
- Random Forest's ensemble approach provided robust performance on this noisy, non-linear financial time series.

## Tech Stack

- Python (pandas, numpy)
- scikit-learn (Random Forest Regressor)
- matplotlib (visualization)
- Google Colab

## Author

Tan Hao Yang ([@hytan19](https://github.com/hytan19))
