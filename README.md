# Cognifyz Technologies – Data Science Internship
## Data Analytics Assignment | Level 2 & Level 3

A comprehensive data analytics project completed as part of the **Cognifyz Technologies Data Science Internship**, covering six assignments across Level 2 and Level 3. The project focuses on restaurant data analysis, feature engineering, predictive modeling, customer preferences, and data visualization using Python.

---

## 📌 Project Overview

This project analyzes the provided `Cognify_Dataset.csv`, containing information about **9,551 restaurants across 21 columns**.

The objective was to extract meaningful insights, identify patterns in restaurant operations and customer preferences, engineer useful features, and develop a predictive machine learning model.

The assignment covers all six tasks from Level 2 and Level 3. Level 1 was excluded as per the defined assignment scope.

### Project Highlights

- Completed all 6 assigned tasks across Level 2 and Level 3.
- Performed exploratory data analysis (EDA) on restaurant data.
- Analyzed table booking and online delivery trends.
- Investigated restaurant price ranges and customer preferences.
- Implemented feature engineering techniques.
- Developed a predictive machine learning model.
- Created visualizations and analytical reports.
- Generated Excel workbooks containing task-specific outputs.

---

## 📂 Project Structure

```text
Data_Analytics_Assignment/
│
├── Cognify_Dataset.csv
│
├── Level_2/
│   ├── Task_1/
│   │   ├── Task_1_Analysis.ipynb
│   │   ├── Task_1_Report.pdf
│   │   ├── Task_1_Output.xlsx
│   │   ├── Task 1 Charts/
│   │   │   ├──chart_1_booking_delivery_pct.png
│   │   │   ├──chart_2_avg_rating_by_booking.png
│   │   │   └──chart_3_delivery_by_price_range.png
│   │   │   
│   │   └── README.md
│   │
│   ├── Task_2/
│   │   ├── Task_2_Analysis.ipynb
│   │   ├── Task_2_Report.pdf
│   │   ├── Task_2_Output.xlsx
│   │   ├── Task 2 Charts/
│   │   │   ├── chart_1_price_range_distribution.png
│   │   │   ├── chart_2_avg_rating_by_price_range.png
│   │   │   └── chart_3_rating_color_by_price_range.png
│   │   │
│   │   └── README.md
│   │
│   └── Task_3/
│   │   ├── Task_3_Analysis.ipynb
│   │   ├── Task_3_Report.pdf
│   │   ├── Task_3_Output.xlsx
│   │   ├── Task 3 Charts/
│   │   │   ├── chart_1_length_distributions.png
│   │   │   └──chart_2_encoded_features.png
│   │   │
│   │   └── README.md
│   │
├── Level_3/
│   ├── Task_1/
│   │   ├── Task_1_Analysis.ipynb
│   │   ├── Task_1_Report.pdf
│   │   ├── Task_1_Output.xlsx
│   │   ├── Task 1 Charts/
│   │   │   ├── chart_1_model_comparison.png
│   │   │   ├── chart_2_predicted_vs_actual.png
│   │   │   └── chart_3_feature_importance.png
│   │   │   
│   │   └── README.md
│   │
│   ├── Task_2/
│   │   ├── Task_2_Analysis.ipynb
│   │   ├── Task_2_Report.pdf
│   │   ├── Task_2_Output.xlsx
│   │   ├── Task 2 Charts/
│   │   │   ├── chart_1_top_cuisines_by_votes.png
│   │   │   ├── chart_2_highest_lowest_rated_cuisines.png
│   │   │   └── chart_3_rating_distribution_common_cuisines.png
│   │   │
│   │   └── README.md
│   │
│   └── Task_3/
│   │   ├── Task_3_Analysis.ipynb
│   │   ├── Task_3_Report.pdf
│   │   ├── Task_3_Output.xlsx
│   │   ├── Task 3 Charts/
│   │   │   ├── chart_1_rating_distribution.png
│   │   │   ├── chart_2_avg_rating_by_city.png
│   │   │   └── chart_3_votes_correlation.png
│   │   │
│   └── └── README.md
│
├── Submission_Summary.pdf
└── requirements.txt
```

Each task directory contains:
- **Jupyter Notebook:** Complete analysis and executed Python code.
- **PDF Report:** Concise documentation of the task and findings.
- **Excel Workbook:** Structured analytical outputs.
- **Charts:** PNG visualizations generated during the analysis.
- **README:** Task-specific documentation.

