# 📈 Pairs Trading Strategy — Statistical Arbitrage
> A market-neutral quantitative trading strategy using cointegration analysis on Indian equities.

---

## 🧠 Overview

This project implements a **Pairs Trading** strategy based on **statistical arbitrage** using the Engle-Granger cointegration framework.

The strategy exploits the **mean-reverting relationship** between two cointegrated stocks — **Reliance Industries (RELIANCE.NS)** and **ONGC (ONGC.NS)** — both operating in the Indian energy sector.

When the spread between the two stocks deviates significantly from its historical mean (measured by z-score), we enter a position betting on reversion. Since we are always long one stock and short the other, the strategy is **hedged against broad market movements**.

---

## 🔬 Methodology

### Step 1 — Stationarity Testing (ADF Test)
- Applied the **Augmented Dickey-Fuller (ADF) test** to confirm that individual price series are non-stationary (as expected for stock prices).

### Step 2 — Cointegration Testing (Engle-Granger)
- Used the **Engle-Granger two-step method**:
  1. OLS regression of RELIANCE on ONGC → estimate **hedge ratio β**
  2. ADF test on residuals (the spread) → confirm stationarity of spread
- Confirmed cointegration with p-value < 0.05 ✅

### Step 3 — Signal Generation (Z-Score)
- Computed **rolling z-score** of the spread (60-day window)
- Trading rules:
  - `z > +2` → Short RELIANCE, Long ONGC
  - `z < -2` → Long RELIANCE, Short ONGC
  - `|z| < 0.5` → Exit position

### Step 4 — Backtesting & Performance Evaluation
- Simulated trades on 2018–2024 historical data
- Computed key metrics: Sharpe Ratio, Max Drawdown, Cumulative PnL, Win Rate

---

## 📊 Results

| Metric | Value |
|--------|-------|
| Sharpe Ratio | 0.132 |
| Cumulative PnL | ₹107.58 |
| Max Drawdown | -₹481.49 |
| Win Rate | 51.08% |
| Total Trades | 31 |

> 📌 Results vary with market conditions. Run the notebook to reproduce.

---

## 📁 Repository Structure

```
pairs-trading-strategy/
├── pairs_trading.ipynb   # Main Jupyter notebook (full analysis)
├── README.md             # Project documentation
└── requirements.txt      # Python dependencies
```

---

## 🚀 How to Run

### Option 1 — Google Colab (Recommended)
1. Open [Google Colab](https://colab.research.google.com)
2. Upload `pairs_trading.ipynb`
3. Run all cells (`Runtime → Run All`)

### Option 2 — Local Setup
```bash
git clone https://github.com/Nithyadodda07/pairs-trading-strategy
cd pairs-trading-strategy
pip install -r requirements.txt
jupyter notebook pairs_trading.ipynb
```

---

## 📦 Requirements

```
yfinance
pandas
numpy
matplotlib
statsmodels
```

---

## 📚 Key Concepts

| Concept | Description |
|---------|-------------|
| **Cointegration** | Two non-stationary series share a long-run equilibrium |
| **Hedge Ratio (β)** | Estimated via OLS regression — balances the pair |
| **Spread** | `RELIANCE − β × ONGC` — mean-reverting series |
| **Z-Score** | Normalised spread — measures deviation in standard deviations |
| **Market Neutral** | Long one stock, short the other — hedged against market direction |
| **Sharpe Ratio** | Risk-adjusted return: `mean_return / std_return × √252` |
| **Max Drawdown** | Largest peak-to-trough loss — measures downside risk |

---

## 🔭 Future Work

- Test additional pairs: HDFCBANK & ICICIBANK, TCS & INFOSYS
- Implement **Kalman Filter** for dynamic hedge ratio estimation
- Add **transaction cost modelling** for realistic PnL
- Walk-forward optimisation of z-score parameters

---

## 📌 References

- Engle, R.F. & Granger, C.W.J. (1987). *Co-integration and Error Correction*
- Gatev, E., Goetzmann, W., Rouwenhorst, K. (2006). *Pairs Trading: Performance of a Relative Value Arbitrage Rule*
- Data source: [Yahoo Finance](https://finance.yahoo.com/) via `yfinance`
