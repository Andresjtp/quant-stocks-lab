# Quant Stocks Lab

A self-contained prototype of the quantitative research workflow used inside hedge funds and systematic trading desks. Every notebook mirrors a real stage of the quant pipeline — from raw data ingestion, through signal research, all the way to strategy evaluation — compressed into a format anyone with a Python environment can run locally.

---

## What this is

Quant analysts at funds like Two Sigma, Renaissance, or Citadel follow a repeatable research loop:

1. **Collect** clean market data
2. **Engineer** predictive features (signals)
3. **Backtest** trading strategies on historical data
4. **Evaluate** risk-adjusted performance before ever risking real capital

This repository walks through exactly that loop — on three real assets (AAPL, MSFT, SPY), over a decade of price history (2015–2026), with real metrics that practitioners actually use.

---

## Repository Structure

```
quant-stocks-lab/
├── notebooks/
│   ├── 00_download_data.ipynb          # Data acquisition pipeline
│   ├── 01_feature_engineering.ipynb    # Signal construction
│   ├── 02_backtesting.ipynb            # Single-asset strategy backtesting
│   └── 03_portfolio_backtesting.ipynb  # Multi-asset portfolio layer (in progress)
├── data/
│   ├── stock_long.csv                  # Raw cleaned OHLCV data (long format)
│   └── stocks_features.csv            # Engineered feature dataset
├── outputs/
│   └── *.png                          # All generated charts
└── Steps/
    ├── 00_download_data_summary.md
    ├── 01_feature_engineering_summary.md
    └── 02_backtesting_summary.md
```

---

## The Pipeline

### Step 0 — Data Acquisition (`00_download_data.ipynb`)

**The quant analogy:** Data engineering. At a fund, the quant team relies on data vendors (Bloomberg, Refinitiv, Quandl). Here, Yahoo Finance via `yfinance` serves that role.

What we built:
- Downloaded 11 years of daily OHLCV (Open, High, Low, Close, Volume) data for **AAPL**, **MSFT**, and **SPY** (the S&P 500 ETF used as a market benchmark)
- Reshaped the raw multi-index data from wide format into **long format** — one row per ticker per day — the standard structure for analytical and ML pipelines
- Used **Adjusted Close** prices throughout, which account for stock splits and dividends. This is non-negotiable for accurate historical analysis
- Computed **daily returns** (`Return_1d`) and **20-day rolling volatility** (`Volatility_20d`)
- Produced 12 diagnostic charts (price, volume, return distributions, rolling volatility) and persisted everything to CSV

**Output:** 8,391 rows × 11 columns, zero missing values.

---

### Step 1 — Feature Engineering (`01_feature_engineering.ipynb`)

**The quant analogy:** Alpha research. This is where quant analysts spend most of their time — constructing features that might have predictive power over future returns. Each feature here corresponds to a category of signal real funds use.

Features built:

| Feature | Window | Signal Category | What It Captures |
|---|---|---|---|
| `MA_10`, `MA_20`, `MA_50` | 10 / 20 / 50 days | Trend | Short, medium, and long-term price direction |
| `MOM_5`, `MOM_10` | 5 / 10 days | Momentum | Speed and direction of recent price movement |
| `Vol_20` | 20 days | Risk | Recent return volatility (realized risk) |
| `RSI_14` | 14 days | Mean reversion | Overbought (>70) / oversold (<30) conditions |
| `Volume_Ratio` | 20-day avg | Microstructure | Unusual trading activity relative to baseline |
| `Price_MA10_Diff`, `Price_MA20_Diff`, `Price_MA50_Diff` | — | Trend deviation | How stretched the price is from its moving averages |

Each feature was computed **per ticker** independently to avoid data leakage between assets. Rows with NaN values from rolling window warm-up periods were dropped, leaving **8,244 clean rows**.

Visualizations produced: AAPL price overlaid with MA_20 and MA_50, and AAPL RSI with overbought/oversold threshold bands.

---

### Step 2 — Backtesting (`02_backtesting.ipynb`)

**The quant analogy:** Strategy simulation. Before deploying capital, every strategy is tested on historical data to understand its behavior. The key discipline here is **avoiding lookahead bias** — never letting the model use information it couldn't have had at the time a trade would be made.

