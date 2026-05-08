# 📈 Stock Price Prediction — Apple Inc. (AAPL)

## Project Overview
End-to-end stock price analysis and prediction on Apple Inc. (AAPL)
using real financial data fetched via yfinance library.
Covers data collection, EDA, feature engineering, and ML model development
to forecast next-day closing prices.

---

## Dataset Details
- Source: Yahoo Finance via yfinance Python library
- Company: Apple Inc. — Ticker: AAPL
- Period: January 2019 to January 2023
- Total Trading Days: 1,058
- Features: Open, High, Low, Close, Volume
- Missing Values: None

---

## Key Insights

### Price Growth
- Lowest Price (2019–2023): $33.77
- Highest Price (2019–2023): $196.07
- 6x growth in just 5 years!

### Daily Returns
- Average Daily Return: +0.150%
- Max Single Day Gain: +11.98%
- Max Single Day Loss: -12.86% (COVID crash visible)

### Moving Averages
- 50-day MA used as short-term trend indicator
- 200-day MA used as long-term trend indicator

---

## ML Models & Results

| Model | MAE | RMSE | R² Score |
|-------|-----|------|----------|
| Linear Regression ✅ | $1.60 | $2.12 | 97.09% |
| Random Forest | $7.99 | $10.88 | 23.07% |

**Best Model: Linear Regression with 97.09% R² Score**

---

## Visualizations Created
- Stock Price Chart (2019–2023)
- 50-day & 200-day Moving Averages
- Daily Returns Analysis
- Trading Volume Chart
- Feature Correlation Heatmap
- Actual vs Predicted Price Graph

---

## Technologies Used
- Python 3
- Pandas & NumPy
- yfinance
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook

---

## Project Files
- stock_price_prediction.ipynb — Main Jupyter Notebook
- stock_price.png
- moving_averages.png
- daily_returns.png
- volume.png
- correlation.png
- prediction.png

---

*Built with Python | Real-World Finance Domain Project | Portfolio Ready*
