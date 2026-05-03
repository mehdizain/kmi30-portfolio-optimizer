# Portfolio Optimizer

A Python-based portfolio optimization project that uses Monte Carlo Simulation and the Sharpe Ratio to analyze and optimize stock portfolios from the Pakistan Stock Exchange (PSX).

## Features

* Fetches KMI-30 stock data using the `psx` library
* Cleans and transforms historical stock price data
* Calculates log returns and covariance matrices
* Runs Monte Carlo simulations for portfolio optimization
* Finds:

  * Maximum Sharpe Ratio portfolio
  * Minimum Volatility portfolio
* Visualizes:

  * Efficient Frontier
  * Portfolio allocation pie chart
  * Correlation heatmap
  * Optimized portfolio vs benchmark performance

## Technologies Used

* Python
* NumPy
* Pandas
* Matplotlib
* Seaborn
* SciPy
* Scikit-learn

## How It Works

1. Fetch historical stock data from PSX

2. Calculate daily log returns

3. Generate random portfolio weights

4. Simulate thousands of portfolios

5. Evaluate portfolios using:

   * Expected Return
   * Volatility
   * Sharpe Ratio

6. Select the best-performing portfolio

## Run the Notebook

Open the notebook and run all cells sequentially:

```bash
jupyter notebook "Portfolio Optimizer.ipynb"
```

## Output

The notebook generates:

* Optimized portfolio weights
* Risk vs return visualization
* Correlation analysis
* Benchmark comparison charts

## Author

Muhammad Zain Mehdi