Two strategies were implemented and compared on SPY:

#### Strategy 1: MA Crossover (Trend-Following)
- **Rule:** Go long (buy) when the 20-day MA is above the 50-day MA. Otherwise, stay flat (no position).
- **Logic:** When short-term momentum exceeds long-term momentum, the stock is in an uptrend.
- **Bias prevention:** All signals are shifted by one day (`Signal.shift(1)`) — you can only trade on yesterday's signal, not today's.

#### Strategy 2: RSI Mean Reversion
- **Rule:** Enter long when RSI < 30 (oversold). Exit when RSI > 50 (momentum recovered). Hold between signals using forward-fill.
- **Logic:** Extreme selloffs tend to be temporary. Buy the dip, ride the recovery.

**Results on SPY (2015–2026):**

| Metric | MA Crossover | RSI Mean Reversion |
|---|---|---|
| Cumulative Return | **138%** | 43% |
| Annual Return | **8.3%** | 3.3% |
| Annual Volatility | 11.3% | **7.9%** |
| Sharpe Ratio | **0.73** | 0.42 |
| Max Drawdown | -28.9% | **-12.3%** |

**Interpretation:** The MA crossover strategy earns more but takes more risk. The RSI strategy is safer (lower drawdown, lower volatility) but spends too much time in cash on a trending asset like SPY, resulting in far weaker total returns. Neither strategy beats a simple buy-and-hold in Sharpe terms — which is a realistic and honest result, and exactly the kind of finding a quant desk would use to iterate further.

Performance was visualized as equity curves — the growth of $1 invested over time — the standard tool for evaluating strategy behavior across market regimes.

---

### Step 3 — Portfolio Backtesting (`03_portfolio_backtesting.ipynb`)

**The quant analogy:** Portfolio construction. Running strategies on individual assets in isolation ignores correlations between them. At a fund, the portfolio manager combines multiple signals and assets to build a diversified book that manages risk at the portfolio level.

This notebook extends the backtesting framework to the multi-asset case (AAPL, MSFT, SPY simultaneously). Currently in progress.

---

## Key Quant Concepts Demonstrated

**Data integrity**
- Adjusted Close prices for split/dividend-adjusted history
- Long-format data structure for clean analytical operations
- Rolling window warm-up period handling

**Signal construction**
- Trend signals (moving averages, price-MA deviations)
- Momentum signals (rate of change)
- Mean reversion signals (RSI)
- Risk signals (rolling volatility)
- Microstructure signals (volume ratio)

**Backtesting discipline**
- Lookahead bias prevention via signal shifting
- Forward-filling to model position holding
- Compounded returns with `.cumprod()`

**Performance measurement**
- Cumulative and annualized returns
- Annualized volatility (daily std × √252)
- Sharpe Ratio — the industry standard risk-adjusted return metric
- Maximum Drawdown — peak-to-trough loss, the key measure of downside risk
- Equity curve visualization

---

## Stack

| Tool | Role |
|---|---|
| `yfinance` | Market data source |
| `pandas` | Data manipulation and feature construction |
| `numpy` | Numerical operations |
| `matplotlib` | Charting and visualization |
| Jupyter | Interactive research environment |

---

## How to Run

```bash
# Clone the repo
git clone <repo-url>
cd quant-stocks-lab

# Install dependencies
pip install pandas numpy matplotlib yfinance jupyter

# Launch notebooks
jupyter notebook
```

Run the notebooks in order: `00 → 01 → 02 → 03`. Each notebook reads the output of the previous one.

---

## What a Real Fund Would Add Next

This prototype intentionally keeps things simple to stay readable. A production quant stack would extend this with:

- **Transaction costs** — slippage, commissions, and market impact modeled into returns
- **Position sizing** — Kelly criterion, volatility targeting, risk parity
- **Walk-forward validation** — rolling out-of-sample testing to avoid overfitting
- **Factor models** — multi-factor regression to decompose alpha from beta
- **ML-based signals** — gradient boosted trees or LSTMs trained on the engineered features
- **Live execution** — connecting signals to a brokerage API (Interactive Brokers, Alpaca)

The goal of this repo is not to beat the market. It's to understand the workflow that makes that attempt rigorous.
