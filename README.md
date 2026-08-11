# Credit-Risk-Prediction
Machine Learning project for Credit Risk Prediction using Python 

# Credit Risk Prediction – Germany

## Project Overview

Credit risk assessment is an important part of the lending process, where financial institutions need to estimate whether a loan applicant is likely to represent a **lower or higher credit risk**.

In this project, I built an end-to-end machine learning classification solution using the **German Credit dataset**. The objective was to predict the credit risk of an applicant based on 8 selected input features.

Rather than relying on a single algorithm, I trained and compared four different tree-based machine learning models to understand which approach performed best on the dataset.

## Machine Learning Approach

The following supervised classification algorithms were trained and evaluated:

* **Decision Tree Classifier**
* **Random Forest Classifier**
* **Extra Trees Classifier**
* **XGBoost Classifier**

Among the four models, **XGBoost performed the best**, achieving an overall accuracy of **67.62%** on the test dataset. Based on the model comparison, XGBoost was selected as the final model for deployment.

## Data Preprocessing

Before training the models, the dataset was prepared through the following steps:

* Selected **8 relevant features** for credit-risk prediction.
* Converted categorical variables into numerical values using **Label Encoding**.
* Handled missing values by removing rows containing missing data using `dropna()`.
* Split the processed dataset into:

  * **417 training samples**
  * **105 testing samples**

## Model Evaluation

The models were evaluated using classification performance metrics and visual analysis, including:

* Accuracy
* Confusion Matrix
* Classification performance comparison
* Feature importance analysis

The model comparison helped identify the algorithm that provided the strongest predictive performance rather than simply assuming that a more complex model would perform better.

## Streamlit Deployment

To make the project more practical, I also developed a **Streamlit web application** around the trained model.

The application allows a user to enter the required applicant information and receive a credit-risk prediction. The prediction is presented as:

* **Good – Lower Risk**
* **Bad – Higher Risk**

This turned the project from a notebook-based machine learning experiment into a simple, interactive application that demonstrates how a trained classification model can be used in a real-world decision-support scenario.

## Tech Stack

**Programming & Analysis**

* Python
* Pandas
* NumPy

**Machine Learning**

* Scikit-learn
* XGBoost

**Visualization**

* Matplotlib
* Seaborn

**Model Deployment**

* Streamlit
* Joblib

## Project Workflow

```text
German Credit Dataset
        ↓
Data Cleaning
        ↓
Missing Value Handling
        ↓
Categorical Encoding
        ↓
Feature Selection
        ↓
Train-Test Split
        ↓
Model Training
        ↓
Decision Tree
Random Forest
Extra Trees
XGBoost
        ↓
Model Evaluation & Comparison
        ↓
XGBoost Selected
        ↓
Model Serialization
        ↓
Streamlit Application
        ↓
Credit Risk Prediction
```

## Key Takeaway

The main objective of this project was not only to build a machine learning model, but to understand the **complete workflow from raw data to a usable prediction application**.

Through this project, I gained practical experience in data preprocessing, categorical encoding, model comparison, classification evaluation, feature importance analysis, model serialization, and deploying a machine learning model using Streamlit.

