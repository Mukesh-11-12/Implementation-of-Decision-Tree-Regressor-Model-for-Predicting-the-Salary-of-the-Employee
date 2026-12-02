# Implementation-of-Decision-Tree-Regressor-Model-for-Predicting-the-Salary-of-the-Employee
## AIM:
To write a program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
1.Start by importing the required libraries and loading the employee dataset.
2.Preprocess the dataset by converting categorical data into numerical values and splitting it into training and testing data.
3.Create and train the Decision Tree Classifier model using the training dataset.
4.Predict whether employees will stay or leave and evaluate the model using accuracy and confusion matrix.

## Program:
```
/*
Program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.
Developed by: MUKESH D
RegisterNumber:212224040204
import pandas as pd
import matplotlib.pyplot as plt
from google.colab import files
from sklearn.tree import DecisionTreeRegressor, plot_tree
from sklearn.metrics import mean_squared_error, r2_score

data = pd.read_csv('/content/Salary.csv')


print(data.head())

X = data[['Level']]
y = data['Salary']

model = DecisionTreeRegressor(random_state=42)

model.fit(X, y)

y_pred = model.predict(X)

print("Actual Salary:", y.values)
print("Predicted Salary:", y_pred)

print("Mean Squared Error:", mean_squared_error(y, y_pred))
print("R2 Score:", r2_score(y, y_pred))

new_employee = pd.DataFrame({'Level': [6]})
prediction = model.predict(new_employee)

print("Predicted Salary:", prediction[0])

plt.figure(figsize=(12, 6))
plot_tree(model, feature_names=['Level'],
          filled=True, rounded=True)
plt.show()

plt.scatter(X, y, color='blue', label='Actual Salary')
plt.plot(X, y_pred, color='red', label='Predicted Salary')
plt.xlabel('Employee Level')
plt.ylabel('Salary')
plt.legend()
plt.show()
*/
```

## Output:
<img width="1920" height="1020" alt="Screenshot 2026-11-17 091031" src="https://github.com/user-attachments/assets/56eb0a8a-f7d9-461e-b0ac-3ca4aecce884" />
<img width="1920" height="1020" alt="Screenshot 2026-11-17 091040" src="https://github.com/user-attachments/assets/fc065af6-2cc4-4c8c-ada8-08e77a7d74a2" />
<img width="1920" height="1020" alt="Screenshot 2026-11-17 091051" src="https://github.com/user-attachments/assets/9478d028-817e-47b2-b2d1-5dc1612de50f" />

## Result:
Thus the program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee is written and verified using python programming.
