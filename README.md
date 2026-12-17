# Moinak-Banerjee-bgc-ibm-spss
# Omnichannel Retail Customer Behaviour Analysis Using CHAID

An end-to-end predictive analytics project built in **IBM SPSS Modeler** to analyze retail customer purchasing patterns and predict repeat buyer behaviour (`Repeat_Buyer`) using the **CHAID (Chi-squared Automatic Interaction Detection)** decision tree algorithm.

---

## Project Details

* **Subject:** Predictive Analysis (VAC IBM) — Assignment 1
* **Submitted By:** Moinak Banerjee (2nd Year)
* **Submitted To:** Mr. Robin Tyagi, Faculty, Predictive Analytics
* **Institution:** Bhawanipur Global Campus (Maulana Abul Kalam Azad University of Technology)
* **Tools Used:** IBM SPSS Modeler, Microsoft Excel

---

## Problem Statement

Retail businesses need to understand customer purchasing behaviour to maintain loyalty and increase repeat purchases. Identifying which customers are likely to return is challenging without structured data analysis. This project applies the **CHAID classification technique** in IBM SPSS Modeler to uncover key drivers of repeat buying behaviour and predict `Repeat_Buyer` status, enabling better customer retention and marketing strategies.

---

## Project Objectives

* Analyze retail customer demographics, purchasing behaviour, and satisfaction trends.
* Identify the key factors influencing repeat buying behaviour.
* Build and evaluate a CHAID decision tree classification model in IBM SPSS Modeler.
* Predict whether a customer will become a repeat buyer (`Yes` / `No`).
* Support data-driven customer retention and marketing decisions.

---

## Dataset Description

* **File Name:** `Omnichannel_Retail_Market_Basket_1000_SPSS_Cleaned.xlsx` (imported as `Omnichannel_Retail_.csv` in SPSS Modeler)
* **Sheet Name:** `Customer_Data`
* **Dimensions:** 1,000 customer records × 22 columns

### Field Overview

| Category | Fields |
| :--- | :--- |
| **Identifier** | `Customer_ID` |
| **Demographics** | `Age`, `Gender`, `City`, `City_Tier` |
| **Engagement & Spend** | `Preferred_Channel`, `Membership_Tier`, `Days_Since_Last_Purchase`, `Total_Orders`, `Lifetime_Spend`, `Satisfaction_Score` |
| **Market Basket Products (`Yes`/`No`)** | `Bought_Laptop`, `Bought_Mouse`, `Bought_Monitor`, `Bought_Keyboard`, `Bought_Webcam`, `Bought_Headphones`, `Bought_Smartphone`, `Bought_PowerBank`, `Bought_Smartwatch`, `Bought_Backpack` |
| **Target Variable** | `Repeat_Buyer` (`Yes`: 558 / 55.8%, `No`: 442 / 44.2%) |

### Key Numeric Summary

| Metric | Mean | Median | Min | Max |
| :--- | :---: | :---: | :---: | :---: |
| **Age** | 35.12 | 35.00 | 5.00 | 142.00 |
| **Days Since Last Purchase** | 45.90 | 31.00 | 1.00 | 339.00 |
| **Total Orders** | 7.95 | 7.00 | 1.00 | 39.00 |
| **Lifetime Spend** | 1,954.05 | 1,433.05 | 77.01 | 112,400.50 |
| **Satisfaction Score** | 3.60 | 4.00 | 1.00 | 5.00 |

### Data Quality Notes
* **Missing Values:** `Lifetime_Spend` (32), `Age` (28), `Preferred_Channel` (20)
* **Outliers:** `Age` ranges from 5 to 142; `Lifetime_Spend` reaches 112,400.50

---

## IBM SPSS Modeler Workflow

1. **Data Import (`Var. File` Node):** Loaded `Omnichannel_Retail_.csv` with *Read field names from file* enabled.
2. **Field Configuration (`Type` Node):** Read values and assigned roles:
   * `Customer_ID` & `Lifetime_Spend` → `Typeless` (Role: `None`)
   * `Repeat_Buyer` → `Flag` (Role: `Target`)
   * Remaining demographic, engagement, and product fields → Role: `Input`
3. **Model Building (`CHAID` Node):** Connected the `CHAID` modeling node to the `Type` node to classify `Repeat_Buyer`.
4. **Model Generation (Yellow Model Nugget):** Executed the stream to generate the trained CHAID model nugget and connected it to the `Analysis` and `Table` nodes.
5. **Decision Tree Visualization:** Viewed the generated classification tree showing splits starting from `Satisfaction_Score`, followed by `Days_Since_Last_Purchase`, `Membership_Tier`, `City_Tier`, and product indicators.
6. **Predictor Importance:** Ranked the relative contribution of each input variable to predicting repeat buyers.
7. **Model Evaluation (`Analysis` Node):** Compared actual vs. predicted `Repeat_Buyer` values to measure accuracy.
8. **Prediction Output (`Table` Node):** Viewed individual customer records with actual values, predicted values (`$R-Repeat_Buyer`), and confidence scores.

---

## Results & Findings

### Model Accuracy (`Analysis` Node)

| Outcome | Count | Percentage |
| :--- | :---: | :---: |
| **Correct Predictions** | 776 | **77.6%** |
| **Wrong Predictions** | 224 | **22.4%** |
| **Total Records** | 1,000 | 100.0% |

### Top Predictors (by Importance)
1. `Satisfaction_Score` *(most influential driver)*
2. `Membership_Tier`
3. `Days_Since_Last_Purchase`
4. `Bought_Mouse`
5. `City_Tier`
6. `Bought_Smartwatch`
7. `Age`
8. `Preferred_Channel`
9. `Bought_Backpack`
10. `Total_Orders`

---

## Conclusion

This project demonstrates how **IBM SPSS Modeler** and the **CHAID decision tree** technique can transform retail customer data into actionable retention insights. With **77.6% classification accuracy** across 1,000 customer records, the model highlights `Satisfaction_Score`, `Membership_Tier`, and `Days_Since_Last_Purchase` as the primary drivers of repeat buying behaviour, helping retail businesses target high-potential and at-risk customers more effectively.

---

## Repository Contents

* `Omnichannel_Retail_Market_Basket_1000_SPSS_Cleaned.xlsx` — Retail customer dataset
* `MOINAK IBM PROJECT REPORT.docx` — Full project report
* `README.md` — Project overview and documentation

