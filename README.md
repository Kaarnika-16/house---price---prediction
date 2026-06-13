# House Price Prediction

Predicted California house prices by building and comparing two machine learning 
models — Linear Regression and Random Forest Regressor.

## Results
| Model              | R² Score | MSE  |
|--------------------|----------|------|
| Linear Regression  | 0.58     | 0.56 |
| Random Forest      | 0.81     | 0.26 |

Random Forest improved prediction accuracy by ~40% over Linear Regression.

## What This Project Covers
- Exploratory Data Analysis (EDA) on 20,640 real California housing samples
- Feature correlation analysis using a heatmap to identify key price drivers
- Built and compared two regression models
- Evaluated models using R² Score and Mean Squared Error (MSE)
- Visualized Actual vs Predicted prices and model comparison chart

## Dataset
California Housing Dataset — built into Scikit-learn  
20,640 samples | 8 features (median income, house age, rooms, location, etc.)

## Tools & Libraries
Python | Scikit-learn | Pandas | NumPy | Matplotlib | Seaborn

## Key Takeaway
Median income was the strongest predictor of house prices based on correlation 
analysis. Random Forest captured non-linear relationships that Linear Regression 
couldn't, resulting in significantly better performance.
