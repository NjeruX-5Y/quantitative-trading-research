\# Quantitative Trading Research



An educational portfolio for developing and evaluating systematic trading ideas with Python. The first project studies a time-series momentum strategy using SPY.



\## Current status



The repository structure is set up. The SPY data download, momentum signal, and backtest are still to be built.



\## First research question



Does SPY's return over the previous 63 trading days help identify its direction over the next trading period?



\## Initial strategy hypothesis



\- Calculate momentum from SPY's adjusted closing price over the previous 63 trading days.

\- Hold SPY when momentum is positive; otherwise, hold cash.

\- Recalculate the signal after each trading day's close.

\- In the backtest, apply each signal to subsequent returns to avoid using future information.



\## Research steps



1\. Download and inspect SPY historical price data.

2\. Calculate the momentum signal.

3\. Compare the strategy with a SPY buy-and-hold benchmark.

4\. Account for transaction costs and slippage.

5\. Evaluate returns, volatility, drawdowns, and out-of-sample performance.



\## Project layout



\- `strategies/momentum/` — strategy notes and Python code

\- `data/` — downloaded data used locally

\- `research/` — methodology and research notes

\- `results/` — performance summaries, tables, and charts



\## Tools



The project uses Python, pandas, and yfinance. Setup instructions will be added as the project develops.



\## Scope



This repository is for educational research, not investment advice. Results will depend on data choices, assumptions, and market conditions.

