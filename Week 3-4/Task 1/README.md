# Level 3 - Task 1: Predictive Modeling

## Objective
Build and compare regression models (Linear Regression, Decision Tree, Random Forest) to predict a restaurant's aggregate rating.

## Files
- `Task_1_Analysis.ipynb` — full, self-contained, executed notebook
- `Task_1_Report.pdf` — concise professional report
- `Task_1_Output.xlsx` — cleaned modeling data, model performance table, feature importances
- `Task_1_Charts/` — 3 PNG charts

## Key Results
- Best model: Random Forest (MAE 0.28, RMSE 0.38, R² 0.53).
- Votes is the dominant predictor (~73% feature importance), followed by Average Cost for two (~17%).

## Limitation
Restaurants with no rating ("Not rated", Aggregate rating = 0) were excluded from modeling rather than imputed, since a rating of 0 is not a genuine observed value.

## How to reproduce
Open `Task_1_Analysis.ipynb` and run all cells (dataset is read from `../../Cognify_Dataset.csv`).
