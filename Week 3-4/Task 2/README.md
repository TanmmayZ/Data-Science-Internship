# Level 3 - Task 2: Customer Preference Analysis

## Objective
Analyze the relationship between cuisine type and rating, identify the most popular cuisines by votes, and determine which cuisines tend to receive higher ratings.

## Files
- `Task_2_Analysis.ipynb` — full, self-contained, executed notebook
- `Task_2_Report.pdf` — concise professional report
- `Task_2_Output.xlsx` — cuisine-level vote totals and average ratings
- `Task_2_Charts/` — 3 PNG charts

## Key Results
- Most popular cuisines by votes: North Indian, Chinese, Italian.
- Highest-rated cuisines (min. 20 restaurants): Brazilian (4.34), International (4.25), Indian (4.16).
- Lowest-rated: Raw Meats (3.07), Mithai (3.14), Salad (3.24).

## Limitation
9 restaurants with missing Cuisines were dropped. Cuisines with fewer than 20 restaurants were excluded from the rating-quality comparison to avoid unstable averages.

## How to reproduce
Open `Task_2_Analysis.ipynb` and run all cells (dataset is read from `../../Cognify_Dataset.csv`).
