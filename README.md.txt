# UK Equity Portfolio Strategies Analysis

**Quantitative analysis of SMA crossover strategies and market beta estimation on London-listed equities (2015-2026)**

![Cumulative Returns](uk_portfolio_cumulative.png)

## Project Overview

Built an equal-weighted portfolio of 6 major UK stocks and tested:
- **Technical strategies**: SMA 20/42 and 42/252 crossover rules
- **Fundamental analysis**: OLS regressions vs FTSE 100 ETF benchmark  
- **Performance metrics**: Cumulative return, annualized return/volatility, Sharpe ratio, max drawdown

## Data & Methodology

**Universe**: HSBA.L, BP.L, GSK.L, VOD.L, TSCO.L, RR.L


## Key Results

| Strategy    | Cum Return | Ann Return | Ann Vol | Sharpe | Max DD |
|:------------|:-----------|:-----------|:--------|:-------|:-------|
| Buy & Hold  | 2.18x      | 7.9%      | 18.2%   | 0.44   | -53.4% |
| SMA 20/42   | 0.72x      | -3.1%      | 18.2%   | -0.17   | -36.2% |

**Regression Summary** (vs FTSE 100):
- Beta: 1.01
- R²: 0.58

**Key Finding**: Buy & hold delivered 2.18x cumulative return vs SMA 20/42 underperformance. SMA provided lower drawdown (-36% vs -53%) but negative returns. Demonstrates importance of backtesting before implementation.

## Insights & Learnings

**Key findings:**
- Buy & hold outperformed SMA strategy (2.18x vs 0.72x)
- SMA 20/42 reduced max drawdown (-36% vs -53%)  
- HSBA.L has market beta 1.01, R² 0.58 vs FTSE 100

**Takeaways:**
- Transaction costs likely explain SMA underperformance
- Simple strategies often underperform passive investing
- Proper backtesting reveals real strategy limitations

**Key Insight**: Buy & hold outperformed SMA by 203% cumulative. SMA reduced drawdowns but transaction costs likely explain underperformance.


## Technical Implementation

```python
# Core workflow
prices → daily_returns → equal_weight_portfolio
portfolio → rolling SMAs → crossover_signals  
signals.shift(1) × returns → strategy_returns
OLS(stock_returns, FTSE_returns) → market_beta


## Files
- `uk_portfolio.ipynb` - Complete analysis
- `uk_portfolio_cumulative.png` - Results chart
- `performance_table.png` - Metrics table

---
**Maimoona Aftab | MSc FinTech | https://www.linkedin.com/in/maimoona-aftab/ | maimoona808@hotmail.com**

