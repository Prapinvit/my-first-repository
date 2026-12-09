
# SalesPredictML
## Sales Forecasting and Demand Prediction Using Machine Learning

### 1. Project Overview

SalesPredictML is a machine learning project designed to predict weekly retail sales using historical sales data.

The project explores data cleaning, exploratory data analysis, feature engineering, model training and evaluation to identify an effective approach for sales forecasting.

### 2. Project Objectives

- Analyze historical retail sales data.
- Identify sales trends and patterns.
- Perform data preprocessing and feature engineering.
- Train and compare multiple machine learning models.
- Evaluate model performance using regression metrics.
- Generate weekly sales predictions.

### 3. Dataset

The project uses retail sales data containing information such as:

- Store
- Department
- Date
- Weekly Sales
- Additional engineered features

The dataset is organized inside the `data/` directory.

### 4. Technologies Used

- Python 3.11
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- Jupyter Notebook

### 5. Project Structure

```text
SalesPredictML/
│
├── data/
│   ├── cleaned_data.csv
│   ├── features.csv
│   ├── processed_data.csv
│   ├── train.csv
│   ├── test.csv
│   └── README.md
│
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_EDA.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_model_training.ipynb
│   └── 05_evaluation.ipynb
│
├── results/
│   ├── predictions.csv
│   └── model_comparison.csv
│
├── requirements.txt
└── README.md
```

### 6. Machine Learning Models

Four approaches were evaluated:

1. Naive Baseline
2. Linear Regression
3. Random Forest Regressor
4. XGBoost Regressor

### 7. Model Evaluation

The models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

#### Model Comparison Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Naive Baseline | 1618.053 | 3623.374 | 0.973 |
| Linear Regression | 1967.350 | 3701.861 | 0.972 |
| Random Forest | 1642.227 | 3504.758 | 0.975 |
| XGBoost | 2401.449 | 4585.353 | 0.957 |

### 8. Results and Conclusion

Random Forest achieved the highest R² score of 0.975 and the lowest RMSE of 3504.758 among the trained machine learning models.

The Naive Baseline also achieved competitive performance, demonstrating the predictive value of historical weekly sales.

Based on the evaluation, Random Forest provided the strongest overall performance among the trained machine learning models.

### 9. Installation and Setup

Clone the repository:

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

Navigate to the project directory:

```bash
cd my-first-repository
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Run the notebooks in the following order:

1. Data Cleaning
2. Exploratory Data Analysis
3. Feature Engineering
4. Model Training
5. Model Evaluation

### 10. Output Files

The following files are generated:

- `predictions.csv` – Actual sales and model predictions.
- `model_comparison.csv` – Performance comparison of all models.

### 11. Future Improvements

- Explore advanced time-series forecasting techniques.
- Perform hyperparameter optimization.
- Improve prediction accuracy.
- Develop an interactive sales forecasting dashboard.

---

**Project:** SalesPredictML

**Domain:** Machine Learning | Retail Sales Forecasting
