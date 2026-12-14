# Titanic Exploratory Data Analysis (EDA)

## Project Overview
This project explores the Titanic passenger dataset using Python to understand which factors were associated with passenger survival.

## Tools and Technologies
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Analysis Questions
1. Did women have a higher survival rate than men?
2. Did passenger class affect the survival rate?
3. Was age related to the survival rate?

## Data Cleaning
- Filled missing age values using median age grouped by passenger class and sex.
- Filled missing embarked values using the mode.
- Filled missing embark_town values using the mode.
- Removed the deck column because it had approximately 77.22% missing values.
- Identified 118 duplicate rows and retained them because they could represent different passengers.

## Key Findings
1. Female passengers had a 74.20% survival rate, compared with 18.89% for male passengers.
2. First-class passengers had the highest survival rate at 62.96%.
3. Children had the highest survival rate among the age groups at 57.97%.

## Project File
`Titanic_EDA.ipynb`

## Conclusion
Gender, passenger class, and age were associated with survival outcomes in the Titanic dataset.
