# Retail Sales Analysis (Excel + Python)

## Goal
Find the top products, the monthly sales pattern and the strongest regions in a retail store's data.

## Data
Superstore sales data from Kaggle (`train.csv`): US orders from January 2015 to December 2018.

## Files
- `Sales_Dashboard.xlsx` - dashboard, breakdown tables, summary formulas and cleaned data
- `analysis.ipynb` - the same analysis in pandas
- `data/train.csv` - original file
- `data/sales_cleaned.csv` - cleaned file

## Cleaning
- Filled 11 missing postal codes (all Burlington, Vermont)
- Removed 1 duplicate row, leaving 9,799
- Converted the dates from text (day/month/year)
- Added Year, Month and Ship Days columns

## Findings
- Total sales were about $2.26 million from 4,922 orders
- Sales fell 4.2% in 2016, then grew 30.6% in 2017 and 20.3% in 2018
- West ($710K) is the top region and South ($389K) the lowest
- September, November and December are consistently strong
- Phones and Chairs are the top two sub-categories
- The Canon imageCLASS 2200 copier is the top product ($61.6K from only 5 order lines)

## Suggestions
- Build up stock before September and November
- Look into why South is behind, for example fewer customers or smaller orders
- Don't rely too much on a few high-priced items such as the top copier

## Limitations
There is no profit, cost or quantity column, so this is about sales value only.

## Tools
Excel (SUMIFS, charts), Python (pandas, matplotlib)

## How to run
`pip install pandas matplotlib notebook`, then open `analysis.ipynb` and run all cells.
