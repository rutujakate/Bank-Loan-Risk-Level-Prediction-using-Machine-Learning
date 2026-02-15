# 🏦 Bank Loan Risk Level Prediction using Machine Learning

## 📌 Project Overview

This project builds a Machine Learning model to predict the **Risk Level (Low / Medium / High)** of bank loans based on customer financial data.

The model is trained using Decision Tree and Random Forest algorithms and deployed using Streamlit as a web application.

---

## 🎯 Problem Statement

Loan default risk is a major challenge in the banking sector.  
This project aims to classify loan applicants into different risk categories to help banks:

- Reduce financial losses
- Improve credit approval decisions
- Optimize recovery strategies

---

## 📊 Dataset Features

- Account_Type  
- Loan_Type  
- Loan_Amount  
- Outstanding_Amount  
- EMI_Amount  
- Payment_Status  
- Payment_Delay_Days  
- Region  
- Customer_Score  

**Target Variable:**  
- Risk_Level (Low / Medium / High)

---

## ⚙️ Project Workflow

### 1️⃣ Data Cleaning
- Removed unnecessary columns (Customer_ID, Name, Email, etc.)
- Handled categorical encoding
- Checked duplicates
- Validated data consistency

### 2️⃣ Exploratory Data Analysis (EDA)
- Distribution analysis
- Correlation analysis
- Feature importance analysis

### 3️⃣ Model Building
Models Used:
- Decision Tree Classifier
- Random Forest Classifier

Performed train-test split (80/20) and hyperparameter tuning.

### 4️⃣ Model Evaluation
Evaluation Metrics:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Random Forest showed strong classification performance.

### 5️⃣ Model Deployment
- Model saved using Pickle
- Deployed using Streamlit web application

---

## 🚀 How to Run This Project

### 1️⃣ Clone Repository

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
