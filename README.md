# A Data-Driven Exploration of Airbnb Pricing and Popularity in New York City

What characteristics of 2019 NYC Airbnb listings are associated with differences in price and popularity?

**Team:** Anllela Sanchez, Lakshmi Prasanna Kalahastri, Bamina Fernando

## Dataset
- `data/AB_NYC_2019.csv` - raw data, 48,895 listings and 16 columns
- Source: Kaggle, [New York City Airbnb Open Data](https://www.kaggle.com/datasets/dgomonov/new-york-city-airbnb-open-data)

## Project plan
1. Data cleaning and preprocessing
2. Exploratory data analysis (price, location, room type, reviews)
3. Regression models to predict price
4. Analysis of popularity (reviews) and subgroups (boroughs, neighborhoods)

## Data Preprocessing

The original dataset contains 48,895 Airbnb listings and 16 columns. After cleaning and preprocessing, the dataset contains 48,396 listings and 18 columns, including additional features used for analysis.

## Repository Structure

- `data/` – Raw and cleaned datasets
- `02_cleaning.ipynb` – Data cleaning and preprocessing
- `02_eda.ipynb` – Exploratory data analysis
- `Statistical_Analysis.ipynb` – Statistical analysis
- `04_model_analysis.ipynb` – Price prediction model analysis
- `airbnb_popularity_analysis using cleaned dataset.ipynb` – Popularity analysis and machine learning

## Project Objective

This project examines the factors associated with Airbnb listing prices and popularity in New York City. It combines exploratory data analysis, statistical techniques, and machine learning to identify patterns and evaluate predictive performance.

## Tools
Python (Jupyter Notebook / Google Colab), pandas, NumPy, Matplotlib, Seaborn, scikit-learn, Folium, GitHub

## Popularity Prediction Analysis

A Random Forest Regression model was developed to predict Airbnb listing popularity using monthly review rates (`reviews_per_month`).

### Model Performance

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Median Baseline | 1.031 | 1.766 | -0.223 |
| Random Forest | 0.794 | 1.240 | 0.397 |

The Random Forest model outperformed the median baseline across all three evaluation metrics.

### Important Predictive Features

The five most influential features were:
1. Availability throughout the year (0.3071)
2. Minimum nights (0.1743)
3. Longitude (0.1403)
4. Latitude (0.1281)
5. Price (0.1051)

Together, these features account for approximately 85.5% of the model's feature importance.

### Model Limitations

The model explains approximately 39.7% of the variation in monthly review rates. Predictions are less accurate for listings with higher review rates. Monthly reviews are used as a proxy for popularity and do not directly measure bookings or occupancy.

## Status
In progress. Scripts and notebooks will be added to this repository as the work is completed.
