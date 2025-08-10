# Fraud Detection Using Machine Learning

## Overview
This project focuses on detecting fraudulent transactions using machine learning techniques, specifically the Random Forest Classifier. The dataset undergoes extensive preprocessing, feature engineering, and outlier handling before training the model. The model's performance is evaluated using accuracy, ROC-AUC, and classification metrics.

## Dataset
The dataset contains transaction details, including categorical and numerical features, with a target variable `isFraud` indicating whether a transaction is fraudulent.

## Steps Implemented
1. **Data Loading & Exploration**
   - Imported CSV data using Pandas.
   - Checked for missing values and duplicates.
2. **Data Preprocessing**
   - Dropped missing values.
   - Encoded categorical variables (`type`, `nameOrig`, `nameDest`) using Label Encoding.
   - Removed outliers from the `amount` column (above the 99th percentile).
3. **Feature Engineering**
   - Separated features (X) and target (y).
   - Train-test split (70% training, 30% testing).
4. **Model Training**
   - Used `RandomForestClassifier` from Scikit-learn.
   - Fit the model to the training data.
5. **Model Evaluation**
   - Calculated accuracy score, classification report, confusion matrix.
   - Computed ROC-AUC score and plotted ROC curve.
6. **Visualization**
   - Used Seaborn and Matplotlib for boxplots and distribution analysis.

## Tools & Libraries
- Python
- Pandas
- NumPy
- Seaborn
- Matplotlib
- Scikit-learn

## Results
- Successfully trained a Random Forest model to classify fraudulent transactions.
- Achieved strong ROC-AUC performance and clear separation between fraud and non-fraud cases.

## Future Work
- Experiment with other algorithms (XGBoost, LightGBM).
- Implement hyperparameter tuning for better performance.
- Deploy the model using Flask or Streamlit for real-time predictions.

---
**Author:** Shailendra
