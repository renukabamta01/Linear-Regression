# Medical Insurance Cost Prediction Using Linear Regression

## Project Overview

This project focuses on predicting individual medical insurance charges using Machine Learning.

A Linear Regression model is developed to estimate insurance costs based on different personal and lifestyle factors such as age, gender, BMI, number of children, smoking habits, and region.

The project covers the complete Machine Learning workflow, including data preprocessing, exploratory data analysis, feature engineering, model training, evaluation, and prediction on new data.

## Dataset Information

The dataset contains 1,338 records and 7 columns.

**Features:**
- `age` – Age of the individual.
- `sex` – Gender of the individual.
- `bmi` – Body Mass Index.
- `children` – Number of children/dependents.
- `smoker` – Smoking status.
- `region` – Residential region.
- `charges` – Individual medical insurance charges (Target Variable).

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- SciPy
- Jupyter Notebook

## Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Duplicate Removal
3. Exploratory Data Analysis (EDA)
4. Outlier Detection Using IQR
5. Categorical Feature Encoding using One-Hot Encoding
6. Feature and Target Separation
7. Train-Test Split (80:20)
8. Feature Scaling using StandardScaler
9. Model Building using Linear Regression
10. Ridge and Lasso Regression Comparison
11. Model Evaluation using R² Score and RMSE
12. Residual Analysis
13. Multicollinearity Detection using VIF
14. Actual vs Predicted Analysis
15. Prediction on New Data

## Models Implemented

- Linear Regression
- Ridge Regression
- Lasso Regression

## Model Performance

The Linear Regression model achieved the following results:

| Evaluation Metric | Result |
|---|---:|
| R² Score | 0.8069 |
| RMSE | 5956.34 |

The model explains approximately 80.69% of the variation in insurance charges on the test dataset.

## Key Insights

- Smoking status has a strong positive relationship with insurance charges.
- Age and BMI are important factors associated with insurance costs.
- The Linear Regression model achieved an R² score of approximately 0.81.
- Ridge and Lasso Regression were also evaluated for comparison.
- VIF analysis showed no concerning multicollinearity among the encoded features.

## Project Files

- `Linear Regression Assignment.ipynb` – Complete implementation and analysis.
- `insurance.csv` – Dataset used for training and evaluation.

## How to Run

1. Clone this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn statsmodels scipy jupyter
```

3. Keep `insurance.csv` in the same directory as the notebook.
4. Open the notebook:

```bash
jupyter notebook
```

5. Run the cells sequentially.

## Conclusion

This project demonstrates how Linear Regression can be used to predict medical insurance charges using personal and lifestyle-related features.

It also provides practical experience in data preprocessing, feature engineering, model evaluation, regression diagnostics, and interpreting model coefficients.

**Note:** This is an educational Machine Learning project and its predictions should not be treated as actual insurance quotations.
