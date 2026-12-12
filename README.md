# loan-default-prediction
A machine learning project to analyze credit risk and predict loan default using Python.
# Loan Default Prediction Using Machine Learning

## Project Overview

This project focuses on analysing loan applicant data and predicting credit risk using statistical analysis and machine learning techniques.

The objective is to identify patterns in customer loan data, understand factors associated with credit risk, and develop classification models to distinguish between different credit-risk categories.

## Objectives

- Perform data cleaning and preprocessing.
- Conduct Exploratory Data Analysis (EDA).
- Identify patterns and relationships in loan applicant data.
- Perform statistical analysis and hypothesis testing.
- Build machine learning classification models.
- Evaluate and compare model performance.

## Technologies and Libraries Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow

### 1. Data Cleaning and Preprocessing
Prepared the dataset for analysis by handling data quality issues and organising relevant variables.

### 2. Exploratory Data Analysis (EDA)
Explored the dataset using statistical summaries and visualisations to identify patterns and relationships.

### 3. Statistical Analysis
Performed descriptive statistical analysis to understand customer characteristics and loan-related variables.

### 4. Hypothesis Testing
Conducted an independent samples t-test to examine differences in loan duration between good-risk and bad-risk customers.

**Results:**
- T-statistic: -6.4696
- P-value: 2.4041e-10

The results indicated a statistically significant difference in loan duration between the two credit-risk groups.

### 5. Machine Learning Models

Three classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

## Model Evaluation

The models were evaluated using accuracy, precision, recall and F1-score.

| Model | Accuracy |
|---|---:|
| Logistic Regression | 69% |
| Decision Tree | 64% |
| Random Forest | 70.5% |

### Key Findings

- Random Forest achieved the highest accuracy of 70.5%.
- Random Forest achieved the highest ROC-AUC score of 0.6983.
- Decision Tree achieved the highest recall for bad-risk customers at 47%.
- Logistic Regression achieved 38% recall for bad-risk customers.
- Random Forest achieved 27% recall for bad-risk customers.

The results demonstrate that higher overall accuracy does not necessarily mean better identification of high-risk borrowers.

## Conclusion

This project provided practical experience in statistical analysis, hypothesis testing and machine learning model development.

Although Random Forest achieved the highest overall accuracy, all three models showed limitations in identifying bad-risk customers.

Further improvements through feature engineering, hyperparameter tuning and additional model evaluation could enhance predictive performance.

## Skills Demonstrated

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis
- Statistical Analysis
- Hypothesis Testing
- Data Visualisation
- Machine Learning
- Classification Algorithms
- Model Evaluation
- Analytical and Problem-Solving Skills

## Project Environment

Developed using Google Colab and Python.

## Author

**Reema Nazrin**

BSc Mathematics | Data Science & Analytics

Interested in Statistics, Machine Learning, Artificial Intelligence and Data Science.
