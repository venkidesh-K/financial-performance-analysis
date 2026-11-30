# Financial performance of 12 big companies, 2009-2022

## What is this?
A small data project that looks at 12 well-known companies (Apple, Microsoft, Google, Amazon, Nvidia, Intel, PayPal, McDonald's, Barclays, AIG, PG&E, Sears) and asks: who makes the most sales, who keeps the most profit, and how did that change over the years?

## Data
Kaggle dataset "Financial Statements of Major Companies (2009-2023)" by rish59 (https://www.kaggle.com/datasets/rish59/financial-statements-of-major-companies2009-2023). File: `Financial Statements.csv` (161 rows, one per company per year), included in this repo.

Cleaning done: removed stray spaces from column names, checked for missing values and duplicates (none that matter), and left out 2023 because only 2 companies have it. Final table: 2009-2022, 159 rows.

## What I found
- Microsoft keeps the most profit per 100 earned (about 27 on average). Apple, Google and McDonald's keep about 22-23.
- Apple has the biggest sales. Amazon is second but keeps only about 2 of every 100.
- Sears and PG&E lost money on average.
- Microsoft's profit share rose to about 36-37% in 2021-2022. Amazon's rose to 7% in 2021 and dipped below zero in 2022.
- The typical company's profit share was higher in 2019-2022 (21-26%) than in 2009-2018 (mostly 11-15%).
- Amazon's sales grew about 21 times between 2009 and 2022.

## Limits (please read)
- Only 12 companies, picked by the dataset author. This does not represent all companies.
- Revenue is in millions of US dollars, as stated on the Kaggle dataset page (Apple 2022 shows 394,328, which matches about $394 billion).
- PayPal has data from 2014 and Sears has 10 years only, so their averages cover fewer years.
- The data shows what happened, not why.

## How to run
1. Install Python, then `pip install pandas matplotlib jupyter`.
2. Open `financial_analysis.ipynb` in Jupyter and choose Run All.
3. Charts are saved in the `charts` folder.

## Files
- `financial_analysis.ipynb`: the full analysis with notes and all charts inside
- `Financial Statements.csv`: the data (also on Kaggle)
