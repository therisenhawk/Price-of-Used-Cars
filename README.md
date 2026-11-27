# What Determines the Price of a Used Car?

## Project Overview

This project explores the factors associated with used-car selling prices using a dataset of vehicle listings from CarDekho. The goal is to investigate how vehicle characteristics relate to prices and to examine how well these characteristics can be used to estimate a vehicle's selling price.

The analysis includes data cleaning, exploratory data analysis, visualizations, correlation analysis and a linear regression model.

## Research Questions

- How does vehicle age relate to selling price?
- How does kilometers driven relate to selling price?
- Do selling prices differ across manufacturers?
- How do fuel type, transmission and ownership history relate to selling prices?
- To what extent can vehicle characteristics collectively help explain differences in used-car prices?

## Dataset

The dataset contains used-car listings with information about:

- Vehicle name and manufacturer
- Year of manufacture
- Selling price
- Kilometers driven
- Fuel type
- Seller type
- Transmission
- Previous owners

The original dataset contains 4,340 records. After removing exact duplicate records, the analysis was conducted on 3,577 unique observations.

## Methods

- Data cleaning and duplicate removal
- Exploratory data analysis (EDA)
- Statistical summaries and visualizations
- Feature engineering, including manufacturer extraction and vehicle age calculation
- Group comparisons using median and mean selling prices
- Correlation analysis
- Linear regression
- Model evaluation using MAE, RMSE and R²
- Comparison against a simple baseline model

## Key Findings

- Vehicle age has a moderate negative relationship with selling price. Newer vehicles generally have higher median prices.
- Kilometers driven has a negative relationship with selling price, although the linear correlation is relatively weak.
- Selling prices differ considerably across manufacturers.
- Diesel vehicles and automatic-transmission vehicles have higher median selling prices than their respective comparison categories in this dataset.
- Vehicles with more previous owners generally have lower median selling prices.
- The linear regression model explained approximately 53.8% of the variation in selling prices on the test dataset.

### Model Performance

| Metric | Linear Regression | Baseline |
|---|---:|---:|
| MAE | ₹180,195 | ₹302,131 |
| RMSE | ₹385,606 | ₹567,671 |
| R² | 0.538 | — |

The regression model outperformed the baseline in both MAE and RMSE, indicating that vehicle characteristics provide useful information for estimating used-car selling prices.

## Limitations

- The dataset may not represent the entire used-car market.
- The original dataset collection date is not established, which affects the accuracy of the calculated vehicle age.
- Important factors such as vehicle condition, accident history, location and specific model features are not included.
- Some categorical groups have very few observations.
- Selling prices are strongly right-skewed, with a small number of expensive vehicles.
- Manufacturer names were extracted from the first word of vehicle names, which may misclassify some multi-word manufacturers.
- The regression model captures broad relationships but does not account for all factors affecting individual prices.

## Tools & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Project

The complete analysis, including code, visualizations, model evaluation and conclusions, is available in the Jupyter Notebook included in this repository.
