# Student Placement & Salary Prediction using Machine Learning

## Project Overview

This project explores the relationship between student academic and technical profiles, job placement outcomes, and salary prediction using machine learning techniques.

The study began as a classification task to predict job placement status using Logistic Regression. However, the model achieved low performance (accuracy and recall below 0.6), indicating weak predictive power from the available features. As a result, the focus shifted toward salary prediction using regression models and further exploratory analysis through unsupervised learning.

The project documents both successful and unsuccessful modeling attempts, providing insight into model limitations, feature relevance, and signal strength in the dataset.

---

## Dataset Description

The dataset contains student-level attributes such as:

- CGPA  
- Coding Skill Score  
- Internships Count  
- Projects Count  
- Certifications Count  
- GitHub Repositories  
- Gender  
- Placement Status (Binary)  
- Salary Package  

Dataset source:  
https://www.kaggle.com/datasets/sehaj1184/student-placement-prediction-dataset-2026

---

## Phase 1: Classification – Job Placement Prediction

**Model Used:**  
- Logistic Regression

**Result:**  
- Accuracy < 0.6  
- Recall < 0.6  

The model showed weak predictive performance. This suggests:

- The available features may not strongly determine placement outcome.
- Important explanatory variables may be missing.
- The dataset may contain weak signal or noise.

Because of the poor classification performance, the project direction was adjusted.

---

## Phase 2: Regression – Salary Forecasting

The focus shifted to forecasting salary for students who secured placement.

**Models Used:**
- Linear Regression
- Ridge Regression
- KNN Regressor
- Random Forest Regressor

Linear models performed comparably or better than more complex non-linear models.

However, coefficient analysis revealed:

- Many feature coefficients were below 0.1  
- Several predictors showed weak influence  

This indicates that much of the variation in salary may be driven by external factors not included in the dataset.

---

## Phase 3: Unsupervised Learning – Clustering

KMeans clustering was applied using technical profile features:

- internships_count
- projects_count
- certifications_count
- github_repos

Findings:

- Some clusters had placement rates below 0.2
- Silhouette score indicated weak separation
- Regression coefficients within clusters were below 0.1, suggesting noise

Conclusion:  
The clustering structure did not reveal strong, well-separated skill groups.

---

## Methods Applied

- Train/Test Split
- StandardScaler
- Logistic Regression
- Linear Regression
- Ridge Regression
- KNN
- Random Forest
- KMeans Clustering
- Silhouette Score
- Confusion Matrix
- Coefficient Interpretation

---

## Limitations

- Limited feature set
- Possible missing behavioral variables
- Small effect sizes
- Weak cluster separability
- Moderate explanatory power

---

## Learning Outcome

This project demonstrates:

- Model evaluation and honest performance assessment
- Ability to pivot modeling strategy
- Understanding of signal vs noise
- Practical experience with supervised and unsupervised learning
