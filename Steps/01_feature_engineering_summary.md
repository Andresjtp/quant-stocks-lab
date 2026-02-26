# 01 - Feature Engineering Summary

## Purpose
Transform raw stock price data into meaningful features that an ML model can use to learn trading patterns.

## Data Loaded
- Source: `data/stock_long.csv` (output from notebook 00)
- 8,391 rows across 3 tickers: AAPL, MSFT, SPY
- Date range: 2015 onward

## Features Created

### Moving Averages (MA_10, MA_20, MA_50)
- Rolling average of the price over 10, 20, and 50 day windows
- Smooth out daily noise to reveal short, medium, and long-term trends

### Momentum (MOM_5, MOM_10)
- Percentage price change compared to 5 and 10 days ago
- Measures the speed and direction of price movement

### Volatility (Vol_20)
- 20-day rolling standard deviation of daily returns
- Measures how much the stock's returns have been fluctuating (risk)

### RSI (RSI_14)
- Relative Strength Index over a 14-day window
- Ratio of recent gains vs losses scaled to 0-100
- Above 70 = overbought, below 30 = oversold

### Volume Ratio (Volume_Ratio)
- Today's volume divided by the 20-day average volume
- Values above 1 = higher than normal activity, below 1 = quieter than normal

### Price-MA Deviation (Price_MA10_Diff, Price_MA20_Diff, Price_MA50_Diff)
- Percentage distance between current price and each moving average
- Positive = price above trend, negative = price below trend

## Cleanup
- Dropped rows with NaN values in any feature column (warm-up periods from rolling windows)
- 8,391 rows reduced to 8,244 (lost ~49 rows per ticker, mainly due to the 50-day MA window)

## Visualization
- Plotted AAPL price with MA_20 and MA_50 overlaid
- Plotted AAPL RSI with overbought (70) and oversold (30) threshold lines
