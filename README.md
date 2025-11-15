# 📘 Multiple Linear Regression Module

This repository contains a Jupyter Notebook implementing **Multiple Linear Regression** using Python.  
The project demonstrates how to build, train, evaluate, and visualize a regression model using **housing.csv**, a dataset containing various features related to housing prices.

---

## 🚀 Project Overview

Multiple Linear Regression (MLR) is a supervised learning technique used to predict a continuous target variable based on multiple input features.  
This notebook walks through a complete end-to-end workflow including:

- Importing and exploring the dataset  
- Data preprocessing  
- Exploratory Data Analysis (EDA)  
- Building a Multiple Linear Regression model  
- Evaluating performance  
- Visualizing results  
- Interpreting coefficients  

---

## 📂 Files in This Project

| File | Description |
|------|-------------|
| **multiple LR module.ipynb** | Jupyter Notebook with implementation of Multiple Linear Regression |
| **housing.csv** | Dataset containing housing features and target values |

---

## 🛠️ Tech Stack

- **Python**
- **NumPy**
- **Pandas**
- **Matplotlib / Seaborn**
- **scikit-learn**
- **Jupyter Notebook**

---

## 📊 Workflow Summary

### 1. **Load Dataset**
The project uses **housing.csv**, which includes columns such as:
- Area  
- Bedrooms  
- Age  
- Price (Target Variable)  
*(Actual features may vary based on your dataset)*

Data is imported using:
```python
import pandas as pd
df = pd.read_csv("housing.csv")
