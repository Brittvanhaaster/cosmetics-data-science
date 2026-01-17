# Cosmetics Data Science Project

## Project Overview
This project explores a real-world cosmetics dataset to understand the
relationship between product characteristics, pricing, ingredients,
and customer ratings. The goal is to build a transparent and interpretable
machine learning pipeline from raw data to model evaluation.

## Dataset
The dataset contains 1,472 cosmetic products with attributes such as:
- Product category and brand
- Price and rating
- Ingredient lists
- Skin type suitability indicators

Each row represents a single cosmetic product.

## Project Structure
- `01_data_inspection.ipynb` – Initial data exploration and quality assessment
- `02_data_cleaning.ipynb` – Data validation and preprocessing decisions
- `03_exploratory_data_analysis.ipynb` – Exploratory data analysis and insights
- `04_feature_engineering.ipynb` – Feature creation and validation
- `05_modeling.ipynb` – Baseline and improved classification models

## Key Insights
- Product prices are heavily right-skewed, with most products in lower price ranges
- Ratings show a ceiling effect, with the majority of products rated highly
- Price alone does not strongly correlate with product rating
- Product category influences rating variability
- Class imbalance significantly affects model performance

## Feature Engineering
Key engineered features include:
- Ingredient count as a proxy for formulation complexity
- Skin type coverage as a measure of product versatility
- Binary target variable indicating high-rated products (rating ≥ 4.0)

## Modeling
A logistic regression model was used to predict whether a product is high-rated.
Due to class imbalance, a baseline model predicted only the majority class.
Applying class weighting improved recall for low-rated products at the cost of
overall accuracy, resulting in a more balanced and informative model.

## Technologies Used
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

## What I Learned
- How to structure a complete data science project
- The importance of data inspection and validation before modeling
- How class imbalance impacts classification models
- How to int
