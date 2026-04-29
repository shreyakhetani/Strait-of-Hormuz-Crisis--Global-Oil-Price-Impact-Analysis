# Strait of Hormuz Crisis: Global Oil Price Impact Analysis

## Overview
An exploratory data analysis of how the Iran-Israel War of 2026 
impacted global Brent crude oil prices. This project looks at 
price movements before, during and after the conflict using 
real daily price data from the Federal Reserve (FRED).

## Key Findings
- Oil prices nearly doubled in under 6 weeks — from $70.89 
  average pre-war to a peak of $138/barrel
- The Strait of Hormuz closure on March 5 was the single 
  biggest price driver — causing an 8.6% single day spike
- Prices stayed above $100/barrel for 25 consecutive 
  trading days (March 12 — April 20)
- Even the ceasefire failed to calm markets — every new 
  event pushed prices right back up
- Biggest single day drop was -15.43% on April 17 when 
  Hormuz reopening news broke

## Data Source
- Federal Reserve Bank of St. Louis (FRED)
- Dataset: DCOILBRENTEU — Daily Brent Crude Oil Spot Price
- Period covered: April 2021 — April 20, 2026
- Link: https://fred.stlouisfed.org/series/DCOILBRENTEU

## Tools Used
- Python (Pandas, Matplotlib, Seaborn, NumPy)
- Jupyter Notebook

## Project Structure
- Data loading and renaming
- Data cleaning (dirty values, missing data, date formatting)
- Feature engineering (Period, Daily % Change, Key Events, Month)
- Exploratory Data Analysis
  - Overall price trend (2021-2026)
  - Average price by period (Pre-War vs War vs Ceasefire)
  - Monthly average prices
  - Biggest single day jumps and drops
  - Days above $100 threshold
  - Key war events mapped on price chart
- Conclusion

## Note
This analysis is based on data available up to April 20, 2026. 
The conflict is still ongoing and prices remain volatile.

