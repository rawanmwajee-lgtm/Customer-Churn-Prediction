# Customer Churn Prediction

## 1. Project Overview

Customer Churn Prediction is a Machine Learning project that predict whether a customer will leave a company or continue using its services.

The project uses customer data to train and compare two classification models to identify customers who are likely to leave.

## 2. Project Objectives

- **Analyze customer data.**
- **Prepare and clean the dataset.**
- **Apply Machine Learning classification models.**
- **Compare the performance of different models.**
- **Identify the model that provides better prediction results.**

## **3. Dataset Description**

The dataset contains 7,043 customer records.

After removing unnecessary columns, the dataset contains 20 columns.

The features include:

- Customer information.
- Service subscriptions.
- Contract details.
- Payment methods.
- Monthly and total charges.
- Customer tenure.

The target variable is **Churn Value**, which indicates whether a customer leaves the company or stays.

## 4. Data Preprocessing

The following preprocessing steps were performed:

- Removed unnecessary columns.
- Checked and handled missing values.
- Separated features and target variables.
- Divided the dataset into training and testing sets.
- Applied StandardScaler to numerical features.
- Applied OneHotEncoder to categorical features.

The dataset was divided into:

- 80% Training Data.
- 20% Testing Data.

## 5. Machine Learning Models

Two classification algorithms were implemented:

### Logistic Regression

A classification algorithm used to predict the probability of customer churn.

### Decision Tree

A classification algorithm that uses decision rules to predict whether a customer will leave or stay (by qusetions).

## 6. Model Evaluation

The models were evaluated using the following metrics:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC
- Log Loss

These metrics help compare the models and understand their prediction performance.

## 7. Results and Model Comparison

The following table presents the evaluation results:

| Metric            | Logistic Regression | Decision Tree |
| ----------------- | ------------------: | ------------: |
| Training Accuracy |              81.35% |        99.80% |
| Testing Accuracy  |              80.20% |        72.68% |
| Precision         |              64.26% |        48.48% |
| Recall            |              57.22% |        46.79% |
| F1-Score          |              60.54% |        47.62% |
| ROC-AUC           |               0.849 |         0.644 |
| Log Loss          |              0.4122 |        9.8497 |

### Results Analysis

Logistic Regression achieved better overall performance than Decision Tree.

It achieved higher testing accuracy, precision, recall, F1-score, and ROC-AUC.

Decision Tree achieved very high training accuracy but lower testing accuracy, which indicates possible overfitting.

Therefore, Logistic Regression is the better-performing model in this comparison.

## 8. Tools , Libraries , and Environment.

The project was implemented using Python and the following libraries:

- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

## 9. How to Run the Project

1. Install Python and Jupyter Notebook.
2. Install the required libraries.
3. Open the project notebook.
4. Make sure the dataset is available in the correct location.
5. Run the notebook cells in order to perform data preprocessing, model training, and evaluation.

## 10. Conclusion

This project demonstrates how Machine Learning can be used to predict customer churn.

Both Logistic Regression and Decision Tree were implemented and evaluated.

Based on the experimental results, Logistic Regression achieved better generalization and overall prediction performance compared to Decision Tree.