---

## 📊 Tasks Completed

### Level 2 – Data Analysis & Feature Engineering

| Task | Title | Description |
|---|---|---|
| Task 1 | Table Booking & Online Delivery | Analyzed restaurant table booking and online delivery availability and their associated trends. |
| Task 2 | Price Range Analysis | Examined restaurant price ranges and analyzed patterns in pricing. |
| Task 3 | Feature Engineering | Created additional analytical features from the existing dataset to support further analysis. |

### Level 3 – Predictive Modeling & Advanced Analysis

| Task | Title | Description |
|---|---|---|
| Task 1 | Predictive Modeling | Developed a machine learning model to predict restaurant aggregate ratings using available structured features. |
| Task 2 | Customer Preference Analysis | Analyzed cuisine preferences and ratings to identify highly and poorly rated cuisines. |
| Task 3 | Data Visualization | Explored geographical and rating-related patterns through visualizations, including city-level rating analysis. |

---

## 🛠️ Technologies & Tools Used

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| Statistical Analysis | SciPy |
| Excel File Handling | OpenPyXL |
| Development Environment | Jupyter Notebook |
| Version Control | Git & GitHub |

### Python Dependencies

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- openpyxl
- scipy

Exact dependency versions are specified in `Final_Submission/requirements.txt`.

---

## ⚙️ Methodology

The project followed a structured data analytics workflow:

1. **Data Understanding:** Examined the dataset structure, columns, data types, and distributions.
2. **Data Cleaning:** Identified missing values and handled invalid or unsuitable records according to each task's requirements.
3. **Exploratory Data Analysis:** Investigated relationships, distributions, and patterns within restaurant data.
4. **Feature Engineering:** Derived additional features to improve analytical capabilities.
5. **Predictive Modeling:** Applied machine learning techniques using structured numerical and categorical variables.
6. **Data Visualization:** Created charts to communicate findings and highlight relevant patterns.
7. **Reporting:** Documented the analysis through Jupyter Notebooks, PDF reports, and Excel workbooks.

---

## 📈 Key Analytical Considerations

The following assumptions and limitations were considered during the analysis:

- Restaurants with an aggregate rating of `0` (Rating text: "Not rated"), representing approximately **22.5% of the dataset**, were excluded from rating-based analyses rather than assigned artificial ratings.
- Nine restaurants with missing cuisine information were excluded from the cuisine-focused analysis.
- Cuisines represented by fewer than 20 restaurants were excluded from the highest/lowest-rated cuisine comparison to reduce small-sample bias.
- The predictive model relied on structured features such as cost, price range, votes, and service availability indicators. Review text and food-quality indicators were not available as model inputs.
- The predictive model achieved an approximate **R² score of 0.53**, indicating that the selected features explain a portion of the variation in restaurant ratings, while substantial unexplained variance remains.

---

## ▶️ How to Run the Project

### 1. Clone the Repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the Project Directory

```bash
cd Data_Analytics_Assignment
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux/macOS:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r Final_Submission/requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Navigate to the desired task directory and open its corresponding `.ipynb` file.

Ensure that `Cognify_Dataset.csv` remains in the project root directory so that the notebooks can access the source dataset using their configured paths.

---

## ✅ Execution & Validation

All six Jupyter Notebooks were executed end-to-end using `nbclient` with fresh Python kernels.

- All six notebooks executed successfully.
- No execution errors were reported.
- Generated tables and visualizations were verified through notebook execution.
- Corresponding charts and Excel workbooks were saved alongside the notebooks.

---

## 🎯 Learning Outcomes

Through this internship assignment, the project provided practical experience in:

- Data cleaning and preprocessing.
- Exploratory Data Analysis (EDA).
- Statistical analysis and interpretation.
- Feature engineering.
- Machine learning and predictive modeling.
- Data visualization and insight communication.
- Working with structured datasets.
- Documenting and presenting analytical results.

---

## 👨‍💻 Author

**Tanmmay Agarwal**

B.Tech – Computer Science Engineering (AI & ML)

**Internship Organization:** Cognifyz Technologies  
**Internship Domain:** Data Science  
**Project:** Data Analytics Assignment – Level 2 & Level 3

---

*This repository contains the completed deliverables for the Cognifyz Technologies Data Science Internship assignment.*
