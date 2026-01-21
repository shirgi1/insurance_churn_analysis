# Home Assignment – Data Analyst (Insurance Churn Analysis)

## Overview
This repository contains an exploratory analysis of life-insurance policy data, conducted as part of a Data Analyst home assignment in an InsurTech context.  
The objective is to assess data quality, extract churn-related insights, and communicate a clear business story - without training predictive models.

---

## Files
- `analysis.ipynb` / `analysis.py` – Exploratory analysis and visualizations  
- `policies.csv` - Input dataset

---

## Setup
```bash
pip install pandas numpy matplotlib seaborn
```


# Exploratory Analysis
## Q1. What is most associated with churn?

Churn is most strongly associated with lifecycle and commitment indicators (tenure, renewals), rather than demographics.
Among actionable factors, payment frequency and acquisition channel show the largest churn differences.

## Q2. Premium vs. coverage by product type

Premium increases with coverage across all products, with different slopes:
Whole Life (highest), Term Life (lowest), Universal (middle).

## Q3. Risky vs. attractive channels and payment methods

Higher churn: Bank, Employer, monthly payments

Lower churn: Agent-acquired, annual payments

# Business Summary

Customer churn is driven primarily by commitment and lifecycle dynamics, not demographics.
Acquisition channel and payment structure materially affect retention, with lower-commitment structures exhibiting higher churn.
Follow-up analysis should focus on post-sale interaction signals and structured churn modeling to support targeted retention actions.

# Bonus - Suggested Churn Features

- **Service Calls per Tenure**: Normalizes customer service usage by time, helping identify early friction among new customers.
- **Late Payment Ratio**: Captures payment reliability over the customer lifecycle and signals financial or behavioral disengagement.
- **Premium-to-Income Ratio**: Approximates affordability pressure by relating premium size to customer income level.





