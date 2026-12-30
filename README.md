# Nifty500 ML Stock Prediction

Machine Learning pipeline to classify short-term stock direction across the Nifty500 universe using supervised learning models and walk-forward validation.

## Models Used
- Decision Tree
- Random Forest
- XGBoost

## Validation Framework
- Time-series Walk-Forward Validation
- Fold-by-fold out-of-sample testing
- ROC AUC comparison

## Core Features
The models learned predictive importance from:

- Volatility (20D)
- Volume
- Return windows (1D / 5D)
- Range %
- Moving Averages (SMA / EMA)
- MACD
- RSI

## Key Focus
Rather than maximizing in-sample accuracy, this project emphasizes:

- Robust out-of-sample performance
- Signal ranking quality
- Regime stability
- Reduced look-ahead bias

## Example Outputs
- Feature Importance Analysis
- Decision Tree Structure
- Fold-by-Fold ROC AUC
- Prediction Probability Distribution
- Walk-Forward Stability

## Tools Used
Python, Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib

## How to Run
1. Install the packages: `pip install -r requirements.txt`.
2. Download the list of Nifty 500 stocks (`ind_nifty500list.csv`) from the [NSE website](https://www.nseindia.com/static/products-services/indices-nifty500-index) and save it next to the notebook. The notebook adds the `.NS` ending that Yahoo Finance needs.
3. Open the notebook and run the cells in order. Prices are downloaded from Yahoo Finance.

The results will differ slightly from those shown here, because NSE updates the list and new prices are added every day. The full run covers about 500 stocks and takes a long time.

## Repository Contents
- `nifty500_ml_stock_prediction.ipynb`: data download, feature engineering, model training and walk-forward validation
- `requirements.txt`: Python packages used

## Author
Navon Isaac Shapurkar
