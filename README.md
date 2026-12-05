# Monte Carlo Portfolio Simulator

## Author

Koushik Rama

## About the project

This project explores how a stock portfolio can behave under different market conditions. I used Python to simulate possible portfolio outcomes and estimate the losses the portfolio could face.

The project uses historical stock data to calculate returns and risk, then compares three approaches to measuring portfolio risk.

## What the project does

- Downloads historical stock price data using Yahoo Finance
- Calculates daily returns for the selected stocks
- Simulates possible portfolio outcomes using Monte Carlo simulation
- Estimates the probability of a portfolio loss
- Calculates Value at Risk (VaR) and Conditional Value at Risk (CVaR)
- Compares Monte Carlo, Historical, and Parametric risk estimates

## Risk methods used

**Monte Carlo method:** Generates many possible portfolio outcomes using the estimated returns and covariance of the selected stocks.

**Historical method:** Uses observed historical portfolio returns to estimate potential losses.

**Parametric method:** Estimates risk by assuming a probability distribution for returns. This project includes both the Normal distribution and Student's t-distribution.

## Tools and libraries

- Python
- NumPy
- Pandas
- Matplotlib
- yfinance
- SciPy

## Project structure

```text
Monte-Carlo-Portfolio-Risk-and-VaR-Analysis/
├── notebooks/
│   └── Monte_Carlo_for_Stock_Portfolio.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to run it

1. Clone or download this repository.
2. Install the required libraries:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `notebooks/portfolio_simulation.ipynb` in Jupyter Notebook or Google Colab.
4. Run the cells in order.

The notebook downloads stock data, so an internet connection is required when running the data-fetching cells.

## A note on the results

The VaR and CVaR values depend on the selected stocks, date range, portfolio weights, confidence level, and simulation settings. They are estimates based on the data and assumptions used in the notebook, not guarantees of future losses.

This project is for learning and experimentation. It is not investment advice.
# Monte-Carlo-Portfolio-Risk-and-VaR-Analysis
A Python-based stock portfolio risk analysis project using Monte Carlo simulation, Historical VaR/CVaR, and Parametric VaR/CVaR with Normal and Student's t-distributions.
