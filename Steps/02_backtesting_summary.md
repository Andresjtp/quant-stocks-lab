# Notebook 02 — Backtesting Summary

## Goal
Apply trading strategies to historical stock data and measure their performance using realistic simulation techniques.

---

## Cell 1 — Setup & Data Loading
- Imported core libraries: `pandas`, `numpy`, `matplotlib`, and `pathlib`
- Configured pandas to display up to 50 columns
- Built OS-agnostic paths to the `data/` and `outputs/` directories
- Loaded `stocks_features.csv` (the engineered dataset from notebook 01) into a DataFrame
- Sorted the data by `Ticker` then `Date` to ensure correct chronological order per stock

---

## Cell 2 — MA Crossover Strategy
Defined a function `ma_crossover_strategy(data)` implementing a **Moving Average Crossover** strategy:
- Defaults every day to `Signal = 0` (flat / out of market)
- Sets `Signal = 1` (long) on any day where `MA_20 > MA_50`
- The logic: when the short-term average is above the long-term average, the stock is in an uptrend

---

## Cell 3 — Applying the Strategy to SPY
- Isolated SPY (S&P 500 ETF) from the full dataset
- Applied `ma_crossover_strategy` to generate daily signals
- Calculated `Strategy_Return` by multiplying the **previous day's** signal by the current day's return
- The one-day shift (`Signal.shift(1)`) is critical — it prevents lookahead bias by ensuring you only act on signals after they're known

---

## Cell 4 — Performance Metrics Function
Defined a function `performance_metrics(returns)` that computes five standard quant metrics:

| Metric | Description |
|---|---|
| Cumulative Return | Total compounded return over the full period |
| Annual Return | Cumulative return scaled to a one-year equivalent (using 252 trading days) |
| Annual Volatility | Daily return std dev scaled to annual (multiplied by √252) |
| Sharpe Ratio | Annual return divided by annual volatility — return per unit of risk |
| Max Drawdown | Largest peak-to-trough decline in the equity curve |

**SPY MA Crossover Results:**
- Cumulative Return: **138%**
- Annual Return: **8.3%**
- Annual Volatility: **11.3%**
- Sharpe Ratio: **0.73**
- Max Drawdown: **-28.9%**

---

## Cell 5 — Equity Curve Plot (MA Crossover)
- Built the equity curve as a column (`(1 + Strategy_Return).cumprod()`)
- Plotted the growth of $1 invested over time using matplotlib
- Visualizes the full journey of the strategy — growth phases, stalls, and drawdown periods

---

## Cell 6 — RSI Mean Reversion Strategy
Defined a second strategy `rsi_mean_reversion(data)` based on the **RSI (Relative Strength Index)**:
- Enters long (`Signal = 1`) when `RSI_14 < 30` — stock is oversold, expected to bounce
- Exits (`Signal = 0`) when `RSI_14 > 50` — momentum has recovered
- Used `.ffill()` (forward fill) to hold the position between entry and exit signals, making the strategy behave realistically

---

## Cell 7 — Applying RSI Strategy & Comparing Metrics
Applied the RSI strategy to SPY and measured performance:

| Metric | MA Crossover | RSI Mean Reversion |
|---|---|---|
| Cumulative Return | 138% | 43% |
| Annual Return | 8.3% | 3.3% |
| Annual Volatility | 11.3% | 7.9% |
| Sharpe Ratio | 0.73 | 0.42 |
| Max Drawdown | -28.9% | -12.3% |

**Key takeaway:** The RSI strategy is safer (lower volatility and drawdown) but spends too much time in cash waiting for extreme conditions that rarely occur on SPY, resulting in much weaker returns and a lower Sharpe ratio.

---

## Cell 8 — Side-by-Side Equity Curve Comparison
- Built equity curves for both strategies
- Plotted them on the **same chart** for direct visual comparison
- The chart makes the risk/return trade-off between the two strategies immediately visible — the MA crossover grows faster, the RSI strategy stays flatter but with shallower dips

---

## Key Concepts Practiced
- **Signal generation** from technical indicators (MA crossover, RSI thresholds)
- **Lookahead bias prevention** via `Signal.shift(1)`
- **Forward filling** signals to hold positions between entry and exit
- **Compounding returns** with `.cumprod()`
- **Annualizing** return and volatility using 252 trading days
- **Sharpe Ratio** as a risk-adjusted performance measure
- **Max Drawdown** as a measure of downside risk
- **Equity curve visualization** for strategy comparison
