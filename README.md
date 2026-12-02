# Quantitative Finance Fundamentals

A series of Python notebooks working through the core building blocks of quantitative financial analysis: loading and inspecting price data, calculating returns, and measuring reward and risk.

## What it covers

1. **Loading Financial Data** - pulling in historical price data for analysis
2. **Initial Inspection and Visualization** - exploring and plotting price series
3. **Price Changes and Financial Returns** - simple returns, log returns
4. **Compound Returns and Geometric Mean Return** - cumulative/compounded performance over time
5. **Reward and Risk of Financial Instruments** - measuring return against volatility
6. **Investment Multiple and CAGR** - total return multiples and compound annual growth rate

## Tech stack

- **Python**: pandas, NumPy, Matplotlib
- **Jupyter Notebook**

## Project structure

```
.
├── notebooks/
│   ├── 01_loading_financial_data.ipynb
│   ├── 02_initial_inspection_and_visualization.ipynb
│   ├── 03_price_changes_and_financial_returns.ipynb
│   ├── 04_compound_returns_and_geometric_mean.ipynb
│   ├── 05_reward_and_risk.ipynb
│   └── 06_investment_multiple_and_cagr.ipynb
└── data/
    ├── close.csv          # Closing price data
    ├── msft.csv           # Microsoft price history
    └── multi_asset.csv    # Multi-asset price data
```

## Running it

```bash
pip install pandas numpy matplotlib jupyter
jupyter notebook notebooks/
```

Run the notebooks in order (01 -> 06) - each builds on the concepts from the one before it.

## Disclaimer

Built for educational purposes to practice the fundamentals of quantitative finance. Not financial advice.

## Author

Built by [Khutso Sentsho](https://github.com/everybdyhateschrisss) - data engineer and consultant.
