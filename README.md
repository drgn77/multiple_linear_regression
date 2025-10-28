# 📘 Multiple Linear Regression – 50 Startups

This project trains and evaluates a Multiple Linear Regression model to predict company profit based on R&D Spend, Administration Spend, Marketing Spend, and State.

The project was created **for learning purposes** as part of my Machine Learning practice.

## 🔄 Workflow
1. Load the dataset (`50_Startups.csv`)
2. Split features (`X`) and target (`y`)
3. Encode the categorical `State` column using `OneHotEncoder`
4. Split the data into training and test sets (`train_test_split`)
5. Train a `LinearRegression` model
6. Predict profit on the test set and compare it to the real values
7. Evaluate performance using:
   - **R² score** – how well the model explains the variance (closer to 1 is better)
   - **MSE** – mean squared error (lower is better)
8. Save the trained model with `joblib` to `models/linear_regression_model.pkl`
9. Visualize `Actual vs Predicted` profit using matplotlib

## 🧠 Tech Stack
- Python  
- pandas, numpy, matplotlib  
- scikit-learn (OneHotEncoder, LinearRegression, metrics)  
- joblib

## 📦 Output
- Printed table of `[predicted_profit, actual_profit]`
- R² and MSE scores for the model
- Saved model file in `models/linear_regression_model.pkl`
- Scatter plot showing how close predictions are to real profits