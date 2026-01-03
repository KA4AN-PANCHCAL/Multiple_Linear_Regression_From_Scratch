# Multiple_Linear_Regression_From_Scratch

Project Overview


This project consists of two Jupyter notebooks focused on Linear Regression implementation and data visualization.

1. Scratch_code.ipynb


This notebook demonstrates the manual implementation of a Linear Regression model.

Dataset: Uses the Scikit-learn "Diabetes" dataset.

Key Component: Features a custom class MeraLR that implements the fit and predict methods from scratch using the Normal Equation (matrix inversion).

Comparison: Includes a section to compare the results of this custom implementation against Scikit-learn's built-in LinearRegression library.

2. Visualization.ipynb


This notebook focuses on generating synthetic regression data and creating interactive 3D visualizations.

Data Generation: Creates a synthetic dataset using make_regression with two features and one target variable.

Visualization: Utilizes Plotly Express and Plotly Graph Objects to generate an interactive 3D scatter plot of the data points.

Evaluation: Imports standard metrics like Mean Absolute Error (MAE), Mean Squared Error (MSE), and R² score for future model evaluation.


Dependencies


numpy

pandas

scikit-learn

plotly
