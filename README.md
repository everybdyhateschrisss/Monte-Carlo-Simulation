# Stock Price Monte Carlo Simulation

A Monte Carlo simulation that forecasts a range of possible future price paths for a stock or ETF (VOO, the S&P 500 ETF, in this case), based on its historical daily returns.

## Overview

The core idea is that a stock's future daily price changes will be statistically similar to its past daily price changes. The notebook uses historical simulation ("bootstrapping"):

1. Loads historical price data from a CSV file
2. Calculates the distribution of historical daily percentage returns
3. Generates thousands of potential future price paths by randomly sampling from those historical returns, with replacement
4. Plots all simulated paths together to show a cone of possible outcomes

This is useful for visualising risk and the range of plausible future prices, not for predicting a single exact outcome.

## Methodology

1. **Data loading**: reads historical price data from `data/VOO2.csv`, using the `Date` column as the index and `Close/Last` as the closing price.
2. **Historical daily returns**: calculates the daily percentage change in closing price across the full history, creating a pool of historical returns to sample from.
3. **Simulation parameters**: `num_simulations` (1000) possible future paths, over `forcast_days` (365) days.
4. **Running the simulation**: for each of the 1000 paths, randomly samples 365 daily returns (with replacement) from the historical pool, takes their cumulative sum, and applies that cumulative return to the last known closing price to project a full future price path.
5. **Visualisation**: plots all simulated paths on one chart, showing the spread (and therefore the uncertainty) of possible future prices.

## Tech stack

- **Python**: pandas, NumPy, Matplotlib
- **Jupyter Notebook**

## Project structure

```
.
├── notebooks/
│   └── monte_carlo_simulation.ipynb   # Simulation and plotting
└── data/
    ├── VOO.csv                         # Historical VOO price data
    └── VOO2.csv                        # Historical VOO price data used by the notebook
```

## Running it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebooks/monte_carlo_simulation.ipynb
```

Run all cells. The final two cells plot the simulated price paths, each line representing one possible future trajectory starting from the last known price.

## Interpreting the results

- Each line is one possible price path over the next 365 days
- All lines start from the last historical closing price
- A wider spread of lines over time means higher projected volatility/uncertainty
- The dense cluster of lines represents the most probable range of outcomes based on historical returns; outlier lines represent more extreme scenarios

## Disclaimer

Built for educational purposes. Not financial advice. The simulation assumes future volatility resembles past volatility and does not account for unforeseen market events, economic shifts or "black swan" events. Past performance is not indicative of future results.

## Author

Built by [Khutso Sentsho](https://github.com/everybdyhateschrisss) - data engineer and consultant.
