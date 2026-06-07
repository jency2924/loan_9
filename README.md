# Loan Default Prediction System

## Project Overview

The Loan Default Prediction System is a machine learning and data analytics project designed to analyze loan applicants, identify high-risk borrowers, and predict the likelihood of loan default. The project uses historical Lending Club loan data and applies statistical analysis, data visualization, risk assessment, and predictive modeling techniques.

The objective is to help financial institutions make informed lending decisions, reduce credit risk, and improve loan approval strategies.

---

## Dataset Information

**Dataset:** Lending Club Loan Dataset

**Total Records:** 396,030

**Selected Features:**

* Loan Amount
* Loan Term
* Interest Rate
* Annual Income
* Employment Length
* Home Ownership
* Loan Purpose
* Loan Grade
* Loan Status

---

## Technologies Used

### Programming Language

* Python

### Libraries

* Pandas
* NumPy
* Matplotlib
* Seaborn
* Plotly
* Scikit-Learn

### Machine Learning Models

* Linear Regression
* Logistic Regression

---

## Project Workflow

### 1. Data Loading

* Loaded dataset from Google Drive.
* Verified dataset structure and dimensions.
* Checked duplicate records.

### 2. Data Cleaning & Preprocessing

* Selected relevant columns.
* Handled missing values.
* Filled missing income values using median.
* Replaced missing employment length values with "Unknown".
* Removed annual income outliers using IQR method.

### 3. Feature Engineering

#### Credit Score Creation

Loan grades were converted into numerical credit scores:

| Grade | Credit Score |
| ----- | ------------ |
| A     | 800          |
| B     | 750          |
| C     | 700          |
| D     | 650          |
| E     | 600          |
| F     | 550          |
| G     | 500          |

#### Default Flag

Created binary target variable:

* Fully Paid → 0
* Charged Off → 1

#### Loan-Income Ratio

Calculated:

Loan Income Ratio = Loan Amount / Annual Income

This feature helps evaluate borrower affordability.

---

## Exploratory Data Analysis (EDA)

### Key Statistics

* Average Loan Amount: 13,723.53
* Average Annual Income: 67,180.89
* Average Interest Rate: 13.67%
* Default Rate: 19.86%

### Analysis Performed

* Loan Status Distribution
* Income Distribution
* Loan Amount Distribution
* Income vs Default Analysis
* Purpose vs Default Analysis
* Home Ownership vs Default Analysis
* Employment Length vs Default Analysis
* Correlation Analysis

---

## Risk Analysis

Borrowers were classified into:

### Low Risk

* Credit Score ≥ 750
* Interest Rate < 10%

### Medium Risk

* Credit Score ≥ 650
* Interest Rate < 18%

### High Risk

* All remaining borrowers

This categorization helps identify potential defaulters before loan approval.

---

## Machine Learning Models

### Linear Regression

#### Objective

Predict Loan Amount using:

* Annual Income
* Interest Rate
* Loan Term

#### Evaluation

R² Score: 0.3559

The model explains approximately 35.59% of the variance in loan amounts.

---

### Logistic Regression

#### Objective

Predict Loan Default Probability.

#### Features Used

* Loan Amount
* Annual Income
* Interest Rate
* Loan Term
* Credit Score
* Loan Income Ratio

#### Target

Default Flag

* 0 = Fully Paid
* 1 = Charged Off

The model can be used to identify high-risk borrowers and support loan approval decisions.

---

## Data Visualizations

The project includes:

### Matplotlib & Seaborn Visualizations

* Loan Status Count Plot
* Income Histogram
* Loan Amount Histogram
* Scatter Plot
* Box Plot
* Correlation Heatmap

### Plotly Interactive Dashboards

* Income vs Loan Amount
* Loan Distribution
* Default Comparison
* Interest Rate Trends
* Filter by Loan Term
* Filter by Loan Purpose

---

## Key Findings

* Overall default rate is approximately 19.86%.
* Higher interest rates are associated with increased default risk.
* Loan grade significantly impacts borrower risk.
* Loan-to-income ratio is an important indicator of default probability.
* Risk categorization effectively identifies potential defaulters.
* Logistic Regression provides a practical approach for default prediction.

---

## Business Benefits

* Improved loan approval decisions.
* Reduced financial risk.
* Better borrower profiling.
* Enhanced credit risk management.
* Data-driven lending strategies.

---

## Future Enhancements

* Random Forest Classifier
* XGBoost Classifier
* Credit Score Prediction Model
* Real-Time Loan Risk Dashboard
* Hyperparameter Tuning
* Model Deployment using Flask or Streamlit
* Automated Loan Approval Recommendation System

---

## Data vivisulatation

Countplot
<img width="437" height="300" alt="image" src="https://github.com/user-attachments/assets/1da4d10a-ed52-4a74-9213-2a6b2e9a788f" />

<img width="557" height="371" alt="image" src="https://github.com/user-attachments/assets/fb587688-65ff-4626-bca0-5469182929ca" />

<img width="561" height="367" alt="image" src="https://github.com/user-attachments/assets/f80660b8-9f92-403b-8f88-498fb114bc17" />

Scatter plot

<img width="565" height="346" alt="image" src="https://github.com/user-attachments/assets/bff7c88b-c453-4ee4-9290-60b92deae9c2" />

box plot

<img width="497" height="343" alt="image" src="https://github.com/user-attachments/assets/23e524f5-40c6-4951-96a3-663b8576ad9b" />

heatmap

<img width="807" height="471" alt="image" src="https://github.com/user-attachments/assets/5baa6d9c-0ca7-4694-b5d9-5a18591e444a" />

## Conclusion

This Loan Default Prediction System demonstrates how machine learning and data analytics can support financial institutions in identifying risky borrowers and reducing loan defaults. By combining data preprocessing, exploratory analysis, risk classification, and predictive modeling, the project provides valuable insights for smarter lending decisions.
