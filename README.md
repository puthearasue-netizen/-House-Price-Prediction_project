# -House-Price-Prediction_project
This project predicts California housing prices using machine learning regression models. Three algorithms—Linear Regression, Decision Tree Regressor, and Random Forest Regressor—are implemented and compared using MAE, RMSE, and R² Score to identify the best-performing model.
House Price Prediction Using Machine Learning
Project Overview
This project focuses on predicting house prices using Machine Learning regression algorithms.

The project compares three different regression models:

Linear Regression
Decision Tree Regressor
Random Forest Regressor
The models are evaluated using MAE, RMSE, and R² Score to determine which model provides the best prediction performance.

Dataset
Dataset: House Prices - Advanced Regression Techniques

The dataset contains different features related to houses, such as:

Overall Quality
Ground Living Area
Total Basement Area
First Floor Area
Second Floor Area
Garage Area
Year Built
Target Variable:

SalePrice
Machine Learning Algorithms
1. Linear Regression
Linear Regression was used as a baseline model.

It attempts to find a linear relationship between house features and house prices.

2. Decision Tree Regressor
Decision Tree Regressor was used to model nonlinear relationships between housing features and prices.

GridSearchCV was used to find the best hyperparameters.

3. Random Forest Regressor
Random Forest combines multiple decision trees to improve prediction accuracy and reduce overfitting.

GridSearchCV was used to find the best hyperparameters.

Model Evaluation
The models were evaluated using:

MAE (Mean Absolute Error)
RMSE (Root Mean Squared Error)
R² Score (R-squared)
The best-performing model is selected based on:

Lowest MAE
Lowest RMSE
Highest R² Score
Results
Model	MAE	RMSE	R² Score
Linear Regression	18171.39	28676.73	0.8928
Decision Tree	27507.24	41461.23	0.7759
Random Forest	17631.67	28889.82	0.8912
Based on the results, Linear Regression achieved the highest R² Score and the lowest RMSE, while Random Forest achieved the lowest MAE.

Therefore, the performance of the models is very close, and the final model selection depends on the evaluation metric used.

Requirements
The following Python libraries are required:

pandas
numpy
matplotlib
seaborn
scikit-learn
Install the required libraries using:

pip install -r requirements.txt
