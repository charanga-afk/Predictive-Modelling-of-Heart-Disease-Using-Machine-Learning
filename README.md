Predictive Modelling of Heart Disease Using Machine Learning

A Comparative Evaluation of Classification Algorithms

Author: Luis Jose CharangaProject area: Biomedical Data Science · Machine Learning · Predictive ModellingProject type: Supervised machine learning — binary classificationLanguage: Python

1. Project Overview

This project investigates the use of supervised machine learning algorithms to classify heart disease status using demographic and clinical variables from the Cleveland Heart Disease dataset.

The workflow includes data inspection, exploratory data analysis (EDA), train-test splitting, preprocessing, baseline model comparison, hyperparameter optimization, model selection, and final evaluation on a held-out test set.

Three algorithms are considered during baseline development: Logistic Regression, K-Nearest Neighbors (KNN), and Random Forest. Logistic Regression and Random Forest are subsequently optimized using RandomizedSearchCV.

2. Research Question

How effectively can supervised machine learning algorithms classify heart disease status using demographic and clinical characteristics from the Cleveland Heart Disease dataset?

3. Objectives

Explore the dataset and examine the distribution of clinical and demographic variables.

Investigate relationships between selected predictors and heart disease status.

Prepare the data for supervised classification.

Compare Logistic Regression, KNN, and Random Forest using stratified cross-validation.

Optimize Logistic Regression and Random Forest hyperparameters.

Select a model using mean cross-validation ROC-AUC.

Evaluate the selected model on a held-out test set using classification metrics and diagnostic plots.

4. Dataset

The project uses the Cleveland Heart Disease dataset, available through the UCI Machine Learning Repository.

The notebook expects a CSV file named heart_cleveland.csv containing 13 predictor variables and the target variable condition.

Variable

Description

age

Age in years

sex

Sex (0 = female; 1 = male)

cp

Chest-pain type

trestbps

Resting blood pressure

chol

Serum cholesterol

fbs

Fasting blood sugar indicator

restecg

Resting electrocardiographic result

thalach

Maximum heart rate achieved

exang

Exercise-induced angina

oldpeak

Exercise-induced ST depression

slope

Slope of the peak exercise ST segment

ca

Number of major vessels visualized by fluoroscopy

thal

Thalassemia-related coded category

condition

Target: 0 = no disease; 1 = disease

Dataset setup: The dataset file is not included in this repository. Download the appropriate Cleveland data file from UCI, prepare it as heart_cleveland.csv, and place it in the data/ directory. Check that its column names match those expected by the notebook before running the analysis.

5. Exploratory Data Analysis

The notebook examines:

Dataset dimensions, variable names, and data types.

Missing values and duplicate observations.

Distribution of the target variable.

Heart disease status by sex.

Age and maximum heart rate by disease status.

Heart disease status across chest-pain categories.

Distributions of selected continuous variables.

Correlations between numerical variables.



I worked on this project because I wanted to explore how machine learning could be used to better understand heart disease through clinical data. I was particularly interested in finding out whether information such as age, sex, blood pressure, cholesterol levels and other clinical characteristics could help distinguish individuals with and without heart disease.

To investigate this, I tested three machine learning algorithms: Logistic Regression, K-Nearest Neighbors and Random Forest. I compared their performance and worked on improving the models through hyperparameter optimization. Logistic Regression performed best, achieving a cross-validation ROC-AUC of 0.8972 and a test ROC-AUC of 0.9275.

Beyond the results, this project gave me an opportunity to put my Python and machine learning knowledge into practice. It also helped me better understand how computational approaches can be applied to biomedical research and how data analysis can contribute to our understanding of health-related problems.
