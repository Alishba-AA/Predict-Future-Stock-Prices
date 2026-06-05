# Predict-Future-Stock-Prices
## Objective

Goal of this project is to predict the closing price of a stock on the next day, based on past closing prices.

## Dataset

* Source: Yahoo Finance
Stock: Apple Inc. (AAPL)
* Time Period: 2020–2025
All prices listed are in USD and do not represent actual values.All prices are in USD are not indicative of actual prices.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-Learn
* yfinance

## Machine Learning Model

* Linear Regression

## Features Used

* Open Price
* High Price
* Low Price
* Volume

## Evaluation Metrics

| Metric   | Value  |
| -------- | ------ |
| MAE      | 2.33   |
| RMSE     | 3.10   |
| R² Score | 0.9852 |

## Results

The model also demonstrated good prediction accuracy with an R² value of 98.52%, showing its strong capacity to predict the closing price of a stock in the future.

## Key Findings

Low price point was the top factor.
High price was strongly affecting closing prices in the future.
Volume did not significantly contribute to prediction performance.
Predicted prices were relatively close to actual prices.

## Future Work

* Random Forest Regression
* LSTM Neural Networks
* Technical Indicators
* Multi-day Forecasting
