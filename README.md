# Quantitative Portfolio Backtesting & Optimization

A Python-based rolling out-of-sample backtesting framework for evaluating six portfolio allocation strategies across 30 value-weighted U.S. industry portfolios.

Developed as a group research project for the Quantitative Asset Management course at Frankfurt School of Finance & Management (2026).

## Research objective

Investigate how estimation error, portfolio constraints, leverage and transaction costs affect the realized performance of classical asset allocation strategies.

## Backtesting methodology

- Monthly data: July 1926 – September 2026.
- Out-of-sample evaluation: January 1980 – September 2026 (561 months).
- Baseline rolling estimation window: 120 months.
- Monthly rebalancing using only information available before the holding period.
- Risk aversion coefficient: 4.
- Transaction costs: 10 basis points per unit of wealth traded.
- Drift-adjusted turnover and gross exposure measurement.
- Validation against course-provided benchmark results.

## Portfolio strategies

1. Equal weighting (1/N)
2. Inverse volatility
3. Unconstrained plug-in mean-variance optimization
4. Mean-variance optimization with mean and Ledoit–Wolf covariance shrinkage
5. Long-only, fully invested mean-variance optimization
6. Global minimum variance (short selling permitted)

## Empirical results

| Strategy | Annualized gross excess return | Annualized gross volatility | Gross Sharpe | Net Sharpe |
|---|---:|---:|---:|---:|
| Equal weighting | 9.036% | 16.271% | 0.555 | 0.553 |
| Inverse volatility | 8.886% | 15.497% | 0.573 | **0.571** |
| Plug-in mean-variance | 28.928% | 86.002% | 0.336 | 0.208 |
| Shrinkage mean-variance | 20.835% | 34.690% | **0.601** | 0.562 |
| Constrained mean-variance | 10.407% | 19.804% | 0.526 | 0.514 |
| Minimum variance | 7.595% | 13.024% | 0.583 | 0.540 |
| Market (Mkt-RF) | 8.856% | 15.549% | 0.570 | — |

Net Sharpe ratios incorporate the assumed transaction costs. Rankings are descriptive rather than evidence of statistically significant superiority.

## Robustness experiments

- **Look-ahead bias:** deliberately introduce one month of future information to quantify performance inflation. The plug-in strategy's Sharpe ratio rises from 0.3364 to 2.3366 under this invalid timing convention.
- **Estimation-window sensitivity:** compare 60-, 120- and 240-month windows.
- **Monte Carlo simulation:** evaluate eight strategy/window configurations across 100 independent multivariate-normal return histories with fixed parameters (random seed: 20261118).
- **Risk-aversion sensitivity:** compare the unconstrained mean-variance strategy for risk aversion coefficients of 4, 6 and 8.

## Key findings

- Shrinkage improves gross risk-adjusted performance relative to the unconstrained plug-in estimator.
- Inverse volatility achieves the highest net Sharpe ratio among the six strategies under the assumed costs.
- The plug-in estimator exhibits extreme gross exposure, turnover and volatility despite its high average excess return.
- Minimum variance achieves the lowest gross volatility and highest gross certainty equivalent among the six rules.
- In-sample optimization and look-ahead bias can substantially overstate implementable performance.

## Repository structure

```text
portfolio_backtesting.ipynb
QAM26_shrinkage.py
QAM26_optimization.py
requirements.txt
QAM26_data/
    industries30_returns.csv
    factors.csv
reports/
    research_report.pdf
```

## Getting started

Install dependencies from the repository root:

```bash
python -m pip install -r requirements.txt
python -m jupyter notebook portfolio_backtesting.ipynb
```

Run all notebook cells in order. The original course-provided Python modules must be next to the notebook. Place the two original course CSV files inside `QAM26_data/` (or next to the notebook). If these materials are not distributed in the repository, obtain authorized copies from the course provider before running the notebook.

## Data and acknowledgments

The course data pack is derived from the [Kenneth R. French Data Library](https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html). The original shrinkage and constrained optimization modules were supplied by the course and are not original group implementations.

**Contributors:** Simon Christ, Rehaan Boby Joseph, Zhuoran Wang and Hsien Chen.

GitHub Copilot (Copilot SDK in VS Code) was used as an AI coding assistant, as disclosed in the original project.

This project is for academic research and educational purposes. Historical and simulated results do not guarantee future performance. Third-party materials remain subject to their respective permissions.
