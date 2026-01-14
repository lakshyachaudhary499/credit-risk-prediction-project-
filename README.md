# Credit Risk Prediction Project

## Overview

This project focuses on building a **machine learning model to predict credit risk** (Good / Bad) based on customer demographic and financial attributes. The objective is to demonstrate a complete **end-to-end data science workflow**, including data preprocessing, feature encoding, model training, and artifact persistence for future inference.


---

## Problem Statement

Financial institutions need to assess whether a customer is likely to be a **good or bad credit risk** before approving loans. Manual evaluation is slow and error-prone.

This project uses historical customer data to train a supervised machine learning model that predicts the **`Risk`** category based on multiple features.

---

## Dataset Description

The dataset contains customer-related attributes such as:

* **Age** – Customer age
* **Sex** – Gender of the customer
* **Job** – Job category
* **Housing** – Housing status (own / rent / free)
* **Saving accounts** – Savings account status
* **Checking account** – Checking account status
* **Credit amount** – Loan amount requested
* **Duration** – Loan duration (months)
* **Risk** *(Target)* – Credit risk (`good` or `bad`)

---

## Project Workflow

1. **Data Selection**

   * Selected relevant feature columns and the target variable
   * Created a separate modeling DataFrame (`df_model`) to keep raw data intact

2. **Data Preprocessing**

   * Identified categorical columns using Pandas data types
   * Applied `LabelEncoder` to convert categorical values into numeric form
   * Encoded the target variable (`Risk`) separately

3. **Encoder Persistence**

   * Stored individual encoders for each categorical column
   * Saved encoders as `.pkl` files using `joblib` for consistent future predictions

4. **Model Training**

   * Split data into training and testing sets
   * Trained a supervised classification model
   * Evaluated performance using standard metrics

5. **Deployment Readiness**

   * Saved trained model and encoders
   * Ensured reproducibility during inference

---


---



## How to Run the Project

1. Clone the repository

   ```bash
   git clone <repository-url>
   ```

2. Install dependencies

   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook

   ```bash
   jupyter notebook
   ```

4. Train the model and generate `.pkl` files

---



**Lakshya Chaudhary**
Electrical Engineering | Aspiring AI/ML Engineer

---

## License

This project is for educational and learning purposes.
