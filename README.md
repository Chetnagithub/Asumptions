# Asumptions
A Python project on Multiple Linear Regression Assumption Testing using Statsmodels, Seaborn, and Pandas. Covers autocorrelation, normality, linearity, homoscedasticity, and multicollinearity using statistical tests and visualizations.
# Linear Regression Assumptions 📊

Statistical Analysis and Validation of Multiple Linear Regression using Python

### 👩‍💻 About This Project

This project focuses on understanding and testing the important assumptions of Multiple Linear Regression using Python.

Linear Regression is a statistical technique used to understand the relationship between dependent and independent variables. Before interpreting a regression model, it is important to check whether the model satisfies the required statistical assumptions.

In this notebook, I use statistical tests and visualization techniques to examine regression model assumptions.

### 🎯 Project Objectives

Understand the assumptions of Multiple Linear Regression.

Evaluate regression model residuals.

Identify autocorrelation and multicollinearity.

Check normality, linearity, and homoscedasticity.

Learn statistical testing using Python libraries.

### 📚 Assumptions Covered

#### 1. Autocorrelation

Uses the Autocorrelation Function (ACF) plot.

Examines whether residuals are correlated with each other.

#### 2. Multivariate Normality / Normality of Residuals

Distribution plot (distplot).

Q-Q plot using Statsmodels.

Helps examine whether regression residuals approximately follow a normal distribution.

#### 3. Linearity

Regression plot (regplot).

Rainbow test.

Checks whether the relationship between predictors and the dependent variable is adequately represented by a linear model.

#### 4. Homoscedasticity

Goldfeld-Quandt test.

Breusch-Pagan test.

Examines whether the variance of regression residuals is constant.

#### 5. Multicollinearity

Variance Inflation Factor (VIF).

Examines correlation-related issues among independent variables.

### 🛠️ Technologies and Libraries

Python

NumPy

Pandas

Matplotlib

Seaborn

Statsmodels

### 📂 Dataset

The notebook uses the dataset:

bdi_and_screen_items.csv

The dependent variable is:

screen_weekend_1to6

The remaining columns are used as independent variables in the regression model.

### 📈 Learning Outcomes

Through this project, I practiced:

Building an Ordinary Least Squares (OLS) regression model.

Analyzing regression residuals.

Performing statistical diagnostic tests.

Understanding the importance of regression assumptions.

Calculating Variance Inflation Factor (VIF).

Using statistical visualizations to evaluate model performance.
