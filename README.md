# machine_learning_project
# Apartment Rental Price Prediction

## Overview

This project was completed as a homework assignment for my 
Master's in Data Science coursework. The objective is to 
develop a machine learning workflow to predict apartment 
rental prices using data preprocessing pipelines and 
regression models.

## Dataset

The dataset contains 10,000 apartment rental listings with 
10 original columns, including:

- Latitude and longitude
- Number of bedrooms and bathrooms
- Square footage
- Photo availability
- Pet policies
- Rental price (target variable)

## Project Workflow

1. Import and explore the dataset.
2. Remove unnecessary features.
3. Split the data into 80% training and 20% testing sets.
4. Perform exploratory data analysis and visualization.
5. Create numerical and categorical preprocessing pipelines.
6. Handle missing values, scale numerical features, and 
   encode categorical variables.
7. Train Linear Regression and Random Forest models.
8. Evaluate models using 10-fold cross-validation.
9. Evaluate the final model on the test dataset.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Model Performance

Model performance was evaluated using Root Mean Squared 
Error (RMSE).

| Model | Mean Cross-Validation RMSE |
|---|---:|
| Linear Regression | $889.86 |
| Random Forest Regression | $692.76 |

The Random Forest model reduced the average cross-validation 
RMSE by approximately 22.15% compared to Linear Regression.

**Final Random Forest Test RMSE: $464.09**

## Files

- `pipeline_project.ipynb` - Jupyter Notebook containing 
  the completed assignment.
- `apartments_for_rent.csv` - Dataset required to run 
  the notebook.

## Conclusion

This assignment demonstrates the use of machine learning 
preprocessing pipelines, feature transformation, regression 
models, cross-validation, and model evaluation. Random Forest 
Regression performed better than Linear Regression for 
predicting apartment rental prices.

## Author

Kendall Niles

Master's in Data Science | Graduate Coursework
