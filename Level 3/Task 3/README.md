# Level 3 - Task 3: Data Visualization

## Objective
Visualize the distribution of ratings, compare average ratings across cities, and visualize relationships between features and rating.

## Files
- `Task_3_Analysis.ipynb` — full, self-contained, executed notebook
- `Task_3_Report.pdf` — concise professional report
- `Task_3_Output.xlsx` — rating category counts, city averages, correlation matrix
- `Task_3_Charts/` — 3 PNG charts

## Key Results
- Ratings cluster around 3.0-3.5 for rated restaurants, with a large "Not rated" spike.
- Lucknow, Guwahati, and Ahmedabad have the highest average ratings among top-10 cities (~4.2).
- Price range (corr 0.44) and Votes (corr 0.31) correlate with rating more than raw Average Cost for two (corr 0.05).

## How to reproduce
Open `Task_3_Analysis.ipynb` and run all cells (dataset is read from `../../Cognify_Dataset.csv`).
