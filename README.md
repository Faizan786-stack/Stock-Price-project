# Stock-Price-project

# S&P 500 Stock Market Predictor

This project uses machine learning to forecast the next-day price movement of the S&P 500 index (^GSPC), aiming to predict whether the closing price will be higher or lower than the current day.

## Features

* Data Source: Historical S&P 500 data is fetched directly using the `yfinance` library.
* Modeling: Employs a RandomForestClassifier from `scikit-learn` for binary classification (predicting 1 for 'price up' or 0 for 'price down').
* Feature Engineering: Calculates various historical price ratios and trend features to enhance model accuracy.
* Evaluation: Includes a robust, custom backtesting function to simulate real-world trading performance across the entire historical dataset.

## Technology Stack

* Python
* pandas
* yfinance
* scikit-learn (`RandomForestClassifier`, `precision_score`)

## 🎯 Key Achievements

### 1. Robust Predictive Model
* Developed: A Random Forest Classifier trained to predict whether the S&P 500's closing price will rise (1) or fall (0) the following day.
* Trained On: Custom, time-series-aware features derived from historical stock data to capture market trends and volatility.

### 2. High-Fidelity Backtesting
* Simulated: Created a custom, walk-forward backtesting framework to evaluate the model's performance realistically on historical data, preventing look-ahead bias.
* Result: Achieved a backtested Precision Score of approximately 57.6% over the entire historical dataset, confirming the model's ability to predict a positive day's movement with better accuracy than random chance.

### 3. End-to-End Workflow
* Established: A complete workflow from fetching live historical data (using `yfinance`) to feature engineering, model training, prediction, and performance evaluation.

## Results

The model achieved a backtested precision score of approximately 57.6% over the historical data, demonstrating predictive power slightly better than random chance.
