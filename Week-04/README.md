#  Electric Vehicle Price Prediction – India

##  Project Overview

This project focuses on predicting the prices of Electric Vehicles (EVs) in India using Machine Learning techniques. It uses vehicle specifications such as brand, model, driving range, power, and battery capacity to analyze and predict EV prices.

The project implements **Ridge Regression**, a regularized Linear Regression algorithm, to build a predictive model and evaluate its performance using different evaluation metrics.

##  Problem Statement

The Electric Vehicle market in India is growing rapidly. Understanding EV prices based on their specifications can help analyze the relationship between vehicle features and pricing.

The objective of this project is to develop a Machine Learning model that predicts the price of electric vehicles based on their available features.

##  Project Objectives

- Analyze the Electric Vehicle dataset.
- Perform data cleaning and preprocessing.
- Identify important features related to EV prices.
- Apply Machine Learning using Ridge Regression.
- Evaluate model performance using MAE, RMSE, and R² Score.
- Compare different alpha values to understand model performance.

##  Dataset Description

**Dataset Name:** `ev_car_India_dataset.csv`

The dataset contains 26 records and 6 columns.

| Column | Description |
|---|---|
| Brand | Electric vehicle manufacturer |
| Model | Electric vehicle model name |
| Price | Price of the electric vehicle |
| Range | Driving range of the vehicle |
| Power | Power of the vehicle |
| Battery | Battery capacity of the vehicle |

##  Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn

##  Machine Learning Algorithm

**Ridge Regression**

Ridge Regression is a regularized version of Linear Regression that helps reduce overfitting by adding a penalty to large model coefficients.

In this project, Ridge Regression is used to predict electric vehicle prices.

##  Project Workflow

1. Import required Python libraries.
2. Load the EV dataset using Pandas.
3. Explore the dataset using `head()`, `shape()`, `info()`, and `describe()`.
4. Check missing values and duplicate records.
5. Perform categorical data encoding using `pd.get_dummies()`.
6. Separate input features (X) and target variable (y).
7. Split the dataset into training and testing sets.
8. Apply feature scaling using StandardScaler.
9. Train the Ridge Regression model.
10. Generate price predictions.
11. Evaluate model performance.
12. Compare different alpha values.
13. Visualize model performance using Matplotlib.

##  Model Evaluation Metrics

The model performance is evaluated using the following metrics:

- **MAE (Mean Absolute Error):** Measures the average absolute difference between actual and predicted prices.
- **RMSE (Root Mean Squared Error):** Measures prediction errors with greater emphasis on larger errors.
- **R² Score:** Measures how well the model explains variations in the target variable.

##  Alpha Parameter Comparison

Different alpha values are tested to understand the performance of Ridge Regression.

Alpha values used:

`0.01, 0.1, 1, 10, 100`

The project visualizes:

- Alpha vs R² Score
- Alpha vs RMSE
- Alpha vs MAE

These visualizations help compare the model's performance under different regularization strengths.

##  Project Structure

```text
EV-Car-Price-Prediction/
│
├── ev_car_India_dataset.csv
│
├── Ml Week-04.ipynb
│
└── README.md
```

##  How to Run the Project

**Step 1:** Clone the repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2:** Open the project folder.

```bash
cd EV-Car-Price-Prediction
```

**Step 3:** Install the required libraries.

```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

**Step 4:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 5:** Open `Ml Week-04.ipynb` and run the cells.

##  Future Enhancements

- Increase the size of the dataset.
- Explore additional Machine Learning algorithms.
- Improve prediction accuracy.
- Build an interactive EV price prediction application.
- Add more vehicle specifications for better analysis.

##  Conclusion

This project demonstrates how Machine Learning can be applied to Electric Vehicle price prediction using Ridge Regression. It includes data exploration, preprocessing, model training, evaluation, and visualization.

The project provides practical experience in applying Python and Machine Learning techniques to a real-world dataset.

---

**Developed as part of Machine Learning – Week 04 Project.**
