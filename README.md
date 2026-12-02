# Implementation-of-Decision-Tree-Regressor-Model-for-Predicting-the-Salary-of-the-Employee

## AIM:
To write a program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.

## Equipments Required:
1. Hardware – PCs
2. Anaconda – Python 3.7 Installation / Jupyter notebook

## Algorithm
### Step 1: Load and Explore the Dataset
- Import the dataset using a data analysis library.
- Display the first few rows to understand the structure.
- Check for missing values and basic data types using info methods.

---

### Step 2: Preprocess the Data
- Convert categorical variables (e.g., Position) into numeric form using encoding (e.g., Label Encoding).
- Split the data into:
  - **Features (X)** – Independent variables like Position, Level
  - **Target (y)** – Dependent variable like Salary

---

### Step 3: Split the Data and Train the Model
- Split the dataset into training and testing sets (e.g., 80% train, 20% test).
- Initialize and train a **Decision Tree Regressor** using the training data.

---

### Step 4: Make Predictions and Evaluate the Model
- Predict the output for the test set using the trained model.
- Evaluate the model’s performance using:
  - **Mean Squared Error (MSE)**
  - **Root Mean Squared Error (RMSE)**
  - **R² Score (Coefficient of Determination)**
- Use the trained model to make predictions on new/unseen data points.

---


## Program:
```python
/*
Program to implement the Decision Tree Regressor Model for Predicting the Salary of the Employee.
Developed by: Srimeganathan S
RegisterNumber:  212224230273
*/
```
```python
import pandas as pd
df=pd.read_csv("Salary.csv")
df.head()

df.info()

df.isnull().sum()
