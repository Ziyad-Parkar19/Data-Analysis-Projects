# Indian Stock Market Analysis (Python)

## Goal
Compare IT, banking and manufacturing stocks on the NSE, including Siemens India, and see which grew the most, which are the most volatile and which move together.

## Stocks
- IT: TCS, Infosys, Wipro
- Banking: HDFC Bank, ICICI Bank, SBI
- Manufacturing: Siemens India, Larsen & Toubro (L&T), ABB India

## Data
Daily adjusted closing prices from Yahoo Finance (`yfinance`), 2 January 2023 to 30 November 2026. 964 trading days, no missing values.

## Files
- `stock_analysis.ipynb` - the whole analysis
- `stock_prices.csv` - the prices used
- `summary.csv` - return and volatility table
- `growth.png`, `sector_growth.png`, `siemens_moving_average.png`, `volatility.png`, `correlation.png` - charts

## What the notebook does
- Checks the data and the biggest daily moves
- Calculates returns, 50 and 200 day moving averages, volatility and correlation
- Compares the three sectors (equal weight for each stock)

## Findings
- ABB grew the most (+181.6%), then Siemens India (+128.8%). Infosys (-11.4%) and TCS (-9.2%) ended lower than they started.
- Rs 100 became about Rs 251 in manufacturing, Rs 170 in banking and Rs 98 in IT.
- ABB (32.3%) and Siemens India (30.9%) are the most volatile. ICICI Bank (19.1%) is the least.
- IT stocks move together (TCS and Infosys 0.73) and have low correlation with other sectors. Siemens India and ABB are the closest pair outside IT (0.68).
- Siemens India peaked near Rs 4,649 in October 2024 and ended about 20% below that, slightly above its 50 and 200 day averages.

## Note on Siemens India
Siemens India split off its energy business (Siemens Energy India) with 7 April 2025 as the ex-date. The Siemens return that day is -2.8%, a normal market day, so the Yahoo history looks already adjusted and I left it as it is.

## Limitations
- Past performance does not predict future returns.
- Only nine stocks and about four years of data.
- Dividend and split adjustments depend on Yahoo. I could not compare the Siemens adjustment with a second source.
- This is a learning project, not investment advice.

## How to run
`pip install pandas matplotlib notebook`, then open `stock_analysis.ipynb` and run all cells. To download fresh prices, set `DOWNLOAD = True` in the data cell and also run `pip install yfinance`.
