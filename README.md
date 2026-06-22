# House Price Prediction Using Machine Learning

## Project Overview

This project focuses on predicting house sale prices using machine learning regression techniques. The workflow includes data preprocessing, feature engineering, model training, evaluation, and comparison of multiple regression models to identify the best-performing model.

## Dataset

**Dataset:** House Prices - Advanced Regression Techniques

**Source:**
https://www.kaggle.com/c/house-prices-advanced-regression-techniques

The dataset contains information about residential properties, including area, quality, year built, garage details, basement features, and other factors that influence house prices.

## Objectives

* Load and explore the dataset
* Handle missing values and preprocess data
* Encode categorical variables
* Perform feature engineering using correlation analysis
* Train multiple regression models
* Evaluate model performance using regression metrics
* Select the best model for house price prediction

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

## Data Preprocessing

The following preprocessing steps were performed:

* Checked for missing values
* Handled missing data using median and mode imputation
* Removed irrelevant columns
* Converted categorical variables using one-hot encoding (`pd.get_dummies()`)
* Split the dataset into training and testing sets using an 80:20 ratio

## Feature Engineering

Correlation analysis was performed to identify features that have a strong relationship with the target variable (`SalePrice`).

Important features such as:

* OverallQual
* GrLivArea
* GarageCars
* TotalBsmtSF

showed strong correlations with house prices and were considered significant predictors.

## Models Trained

Three regression models were trained and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor

## Evaluation Metrics

The models were evaluated using:

* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)
* R² Score

A comparison table was created to compare the performance of all three models.

## Best Model

The **Random Forest Regressor** achieved the best overall performance based on evaluation metrics and was selected as the final model for house price prediction.

A residual plot was used to analyze prediction errors and assess model performance.

## Project Files

* `house_price_prediction.ipynb` — Complete Google Colab notebook
* `README.md` — Project documentation

## Author

**Prasanna V**



## Conclusion

This project demonstrated the complete machine learning workflow for a regression problem. Data preprocessing and feature engineering improved data quality and model performance. Three regression models were trained and evaluated using MAE, RMSE, and R² Score. Random Forest Regressor achieved the best results and was selected as the final model. The project highlights the effectiveness of machine learning techniques in predicting house sale prices.
