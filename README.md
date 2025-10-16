# Health Insurance Premium Prediction using Regression Models

## Project Overview

 This project applies machine learning regression techniques to predict health insurance premiums. Based on a set of individual attributes, the goal is to build a robust regression model that can accurately estimate the medical charges a person might incur. Such a model is valuable for insurance companies in risk assessment and policy pricing, as well as for individuals seeking to understand the factors that influence their healthcare costs.

# Dataset

 The analysis is performed on the insurance.csv dataset. It comprises 6 independent variables (features) and one dependent variable (target).

# Features:

* age: Age of the primary beneficiary.

* sex: Gender of the insurance contractor.

* bmi: Body Mass Index, an indicator of body fat based on height and weight.

* children: Number of dependents covered by the health insurance policy.

* smoker: Smoking status of the individual.

* region: The beneficiary's residential area within the US.

# Target Variable:

* charges: Individual medical costs billed by the health insurance.

#How to Run This Project

* Clone the repository:

  git clone [https://github.com/YourUsername/insurance-premium-prediction.git](https://github.com/YourUsername/insurance-premium-prediction.git)

* Navigate to the project directory:

  cd insurance-premium-prediction

* Install the required libraries:

 pip install pandas numpy matplotlib seaborn scikit-learn jupyter


* Open the Jupyter Notebook:

 jupyter notebook insurance.ipynb


* Execute the cells within the notebook to see the full data analysis, model training, and evaluation pipeline.

# Modeling and Analysis Pipeline

* The insurance.ipynb notebook details the end-to-end machine learning workflow:

* Exploratory Data Analysis (EDA): In-depth investigation of the dataset to uncover patterns, feature correlations, and distributions related to the target variable, charges.

* Feature Engineering & Preprocessing: Transformation of raw data into a suitable format for modeling. This includes encoding categorical variables (e.g., one-hot encoding for sex, smoker, region) and scaling numerical features.

* Model Training: Implementation and training of various regression algorithms (e.g., Linear Regression, Random Forest Regressor, Gradient Boosting) on the processed dataset.

* Model Evaluation: Quantitative assessment of the model's predictive performance using standard regression metrics such as R-squared (R²) and Mean Squared Error (MSE).
