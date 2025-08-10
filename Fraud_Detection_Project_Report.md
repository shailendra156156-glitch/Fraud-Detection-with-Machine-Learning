# Project Report: Fraud Detection Using Machine Learning

## 1. Introduction
Fraud detection is a critical application of machine learning in the financial sector. This project aims to detect fraudulent transactions from a dataset using a Random Forest Classifier. By leveraging data preprocessing techniques and feature engineering, the model learns to differentiate between genuine and fraudulent transactions.

---

## 2. Objectives
- Preprocess raw transaction data to prepare it for modeling.
- Build and train a Random Forest Classifier for fraud detection.
- Evaluate the model using multiple performance metrics.
- Visualize and interpret the results for better decision-making.

---

## 3. Dataset Description
The dataset contains transaction records with both categorical and numerical variables.  
**Target variable:** `isFraud`  
**Key features:**
- `type`: Transaction type (categorical)
- `amount`: Transaction amount
- `nameOrig`, `nameDest`: Origin and destination identifiers (categorical)
- Other numerical transaction-related features

---

## 4. Methodology

### 4.1 Data Preprocessing
1. Loaded the dataset using Pandas.
2. Checked for missing values and removed rows with null entries.
3. Encoded categorical columns (`type`, `nameOrig`, `nameDest`) using Label Encoding.
4. Removed outliers from the `amount` column above the 99th percentile.
5. Split the dataset into training (70%) and testing (30%) sets.

### 4.2 Model Development
- Algorithm: **Random Forest Classifier**
- Parameters: Default, with `n_estimators=100` and `random_state=42`.
- Training was performed using the processed features.

### 4.3 Model Evaluation
- Accuracy Score
- Classification Report (Precision, Recall, F1-score)
- Confusion Matrix
- ROC-AUC Score
- ROC Curve visualization

---

## 5. Tools & Libraries
- **Programming Language:** Python
- **Libraries:** Pandas, NumPy, Seaborn, Matplotlib, Scikit-learn

---

## 6. Results & Findings
- The model achieved **high ROC-AUC** indicating strong discriminative power.
- Fraud cases were well-separated from non-fraud cases after preprocessing.
- Feature encoding and outlier removal significantly improved performance.

---

## 7. Visualizations
- Boxplots to identify and remove outliers.
- ROC Curve to evaluate classifier performance.

---

## 8. Conclusion
The Random Forest model proved to be effective for fraud detection with high accuracy and ROC-AUC scores. The preprocessing steps and feature engineering played a crucial role in improving performance.

---

## 9. Future Enhancements
- Apply hyperparameter tuning (GridSearchCV, RandomizedSearchCV).
- Compare results with other algorithms like XGBoost, LightGBM, and Neural Networks.
- Deploy the trained model for real-time fraud detection using Flask or Streamlit.

---

**Author:** Shailendra
