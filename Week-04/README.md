Week 4: Regularized Price Prediction Using Ridge Regression
Objective
Predict the prices of electric vehicles in India using Ridge Regression (L2 regularization), and study how the alpha value affects performance.

Dataset
Name: Indian Electric Vehicle Dataset
Source: Kaggle
File: ev_car_India_dataset.csv
Size: 26 rows, 6 columns
Columns: Brand, Model, Price, Range, Power, Battery
Target: Price
Files
File	Description
Week4_Ridge_Regression.ipynb	Notebook with code and outputs
ev_car_India_dataset.csv	Dataset
README.md	Project description
Implementation
Loaded the dataset and checked its shape, information and descriptive statistics.
Checked for missing values and duplicates (none found).
One-hot encoded Brand and Model, giving 39 input features.
Split the data into 80% training and 20% testing (random_state=42).
Standardized the features with StandardScaler, fitted on training data only.
Trained Ridge Regression with alpha=1.0.
Compared alpha values 0.01, 0.1, 1, 10 and 100.
Plotted alpha against the evaluation metrics, and actual against predicted price.
Results
Test performance:

Alpha	MAE	R²
0.01	11.32	0.574
0.1	11.31	0.574
1	11.19	0.574
10	11.30	0.551
100	16.32	0.321
Training performance at alpha=1: MAE 0.37, R² 0.999.

Interpretation
The large gap between training R² (0.999) and test R² (0.574) shows that the model is overfitting.
Alpha values from 0.01 to 1 give similar test results. Alpha 1 has the lowest test MAE.
At alpha 100 the model is over-regularized and test performance drops.
The dataset is very small (6 test rows), so these results may change with a different split.
Tools
Python, Pandas, NumPy, Matplotlib, Scikit-learn, Jupyter Notebook

How to Run
Keep the CSV in the same folder as the notebook, then run all cells.
