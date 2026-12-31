# NASA Predictive Maintenance & Remaining Useful Life Prediction

### An End-to-End Machine Learning Project Using NASA C-MAPSS and XGBoost

## Project Overview

This project develops a machine learning model to predict the Remaining Useful Life (RUL) of turbofan jet engines using the NASA C-MAPSS dataset.

The goal is to estimate how many operational cycles an engine has remaining before failure, supporting predictive maintenance and data-driven maintenance planning.

## Project Objectives

- Analyse turbofan engine degradation data.
- Perform exploratory data analysis.
- Engineer time-series sensor features.
- Develop and compare machine learning models.
- Evaluate model performance using cross-validation.
- Interpret model predictions using Explainable AI.
- Evaluate the final model on NASA's official FD001 test dataset.

## Dataset

**Dataset:** NASA C-MAPSS Turbofan Engine Degradation Simulation Dataset

**Subset:** FD001

| Dataset property | Value |
|---|---:|
| Training engines | 100 |
| Training observations | 20,631 |
| Official test engines | 100 |
| Official test observations | 13,096 |
| Original columns | 26 |
| Selected sensors | 15 |
| Final model features | 109 |

The dataset contains engine operating settings and sensor measurements collected over successive operating cycles.

Dataset source: [NASA Prognostics Data Repository](https://ti.arc.nasa.gov/tech/dash/groups/pcoe/prognostic-data-repository/)

## Methodology

### 1. Data Preprocessing
- Loaded and inspected the NASA FD001 dataset.
- Checked missing values and data consistency.
- Identified six constant sensor variables.
- Selected 15 non-constant sensors.
- Calculated Remaining Useful Life.
- Applied a maximum RUL cap of 125 cycles.

### 2. Feature Engineering

Created 109 model features, including:

- Base operating settings and sensor measurements.
- Five-cycle rolling means.
- Five-cycle rolling standard deviations.
- Lag-1 features.
- Lag-2 features.
- First-order difference features.
- Twenty-cycle rolling means.

Features were calculated separately for each engine to prevent information from one engine leaking into another.

### 3. Model Development

Models investigated:

- Random Forest Regressor
- XGBoost Regressor

Experiments included:
- Group-based training and validation.
- Five-fold GroupKFold cross-validation.
- Hyperparameter comparisons.
- Residual and prediction-error analysis.
- Feature importance comparisons.

### 4. Explainable AI

Used:
- SHAP feature importance.
- Permutation feature importance.
- Built-in XGBoost feature importance.

These techniques helped investigate the influence of sensor measurements and operating cycles on model predictions.

## Cross-Validation Results

Selected baseline XGBoost model:

| Metric | Result |
|---|---:|
| Mean CV MAE | 12.0342 |
| Mean CV RMSE | 17.2678 |
| Mean CV R² | 0.8280 |

## Official NASA FD001 Test Results

The final model was trained using all 100 training engines and evaluated on NASA's official 100-engine test dataset.

### Primary evaluation: Capped RUL

| Metric | Result |
|---|---:|
| MAE | **12.5760** |
| RMSE | **17.4586** |
| R² | **0.8102** |

### Additional evaluation: Uncapped official RUL

| Metric | Result |
|---|---:|
| MAE | 13.6460 |
| RMSE | 18.6336 |
| R² | 0.7989 |

The primary evaluation uses RUL capped at 125 cycles, consistent with the model's training target. The uncapped evaluation is included for transparency.

## Technology Stack

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- XGBoost
- SHAP
- Joblib

## Project Deliverables

- Final trained XGBoost model.
- Official NASA test predictions.
- Model evaluation metrics.
- Cross-validation model comparison.
- Feature importance and residual analysis.

## Limitations

- This project focuses on NASA's FD001 subset.
- FD001 represents one operating condition and one fault mode.
- The model was trained using an RUL cap of 125 cycles.
- Results on other C-MAPSS subsets have not been established.
- Additional validation is required before real-world deployment.

## Conclusion

This project demonstrates an end-to-end predictive maintenance workflow, from raw sensor data processing and feature engineering to machine learning, explainability and official test evaluation.

The final XGBoost model achieved an MAE of 12.5760 cycles on the capped official NASA FD001 test targets.

---

**Project:** NASA Predictive Maintenance and RUL Prediction

**Development period:** 42 days

**Author:** Raghvendra Pratap Singh
