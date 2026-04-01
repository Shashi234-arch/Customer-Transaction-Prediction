• Customer Transaction Prediction
---
This project predicts whether a customer will make a future transaction based on anonymized banking data. It leverages machine learning models to help financial institutions identify potential customers for personalized offers, marketing, and retention strategies.

• Project Overview
---
Performed data cleaning, preprocessing, and exploratory data analysis (EDA).
Built and evaluated machine learning models (Logistic Regression, Random Forest, XGBoost, LightGBM).
Achieved high ROC-AUC score and strong classification metrics.

• Dataset
---
The dataset is anonymized to protect privacy. Due to GitHub’s file size restrictions, datasets are not included in this repository.

Download Dataset: https://drive.usercontent.google.com/download?id=1HL3XUbpqgNEH8W89aJOwGpmsCnyEJE4X

Note: If Google Drive shows a warning about file size, click "Download anyway".

• Tech Stack
---
   Language: Python 3.x

• Libraries:-
---
pandas, numpy → Data preprocessing
matplotlib, seaborn → Data visualization
scikit-learn → Model training and evaluation
xgboost, lightgbm → Gradient boosting models

• Project Workflow
---
Data Preprocessing
Handling missing values
Feature encoding & scaling
Train-test split
Exploratory Data Analysis (EDA)

Feature distributions
Correlation heatmaps
Class imbalance checks
Model Building

Logistic Regression
Random Forest
Gradient Boosting (XGBoost, LightGBM)
Evaluation Metrics

Accuracy
Precision, Recall, F1-score
ROC-AUC

• Results
---
Gradient Boosting models performed best.
Strong ROC-AUC and balanced precision/recall, making the model reliable for transaction prediction.

• Future Improvements
---
Hyperparameter tuning for further accuracy.
Model deployment via Flask/Django API.
Real-time prediction system integration.

• Project Structure
---
Customer-Transaction-Prediction

│── Data

│── notebooks

│── models

│── src

│── requirements.txt

│── README.md

• License
---
This project is licensed under the MIT License.
