# Sales-forecasting-system

A machine learning-based Sales Forecasting System using Walmart historical sales data. Compares Random Forest and XGBoost Regression to predict weekly sales and evaluate model performance.
# Walmart Sales Forecasting System

## Project Overview

The **Walmart Sales Forecasting System** is a machine learning project developed to predict weekly sales using historical Walmart sales data. The project analyses sales patterns and uses regression algorithms to forecast sales based on different factors.

Two machine learning algorithms, **Random Forest Regression** and **XGBoost Regression**, are implemented and compared to identify the better-performing model.

## Objectives

- Analyse historical Walmart sales data.
- Perform data cleaning and preprocessing.
- Explore sales trends and patterns through data visualization.
- Apply feature engineering to extract useful date-related features.
- Build and compare Random Forest and XGBoost regression models.
- Evaluate model performance using standard regression metrics.

## Dataset

The project uses the Walmart Sales dataset obtained from Kaggle.

The dataset contains information such as:

- Store
- Date
- Weekly Sales
- Holiday Flag
- Temperature
- Fuel Price
- Consumer Price Index (CPI)
- Unemployment

**Target Variable:** Weekly_Sales

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost

## Project Workflow

1. Dataset collection and loading.
2. Data preprocessing and cleaning.
3. Exploratory Data Analysis (EDA).
4. Outlier detection and treatment using the IQR method.
5. Feature engineering.
6. Chronological training and testing data split.
7. Model training using Random Forest and XGBoost.
8. Model evaluation and comparison.
9. Random Forest feature importance analysis.

## Machine Learning Models

**1. Random Forest Regression**

An ensemble learning algorithm that combines multiple decision trees to generate predictions.

**2. XGBoost Regression**

A gradient boosting algorithm that builds decision trees sequentially to improve prediction performance.

## Model Evaluation

The models are evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R²) Score

## Results

XGBoost performed better than Random Forest on the test dataset.

| Evaluation Metric | Random Forest | XGBoost |
|---|---:|---:|
| MAE | 115,692.16 | **95,320.02** |
| MSE | 3.83 × 10¹⁰ | **1.51 × 10¹⁰** |
| RMSE | 195,647.32 | **122,711.86** |
| R² Score | 0.8656 | **0.9471** |

Based on the evaluation results, **XGBoost Regression was selected as the better-performing model**, achieving an R² score of 0.9471.

## Repository Structure

```text
Sales-forecasting-system/
│
├── README.md
├── Walmart.csv
└── Walmart_Sales_Forecast_Project (2).ipynb
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/CODER-ITISHREE/Sales-forecasting-system-.git
```

2. Open the project folder.

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

4. Open the Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Walmart_Sales_Forecast_Project (2).ipynb` and run the cells.

## Future Scope

- Integrate updated sales data for more recent forecasting.
- Develop a user-friendly interface for sales prediction.
- Explore additional machine learning models.
- Extend forecasting to support inventory and business planning.

## Conclusion

This project demonstrates the application of machine learning techniques to historical retail sales data. By comparing Random Forest and XGBoost Regression, the project identifies XGBoost as the better-performing model on the test dataset.

## Author

**ITISHREE**

GitHub: [CODER-ITISHREE](https://github.com/CODER-ITISHREE)
