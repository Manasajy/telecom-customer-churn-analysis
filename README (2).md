# Telecom Customer Churn Analysis (Python EDA)

Exploratory data analysis of 7,043 telecom customers to find which customer groups are most likely to leave (churn).

## Objective
Identify the customer characteristics, services, contract types and payment methods associated with churn, so a business could decide where to focus retention efforts.

## Dataset
- Public Telco Customer Churn dataset
- 7,043 customers and 21 columns: demographics, services subscribed, tenure, contract, payment method and billing
- Target column: `Churn` (Yes / No)

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

## Approach
1. Loaded the data and checked structure, data types, nulls and duplicate customer IDs
2. Cleaned `TotalCharges` (11 blank values for customers with 0 tenure, replaced with 0 and converted to float)
3. Converted `SeniorCitizen` from 1/0 to Yes/No for readability
4. Explored churn by gender, senior citizen, tenure, contract, services and payment method using count plots, a histogram and percentage-stacked bar charts
5. Calculated churn rate within each segment (the percentage of that segment's customers who churned)

## Screenshots

**Customers by contract**

<img width="292" height="293" alt="contract" src="https://github.com/user-attachments/assets/5b3cafa0-ea6b-43d3-aaea-9a6f81bbb5cd" />


**Overall churn percentage**

<img width="221" height="202" alt="churn" src="https://github.com/user-attachments/assets/955134ad-3da6-4217-a3b0-e4bd8e5f8bc9" />


**Churn by senior citizen**

<img width="338" height="289" alt="senior" src="https://github.com/user-attachments/assets/4df45567-796f-4a8d-acca-1bbe20ac3f70" />


## Key findings
- **Overall churn:** 1,869 of 7,043 customers (26.54%) churned
- **Contract:** month-to-month customers churn at 42.7%, compared with 11.3% (one year) and 2.8% (two year)
- **Tenure:** customers in their first 6 months churn at 52.9%, compared with 9.5% for those with 49 to 72 months
- **Payment method:** electronic check users churn at 45.3%, compared with 15.2% for automatic credit card payers
- **Internet service:** fiber optic customers churn at 41.9%, compared with 19.0% for DSL
- **Support services:** customers without Online Security (41.8%) or Tech Support (41.6%) churn far more than subscribers (14.6% and 15.2%)
- **Senior citizens:** 41.7% churn, compared with 23.6% for non-seniors
- **Gender:** almost no difference (female 26.9%, male 26.2%)
- **Monthly charges:** churned customers pay more on average (74.44 vs 61.27)

## Business recommendations
1. Improve onboarding and follow-up in the first 6 months
2. Offer incentives to move month-to-month customers to longer contracts
3. Investigate fiber optic pricing and service quality
4. Encourage automatic payments and look into electronic check billing issues
5. Review support and security bundles for high-risk customers

## Limitations
- This is exploratory analysis only. No predictive model was built.
- Results show associations, not causes. For example, customers without Tech Support churn more, but that does not prove adding Tech Support would stop them leaving.
- All percentages are churn rates within each segment, not shares of the whole customer base.

## Files
- `TCA.ipynb`: analysis notebook with all charts
- `Customer_Churn.csv`: dataset
- `churn-percentage.png`, `churn-by-senior-citizen.png`, `churn-by-senior-citizen (2).png`: chart screenshots used in this README

## How to run
Open `TCA.ipynb` in Google Colab, upload the CSV when asked, and run all cells. The file name inside `pd.read_csv()` must match the uploaded file name exactly.

## Author
Manasa J Y


