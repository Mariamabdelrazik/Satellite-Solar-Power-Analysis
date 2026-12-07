# Space Weather & Satellite Solar Array Telemetry Analytics

## Project Overview

This project focuses on analyzing satellite solar array power generation using satellite telemetry data and space weather measurements.

The main goal is to investigate the factors affecting solar panel performance, understand the relationship between space weather conditions and solar power generation, and develop machine learning models to predict solar power output.

## Project Objectives

- Understand and analyze satellite telemetry and space weather datasets.
- Perform data cleaning and preprocessing.
- Identify missing values, duplicates, anomalies, and timestamp inconsistencies.
- Perform Exploratory Data Analysis (EDA).
- Engineer and select meaningful features.
- Develop and compare machine learning models.
- Evaluate model performance using appropriate metrics.
- Perform statistical validation of the results.

## Datasets

The project uses two original datasets:

1. `RAW_Satellite_Power_Panel1_Panel2_May2024.csv`
2. `All_spaceweather_5M.xlsx`

The original datasets are included in `data/AD_Challenge.zip`.

### Processed and Prepared Data

- `satellite_cleaned.csv` – cleaned satellite telemetry data.
- `spaceweather_cleaned.csv` – cleaned space weather data.
- `data_quality_report.csv` – summary of data quality checks.
- `integrated_satellite_spaceweather.csv` – integrated satellite and space weather dataset.
- `Member2_Engineered_Dataset.csv` – dataset containing engineered features for analysis and modeling.

## Project Workflow

1. Data Understanding & Preparation
2. Exploratory Data Analysis (EDA)
3. Feature Engineering & Feature Selection
4. Machine Learning Model Development
5. Model Evaluation & Statistical Validation

## Machine Learning Models

The project compares three regression models:

- Linear Regression (Baseline)
- Random Forest Regressor
- XGBoost Regressor

A chronological train-validation-test split is used to respect the time-series nature of the data and reduce data leakage.

## Evaluation Metrics

The models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

Statistical tests are also used to compare model performance.

## Tools & Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- SciPy
- Statsmodels
- Jupyter Notebook

## Team Members & Responsibilities

| Member | Responsibility |
|---|---|
| Member 1 | Data Understanding & Preparation |
| Member 2 | EDA & Feature Engineering |
| Member 3 | Model Development & Evaluation |

## Repository Structure

```text
Satellite-Solar-Power-Analysis/
│
├── data/
│   ├── AD_Challenge.zip
│   ├── integrated_satellite_spaceweather.csv
│   ├── Member2_Engineered_Dataset.csv
│   └── processed/
│       ├── satellite_cleaned.csv
│       ├── spaceweather_cleaned.csv
│       └── data_quality_report.csv
│
├── notebooks/
│   ├── Data_Understanding_and_Preparation_1.ipynb
│   ├── Member_2_EDA_Feature_Engineering.ipynb
│   └── Member3_Machine_Learning_Evaluation (4).ipynb
│
├── results/
│   ├── visualizations/
│   └── model_comparison/
│       └── model_comparison.csv
│
├── presentation/
│   ├── Satellite_Solar_Power_Final_Presentation.pdf
│   └── Satellite_Solar_Power_Final_Presentation.pptx
│
├── README.md
└── requirements.txt
```

## Conclusion

This project provides an analytical and predictive approach to understanding satellite solar array performance and investigating the possible influence of space weather conditions on solar power generation.
