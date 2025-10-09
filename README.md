# Monte-Carlo-Simulation



# Stock Price Monte Carlo Simulation

This Python script performs a Monte Carlo simulation to forecast the potential future price movements of a stock or ETF using its historical daily returns. The simulation generates a large number of possible future price paths to help visualize the range of potential outcomes and understand the associated risk and uncertainty.

##  Overview

The core idea behind this simulation is that the future daily price changes of a stock will be statistically similar to its past daily price changes. The script uses a method called "historical simulation" or "bootstrapping," where it:

1.  Loads historical stock price data from a CSV file.
2.  Calculates the distribution of historical daily percentage returns.
3.  Generates thousands of potential future price paths by randomly sampling from these historical returns.
4.  Visualizes all the simulated paths on a single plot to show a cone of possibilities.

This tool is useful for risk analysis, options pricing, and understanding the potential volatility of an asset over a specific time horizon.

##  Methodology

The simulation follows these steps:

1.  **Data Loading**: The script reads historical stock data from a CSV file (`VOO2.csv`). It expects the file to have a `Date` column (used as the index) and a `Close/Last` column containing the daily closing prices.

2.  **Calculate Historical Daily Returns**: It calculates the daily percentage change in the closing price for the entire historical dataset. This creates a "pool" of historical daily returns.

3.  **Set Simulation Parameters**:
    -   `num_simulations`: The number of random future paths to generate (e.g., 1000).
    -   `forcast_days`: The number of days into the future to forecast (e.g., 365 for one year).

4.  **Run the Simulation**: The script loops `num_simulations` times. In each loop, it simulates one possible future price path:
    -   It randomly samples `forcast_days` daily returns from the historical pool (with replacement).
    -   It calculates the cumulative sum of these sampled returns to create a cumulative return path over the forecast period.
    -   It applies this cumulative return path to the last known closing price from the historical data to generate an absolute price path for the future.

5.  **Visualization**: After generating all simulation paths, the script plots them on a single chart. This visualization shows the wide range of potential future prices, with denser areas indicating more probable outcomes.

##  How to Use

### 1. Requirements
You will need Python 3 and the following libraries. You can install them using pip:
```bash
pip install pandas numpy matplotlib
```

### 2. Prepare Your Data
- Create a CSV file with historical stock data. The script is configured to read `VOO2.csv`.
- The CSV file must contain at least a `Date` column and a `Close/Last` column for closing prices. The `Date` column should be the first column and parsable as a date.

**Example CSV format:**
```csv
Date,Close/Last,Volume,Open,High,Low
2025-09-24,609.50,23787300,612.63,612.74,608.19
2025-09-23,611.54,10753000,614.70,615.26,610.34
...
```
*Note: The script assumes the data is sorted with the most recent date first.*

### 3. Configure Parameters
Open the script and you can modify these key parameters at the top of the file:
```python
num_simulations = 1000      # Number of simulation paths
forcast_days = 365          # Number of days to forecast
```

### 4. Run the Script
Execute the Python script from your terminal:
```bash
python your_script_name.py
```

##  Interpreting the Results

The script will generate a plot titled "Monte Carlo Simulation Of Future Prices."

-   **Each thin purple line** represents one possible price path for the stock over the next 365 days.
-   The **starting point** of all lines is the last historical price in your dataset.
-   The **spread of the lines** over time indicates the growing uncertainty of the forecast. A wider spread means higher potential volatility and risk.
-   The **dense cluster of lines** in the middle represents the most probable range of outcomes based on historical data.
-   **Outlier lines** at the top and bottom represent more extreme, less likely scenarios (both bull and bear cases).

This plot does **not** predict the exact future price. Instead, it provides a probabilistic forecast and a powerful visualization of risk and potential price distribution.

##  Disclaimer

This script is for **educational and informational purposes only**. It is not financial advice. The Monte Carlo simulation model has limitations:
-   It assumes that future volatility will resemble past volatility.
-   It does not account for unforeseen market events, economic shifts, or "black swan" events.
-   Past performance is not indicative of future results.

Always conduct your own research and consult with a qualified financial advisor before making any investment decisions.
