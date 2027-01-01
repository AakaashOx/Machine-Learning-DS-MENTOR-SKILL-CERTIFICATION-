# Regularized EV Price Prediction using Ridge Regression

## 1. Project Overview
This project predicts Indian Electric Vehicle prices using Ridge Regression. Regularization is used to control overfitting and improve model performance.

## 2. Dataset
- **Dataset:** Indian Electric Vehicle Dataset
- **Records:** 27
- **Input Features:** Brand, Range, Power and Battery
- **Target Variable:** Price

## 3. Graph and Visualization

### Actual vs Predicted EV Prices

![EV Price Prediction](ev_price_prediction.png)

## 4. Results and Evaluation

| Evaluation Metric | Training Result | Testing Result |
|---|---|---|
| MAE | 4.2928439146465465 | 9.912133795452759 |
| RMSE | 5.571162146185721 | 11.311938897258582 |
| R² Score | 0.9266187323156218 | 0.7562352863937412 |

Different alpha values were tested to understand the effect of regularization on model performance.

## 5. Short Project Report
The Indian Electric Vehicle dataset was used to predict vehicle prices based on brand and vehicle specifications. Missing values were handled, categorical variables were encoded, and input features were standardized. A Ridge Regression model was trained and evaluated using MAE, RMSE and R² score. Different alpha values were compared to understand how regularization controls overfitting.

## 6. Technologies Used
Python, Pandas, NumPy, Matplotlib and Scikit-learn.

## 7. Conclusion
Ridge Regression demonstrates how regularization can help control model complexity and improve vehicle price prediction.
