# Industrial Energy Consumption Analysis (Excel + Python)

## Goal
Look at how a steel plant uses electricity over time, spot unusual readings and suggest improvements.

## Data
[Steel Industry Energy Consumption](https://archive.ics.uci.edu/dataset/851) from the UCI repository: a steel company in South Korea, one reading every 15 minutes during 2018 (35,040 rows).

## Files
- `Energy_Dashboard.xlsx` - dashboard, breakdown tables, formulas, unusual readings and recommendations
- `analysis.ipynb` - the same analysis in pandas
- `data/Steel_industry_data.csv` - original file
- `data/energy_cleaned.csv` - cleaned file

## Cleaning
- No missing values or repeated timestamps
- Renamed long column names and converted the date text to date-time
- Added Month and Hour columns (Excel also has a Low_PF column: 1 if below 90%)

## How unusual readings are found
Each reading is compared with others from the same hour and day type (weekday or weekend). It is flagged if it is more than 3 standard deviations above that average. In Excel you can change the 3 in the `Hourly Limits` sheet. The counts and dashboard update, but the list in `Unusual Readings` stays as originally built.

## Findings
- Total use was about 959,637 kWh
- January was the highest month (126,238 kWh) and September the lowest (57,883 kWh)
- On weekdays usage jumps after 8 am and dips around noon
- Weekends account for 12.2% of energy; Saturday averages about twice Sunday
- 575 readings were unusually high, and 452 of them were in January and February
- Lagging power factor was below 90% in 54.8% of readings, including 79.3% of light-load readings

## Recommendations
1. Compare the January and February spikes with production and maintenance records
2. Have an engineer check capacitor banks and controls, especially for light-load hours
3. List what runs on weekends and switch off what isn't needed
4. Set alerts using a separate limit for each hour and day type

## Limitations
- Only one year of data, so seasonal patterns can't be confirmed
- No production figures, so a spike may simply be higher output
- The 90% power factor cut-off is my assumption and should be checked against the tariff
- Hours are taken from the time stamp at the end of each 15-minute reading

## Tools
Excel (SUMIFS, AVERAGEIFS, COUNTIFS, charts), Python (pandas, matplotlib)

## How to run
`pip install pandas matplotlib notebook`, then open `analysis.ipynb` and run all cells.
