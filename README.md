# House-Price-Prediction-Using-Linear-Regression
A machine learning project that predicts house prices using Linear Regression based on area, number of bedrooms, and bathrooms. Built using Python, Pandas, Scikit-Learn, and Google Colab.
# House Price Prediction Using Linear Regression

## Project Overview

This project implements a Linear Regression model to predict house prices based on:

* Area (Square Footage)
* Number of Bedrooms
* Number of Bathrooms

The model is built using Python and Scikit-Learn in Google Colab.

## Dataset

The dataset contains the following features:

| Feature   | Description                      |
| --------- | -------------------------------- |
| Area      | Size of the house in square feet |
| Bedrooms  | Number of bedrooms               |
| Bathrooms | Number of bathrooms              |
| Price     | House price                      |

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-Learn
* Matplotlib
* Google Colab

## Project Workflow

1. Create and prepare the dataset.
2. Upload the dataset to Google Colab.
3. Load the dataset using Pandas.
4. Split the data into training and testing sets.
5. Train a Linear Regression model.
6. Predict house prices.
7. Evaluate model performance using Mean Squared Error (MSE).
8. Visualize actual vs predicted prices.

## Code Example

```python
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression

X = data[['Area', 'Bedrooms', 'Bathrooms']]
y = data['Price']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)
```

## Results

The model successfully predicts house prices based on the given features and demonstrates the use of Linear Regression for regression problems.

## Author

Supriya Gudapati
