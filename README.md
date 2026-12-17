# Monte Carlo Financial Risk Simulator

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/rsitorus7/monte-carlo-financial-risk/blob/main/monte_carlo_risk.ipynb)

A quantitative finance project exploring financial downside risk through Monte Carlo simulation and Geometric Brownian Motion (GBM).

## Overview
This project simulates 10,000 possible stock price trajectories over a one-year investment horizon to estimate potential financial losses and investigate the relationship between market volatility and downside risk.

## Methodology

- Geometric Brownian Motion (GBM)
- Monte Carlo simulation
- Value at Risk (VaR) at 95% and 99% confidence levels
- Expected Shortfall (CVaR)
- Volatility sensitivity analysis
- Comparison against theoretical GBM expectations

## Model Parameters

| Parameter | Value |
|---|---:|
| Initial stock price | $100 |
| Annual drift | 8% |
| Baseline annual volatility | 25% |
| Investment horizon | 1 year |
| Trading days | 252 |
| Simulations | 10,000 |
| Random seed | 42 |

## Key Findings

Under the baseline model:

- Probability of loss: 42.10%
- 95% Value at Risk: $30.39
- 95% Expected Shortfall: $37.09

### Volatility Sensitivity Analysis

| Volatility | Probability of Loss | 95% VaR | 95% CVaR |
|---:|---:|---:|---:|
| 10% | 22.91% | $8.56 | $12.26 |
| 20% | 38.22% | $23.58 | $29.55 |
| 25% | 42.10% | $30.39 | $37.09 |
| 35% | 47.89% | $42.69 | $50.15 |
| 50% | 53.95% | $57.99 | $65.42 |

Increasing market volatility resulted in higher estimated downside risk, even when the annual drift remained constant.

## Simulation Results

### Monte Carlo Stock Price Trajectories

100 representative price paths from 10,000 simulated scenarios over 252 trading days.

![Monte Carlo Stock Price Simulation](monte_carlo_paths.png)

### Profit and Loss Distribution

Distribution of simulated financial outcomes, highlighting the 95% VaR and Expected Shortfall thresholds.

![Profit and Loss Distribution](profit_loss_distribution.png)

### Volatility Sensitivity Analysis

Comparison of downside risk across five annual volatility assumptions, ranging from 10% to 50%.

![Volatility Sensitivity Analysis](volatility_sensitivity.png)

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Google Colab
- Jupyter Notebook

## Getting Started

[View the Jupyter Notebook](monte_carlo_risk.ipynb)

Open the notebook in Google Colab or Jupyter Notebook and run all cells sequentially.

## Limitations

The model assumes constant drift and volatility and normally distributed log-return increments. It does not explicitly account for sudden market crashes, changing volatility, or transaction costs.

The simulation uses hypothetical parameters rather than historical market data and is intended for educational purposes.

## Future Development

- Historical market data integration
- Multi-asset portfolio risk modeling
- Correlated asset simulations
- Alternative stochastic models

## Author

Robertha Sitorus  
Purdue University

## License

MIT License
