Data Analytics Assignment — Submission
Summary
Week 1-2 & Week 3-4
Overview
This submission covers all 6 tasks across Weeks of the Cognifyz Technologies Data Science
internship assignment, using the provided Cognify_Dataset.csv (9,551 restaurants, 21 columns). Level 1
was intentionally excluded per the assignment scope. Each task includes a self-contained, executed
Jupyter notebook, a concise PDF report, an Excel output workbook, supporting charts, and a README.
Completed Tasks
Level
Task
Title
Key Output Files
2
2
1
2
Table Booking & Online Delivery
Price Range Analysis
Task_1_Analysis.ipynb, Task_1_Report.pdf, Task_1_Output.xlsx
Task_2_Analysis.ipynb, Task_2_Report.pdf, Task_2_Output.xlsx
2
3
3
1
Feature Engineering
Predictive Modeling
Task_3_Analysis.ipynb, Task_3_Report.pdf, Task_3_Output.xlsx
Task_1_Analysis.ipynb, Task_1_Report.pdf, Task_1_Output.xlsx
3
3
2
3
Customer Preference Analysis
Data Visualization
Task_2_Analysis.ipynb, Task_2_Report.pdf, Task_2_Output.xlsx
Task_3_Analysis.ipynb, Task_3_Report.pdf, Task_3_Output.xlsx
Folder Structure
Data_Analytics_Assignment/ contains Level_2/ and Level_3/, each with Task_1/, Task_2/, Task_3/
subfolders. Each task folder holds its notebook, PDF report, Excel output, a Charts/ subfolder of PNG
figures, and a README.md. Final_Submission/ holds this summary and requirements.txt. The source
Cognify_Dataset.csv sits at the root of Data_Analytics_Assignment/ and was never modified.
Key Limitations & Assumptions
• Restaurants with Aggregate rating = 0 (Rating text = "Not rated", ~22.5% of the dataset) were
excluded from rating-based analyses (Level 3 Task 1 predictive model, Level 3 Task 2 cuisine ratings,
Level 3 Task 3 city averages) rather than imputed, since 0 is not a genuine observed rating and no
defensible substitute value exists.
• 9 restaurants (~0.09%) with a missing Cuisines value were dropped for the cuisine-focused Level 3
Task 2 analysis.
• For Level 3 Task 2, cuisines with fewer than 20 restaurants were excluded from the "highest/lowest
rated" comparison to avoid unstable small-sample averages.
• The predictive model (Level 3 Task 1) uses only structured numeric/categorical features available in
the dataset (cost, price range, votes, service flags); it does not have access to review text or
food-quality indicators, which likely explains the unexplained variance (R² » 0.53).
Python Dependencies
pandas, numpy, matplotlib, seaborn, scikit-learn, openpyxl, scipy — exact pinned versions are listed in
requirements.txt.
Execution Confirmation
All 6 notebooks were executed end-to-end using nbclient with a fresh Python kernel and produced no
errors. Outputs (tables, charts) shown in each notebook reflect the actual execution, and the same
charts/Excel files are saved to disk alongside the notebooks
