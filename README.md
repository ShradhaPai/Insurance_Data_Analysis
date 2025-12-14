# Insurance Data Analysis 

This repository contains an **Exploratory Data Analysis (EDA)** project performed on an
insurance dataset. The analysis aims to understand how various factors such as age, BMI,
gender, smoking status, number of children, and region influence **insurance premium charges**.

---

## Problem Statement

An insurance agency, **ABC Insurance**, has a large dataset containing information about
their policyholders. The agency wants to perform exploratory data analysis to gain insights
that can help them make better business decisions and improve their operations.

The agency is particularly interested in understanding:
- How body-related factors (age, BMI) affect insurance premiums
- The impact of lifestyle choices such as **smoking**
- Whether demographic factors like gender, region, and number of children influence
  insurance costs

For example, smokers tend to pay higher insurance premiums due to increased health risks.
This analysis helps in identifying such cost-driving factors.

---

## Dataset Description

The dataset (`insurance.csv`) contains the following columns:

- `age` – Age of the policyholder
- `sex` – Gender of the policyholder
- `bmi` – Body Mass Index
- `children` – Number of children/dependents
- `smoker` – Smoking status (yes/no)
- `region` – Residential region
- `charges` – Insurance premium charges (target variable)

---

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Analysis Performed

The following steps were carried out during the analysis:

1. Data loading and inspection
2. Checking dataset shape and data types
3. Handling missing and duplicate values
4. Identifying numerical and categorical features
5. Univariate and bivariate analysis
6. Data visualization using:
   - Count plots
   - Scatter plots
   - Box plots
   - Pair plots
   - Line plots
7. Analyzing the effect of age, BMI, smoking status, gender, region, and number of children
   on insurance charges

---

## Key Insights

- **Smoking status** has the strongest impact on insurance premium charges.
- Insurance charges **increase with age**, especially for smokers.
- Higher **BMI** is associated with higher insurance costs.
- Gender and region have **minor impact** on premiums.
- The number of children does not significantly affect insurance charges.



