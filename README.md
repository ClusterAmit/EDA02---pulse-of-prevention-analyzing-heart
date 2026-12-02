# Pulse of Prevention: Analyzing Heart Health for Better Outcomes

## Project Overview
This project explores a heart health dataset using Python. The goal is to understand patient information, examine possible heart disease risk factors, and identify patterns in the data.

## Tools and Libraries
- Python
- Pandas
- Matplotlib

## Dataset
The project uses `heart.csv`, which contains patient information and clinical measurements, including:
- Age and sex
- Chest pain type
- Resting blood pressure and cholesterol
- Fasting blood sugar
- Maximum heart rate
- Exercise-induced angina
- Other ECG-related measurements
- Heart disease outcome (`target`)

## Analysis Covered

### Basic-Level Analysis
1. Average age of patients
2. Gender distribution
3. Average resting blood pressure
4. Number of patients with fasting blood sugar above 120 mg/dl
5. Different chest pain types
6. Maximum heart rate
7. Percentage of patients with exercise-induced angina
8. Average cholesterol level
9. Number of patients with resting ECG result equal to 2
10. Distribution of major vessels

### Medium-Level Analysis
11. Correlation between age and cholesterol
12. Chest pain types across age groups
13. Maximum heart rate by exercise-induced angina
14. Average resting blood pressure by gender
15. Relationship between fasting blood sugar and heart disease
16. Major vessels in relation to heart disease
17. Average oldpeak by chest pain type
18. Thal types among patients with heart disease
19. Common combinations of risk factors
20. Comparison of clinical measurements between patients with and without heart disease

### Advanced-Level Analysis
21. Explore age, cholesterol and blood pressure together
22. Identify variables with the strongest correlation with heart disease
23. Compare slope values across chest pain types

## How to Run the Project

1. Download or clone this repository.
2. Keep `heart.csv` in the project folder, or update the file path in the notebook.
3. Install the required libraries:

   ```bash
   pip install pandas matplotlib jupyter
   ```

4. Open the notebook:

   ```bash
   jupyter notebook
   ```

5. Run the cells in `EDA02 - pulse-of-prevention-analyzing.ipynb` from top to bottom.

## Key Learning
This project provides practice with:
- Loading and exploring a CSV dataset
- Descriptive statistics
- Filtering and grouping data
- Counting categories with `value_counts()` and `crosstab()`
- Correlation analysis
- Creating charts using Matplotlib

## Note
This is an educational exploratory data analysis project. The findings show patterns and associations in the dataset and should not be used for medical diagnosis or treatment.
