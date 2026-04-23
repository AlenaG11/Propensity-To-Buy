# Propensity To Buy Model

## Objective
Score for customers to reflect the probability of making a purchase within a two-month timeframe

## Purpose
To identify customers most likely to make a purchase in the next 60 days, optimize marketing strategies, and ensure efficient marketing spending.

## Methodology:  
Utilizing a comprehensive dataset of sales from January 1, 2022, to February 28, 2023, plus 3 years of data lapsed customers, deploy multiple experiments and algorithms to develop an XGBoost model for predicting customer purchase propensity.

## Dataset
The available dataset contained 2,559,922 Records with 104 Data Fields

## Model 
The model chosen was the BayesSearch optimization algorithm with XGBoost classifier as estimator, with five (5) cross validation runs.

The model focused on crucial parameters such as scale_pos_weight for addressing class imbalance, along with learning_rate, max_depth, subsample, and n_estimators for model performance tuning.

Logloss was selected as an evaluation metric since it penalizes incorrect classifications and provides insights into the confidence of predictions.

The model was evaluated using an F1 score - a metric showing the Precision of Recall balance. Precision is defined as the percentage of True Positives amongst all positive values identified by the model; Recall is the percentage of True Positive amongst all positive values actually present.


## Training Data
The model was fit, trained and tested on a file containing customers who made at least one purchase from January 1, 2022 through February 28, 2023 (14 months). The data included variables such as Recency, Frequency, LTV (excluding the target period), plus Clickstream and categorical data. The target variable (buy60) was used to identify two classes of customers - those who made and didn't make any purchases in the following two-month period (the target period: March 1, 2023 through April 30, 2023).

The model predicted the customer's propensity to buy during the period March 1, 2023 through April 30, 2023, using the data from January 1, 2022 through February 21, 2023

The data is very unbalanced, with the positive class being significantly smaller than the negative - that is, the number of people who didn't make a purchase in the target time frame outnumber those who did by ~20x.

## Experiments
- Feature Extractions (DataTime Pipe Columns)
- Feature Transformation 
    - Categorical Encoding
    - Ordinal Encoding
- Data Transformations 
    - Imputations
        - Mean Imputation
        - Median Imputation 
        - Imputations
- Data Scaling
    - Standard Scaler
    - Robust Scaler


## Outcome
The best scores achieved by the model for the test data set with respective thresholds of 0.4 and 0 are 0.329 and 0.3172.  We did try various approaches, such as using different kinds of scaling, excluding outliers, grouping data by significant variables, using interactive terms, etc., but they didn't make any significant difference.

The scores are about half of what would be considered reasonable for predicting human behavior.  The reason for that could be that our input data captures only customer behavior pertaining to the brand, without taking in consideration either the customer's persona as a whole, or economic/seasonal/social conditions as general factors.

Taking a more holistic approach and adding variables describing a person, such as income, lifestyle, preferences, and location, as well as variables describing the outside environment in which the person functions could likely improve the quality of prediction.
