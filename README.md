# SalesPredictML
## Sales Forecasting and Demand Prediction Using Machine Learning

### 1. Project Overview

SalesPredictML is a machine learning project developed to predict weekly retail sales using historical sales data.

The project focuses on data cleaning, exploratory data analysis (EDA), feature engineering, model development, hyperparameter tuning and performance evaluation.

Multiple machine learning algorithms are implemented and compared to identify the most effective model for predicting weekly retail sales.

### 2. Project Objectives

- Analyze historical retail sales data.
- Identify sales trends and patterns.
- Perform data preprocessing and feature engineering.
- Develop multiple machine learning regression models.
- Compare model performance using evaluation metrics.
- Optimize Random Forest through hyperparameter tuning.
- Generate and analyze final weekly sales predictions.

### 3. Dataset

The project uses historical retail sales data containing information such as:

- Store ID
- Department ID
- Date
- Weekly Sales
- Additional engineered features

The dataset is organized inside the `data/` directory.

### 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.11 | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical computation |
| Matplotlib | Data visualization |
| Scikit-learn | Machine learning |
| XGBoost | Gradient boosting |
| Jupyter Notebook | Model development and experimentation |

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
│   ├── stores.csv
│   └── sampleSubmission.csv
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
│   ├── model_comparison.csv
│   ├── random_forest_tuning.csv
│   ├── random_forest_fair_comparison.csv
│   ├── final_random_forest_comparison.csv
│   ├── final_model_metrics.csv
│   ├── final_predictions.csv
│   └── feature_importance.csv
│
├── requirements.txt
└── README.md
```

### 6. Machine Learning Models

Five model configurations were evaluated:

1. Naive Baseline
2. Linear Regression
3. Random Forest Regressor
4. XGBoost Regressor
5. Tuned Random Forest Regressor

#### Hyperparameter Tuning

Random Forest hyperparameters were optimized by testing different configurations.

The selected configuration was:

| Parameter | Selected Value |
|---|---:|
| n_estimators | 150 |
| max_depth | 18 |
| min_samples_leaf | 2 |
| random_state | 42 |

The tuned model was trained using the complete training dataset before final test evaluation.

### 7. Model Evaluation

The models were evaluated using three standard regression metrics:

- **Mean Absolute Error (MAE):** Measures the average absolute difference between actual and predicted sales.
- **Root Mean Squared Error (RMSE):** Measures prediction error while giving greater weight to larger errors.
- **R-squared (R²):** Measures how much variation in weekly sales is explained by the model.

#### Final Model Comparison Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Naive Baseline | 1546.008 | 3431.092 | 0.975687 |
| Linear Regression | 1707.372 | 3291.116 | 0.977630 |
| Random Forest | 1352.191 | 2855.946 | 0.983155 |
| XGBoost | 1375.683 | 2886.005 | 0.982798 |
| **Tuned Random Forest** | **1330.491** | **2826.879** | **0.983496** |

### 8. Results and Conclusion

The Tuned Random Forest Regressor achieved the best overall predictive performance among the five evaluated models.

Final test performance:

- **MAE:** 1330.49
- **RMSE:** 2826.88
- **R² Score:** 0.983496

The model explains approximately 98.35% of the variation in weekly sales on the test dataset.

Hyperparameter tuning improved the Random Forest model's predictive performance compared with the original configuration.

The Actual vs Predicted Sales visualization demonstrates that the model captures the general pattern of weekly retail sales effectively.

Residual analysis also shows that most prediction errors are concentrated around zero, although some larger errors remain.

Overall, the Tuned Random Forest Regressor was selected as the final model for this project.

### 9. Installation and Setup

**Step 1: Clone the repository**

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
```

**Step 2: Navigate to the project directory**

```bash
cd my-first-repository
```

**Step 3: Install dependencies**

```bash
pip install -r requirements.txt
```

**Step 4: Launch Jupyter Notebook**

```bash
jupyter notebook
```

**Step 5: Execute notebooks in the following order**

1. `01_data_cleaning.ipynb`
2. `02_EDA.ipynb`
3. `03_feature_engineering.ipynb`
4. `04_model_training.ipynb`
5. `05_evaluation.ipynb`

### 10. Output Files

The project generates the following outputs:

| File | Description |
|---|---|
| `predictions.csv` | Predictions from the original models |
| `model_comparison.csv` | Original model performance comparison |
| `random_forest_tuning.csv` | Hyperparameter tuning results |
| `random_forest_fair_comparison.csv` | Original and tuned Random Forest comparison |
| `final_random_forest_comparison.csv` | Strict date-based validation comparison |
| `final_model_metrics.csv` | Final test evaluation metrics |
| `final_predictions.csv` | Actual sales, predicted sales and absolute errors |
| `feature_importance.csv` | Feature importance results |

### 11. Future Improvements

- Explore advanced time-series forecasting techniques.
- Experiment with additional machine learning algorithms.
- Perform more extensive hyperparameter optimization.
- Improve prediction accuracy for unusual sales patterns.
- Develop an interactive sales forecasting dashboard.
- Explore deployment using Streamlit or Flask.

---

**Project Name:** SalesPredictML

**Domain:** Machine Learning | Retail Sales Forecasting

**Programming Language:** Python

**Final Selected Model:** Tuned Random Forest Regressor

**Model Performance:** R² = 0.983496