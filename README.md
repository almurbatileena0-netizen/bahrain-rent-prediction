# Bahrain Rental Price Prediction

## Project Overview

This project was developed as part of the General Assembly Data Science Bootcamp Kaggle competition. The objective is to predict monthly residential rental prices in Bahrain using machine learning.

## Dataset

The dataset contains:

- 27,763 training records
- 6,941 testing records
- Property characteristics, geographical information, amenities and real estate listing details

The target variable is monthly rent in Bahraini Dinars (BHD).

## Project Workflow

1. Data cleaning and preprocessing
2. Exploratory data analysis (EDA)
3. Feature selection and engineering
4. Model training and evaluation
5. Hyperparameter optimisation
6. Ensemble learning
7. Kaggle submission

## Machine Learning Models

The following models were explored throughout the project:

- Linear Regression
- Ridge Regression
- Lasso Regression
- Elastic Net
- K-Nearest Neighbours (KNN)
- Random Forest
- Gradient Boosting
- Voting Regressor

## Feature Engineering

Several techniques were investigated to improve model performance, including:

- Log transformation
- Categorical feature encoding
- Property type and bedroom interactions
- Location and property type interactions
- Agency and location interactions
- Agent ID as a categorical feature

## Model Performance

Mean Absolute Error (MAE) is the primary evaluation metric for the competition.

| Model | Validation MAE (BHD) |
|---|---:|
| Initial Ridge | 115.91 |
| Initial KNN | 111.57 |
| Ridge with interaction features | 110.09 |
| Voting (Ridge + KNN) | 105.40 |
| Random Forest | 105.63 |
| Voting (3 models) | 103.74 |
| Voting (4 models) | 103.25 |
| Ridge with additional features | 107.48 |
| Updated Voting Regressor | **102.51** |

**Recorded Kaggle Score:** 101.16 MAE

The best-performing validation model combines Ridge, KNN, Random Forest and Gradient Boosting through a Voting Regressor.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Git and GitHub
- Kaggle

## Conclusion

The project demonstrates how data preprocessing, feature engineering and ensemble learning can improve rental price predictions. Multiple modelling approaches were evaluated to identify the most effective model based on MAE.

## Author

Leena Almurbati

General Assembly Data Science Bootcamp
