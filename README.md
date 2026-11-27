# CodeAlpha Task 2: Exploratory Data Analysis (Online Retail)

Internship: CodeAlpha Data Analytics

## Dataset
UCI Online Retail dataset (about 542K transactions, Dec 2010 to Dec 2011).

## Questions explored
1. Which countries and products drive the most revenue?
2. How does revenue change by month, weekday and hour?
3. How many customers are one-time vs repeat buyers?
4. Do UK and non-UK customers differ in order value?

## Methods
Python (pandas, matplotlib, seaborn, scipy) in Google Colab: data cleaning, aggregation, visualisation and a Mann-Whitney U hypothesis test.

## Key findings
- The UK generates about 85% of revenue.
- Revenue peaks in November 2011, roughly double a typical spring month.
- Sales peak between 10:00 and 15:00, and on Tuesdays and Thursdays.
- 65.3% of customers are repeat buyers and generate 93.5% of revenue.
- Non-UK orders are larger than UK orders (median £390 vs £299; p < 0.001).

## Files
- CodeAlpha_EDA_Online_Retail.ipynb
