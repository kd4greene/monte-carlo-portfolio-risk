# Monte Carlo Portfolio Risk Engine

**How confident should you be in the "best" portfolio?** This project builds a mean-variance model for six assets (AAPL, SPY, TSLA, GOOG, MSFT, AMZN) from 24 months of real price data, then stress-tests the answer with Monte Carlo simulation.

📓 [Notebook](portfolio_risk_engine.ipynb)

## Pipeline
1. **Data:** monthly prices from Yahoo Finance (`yfinance`) → relative monthly returns
2. **Model:** expected returns and a full covariance matrix
3. **Optimization:** maximum-return and minimum-risk portfolios, plus **101 portfolios along the efficient frontier** (`scipy.optimize`, long-only, fully invested)
4. **Stability check:** 1,000 simulated return histories (multivariate normal) to see how often each asset comes out on top

## Result
The "maximum return" asset is far from certain. **GOOG won in only 47.2% of simulations**, TSLA in 33.3%, and AAPL in 11.6%. A point estimate alone would have hidden that uncertainty.

**Skills:** financial data collection · covariance risk modeling · constrained optimization · Monte Carlo simulation

<sub>Built for AI in the Field (DX704), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026. Problem setup, simulators, and datasets provided by the course.</sub>
