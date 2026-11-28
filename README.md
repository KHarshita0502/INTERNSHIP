## EdVyro Data Analytics Virtual Internship

Enrolled in EdVyro's Data Analytics virtual internship (27 Nov – 12 Dec 2026), a programme of 5 guided tasks designed to build practical, portfolio-ready analytics work.

## Offer letter
![Edvyro Project](edvyro.jpeg)

### Data Quality and Exploratory Analysis

## Project Overview
This project focuses on analyzing customer churn data using Microsoft Excel. The objective is to assess data quality, clean the dataset, and identify meaningful patterns in customer behavior and churn.

## Objectives
- Perform data quality checks.
- Identify missing values and duplicate records.
- Validate data types.
- Detect outliers using the IQR method.
- Clean and prepare the dataset.
- Perform exploratory data analysis (EDA).

## Tools Used
- Microsoft Excel
- GitHub

## Dataset Description
The dataset contains 15 customer records and 11 columns, including customer demographics, subscription details, charges, contract types, support tickets, payment methods, and churn status.

## Task 1: Data Quality Audit
The following checks were performed:
- Missing value analysis.
- Duplicate CustomerID identification.
- Numeric data type validation.
- Numeric record count validation.
- Outlier detection using the IQR method.

**Audit Results:**
- No missing values found.
- No duplicate CustomerIDs found.
- All five numerical columns passed validation.
- No IQR outliers identified.

## Task 2: Data Cleaning
- Created a separate Cleaned_Data worksheet.
- Preserved the original RAW DATA worksheet.
- Retained all 15 customer records.
- No records required removal or correction based on the completed audit checks.

## Task 3: Exploratory Data Analysis
In progress.

## Project File
[Download Excel Workbook](https://github.com/KHarshita0502/INTERNSHIP/blob/main/Customer_Churn_Task1_Data_Quality_EDA.xlsx) 



# Customer Churn – Business KPI Dashboard (Excel)

Task 2 of my Data Analytics virtual internship. This project focuses on building an Excel dashboard to analyse customer churn, retention, revenue at risk and customer segments.

## Dataset

15 customer records containing tenure, subscription type, monthly charges, contract type, payment method and churn status.

## KPI Definitions

| KPI             | Definition                                | Value (No Filters) |
| --------------- | ----------------------------------------- | -----------------: |
| Total Customers | Total number of customers                 |                 15 |
| Churn Rate      | Churned customers ÷ total customers       |             46.67% |
| Retention Rate  | Retained customers ÷ total customers      |             53.33% |
| Revenue at Risk | Monthly charges of churned customers      |             409.93 |
| Average Tenure  | Average number of months customers stayed |               18.8 |

## Filters

The dashboard is designed with filters for:

- Contract Type
- Tenure Group (0–12, 13–24 and 25+ months)
- Payment Method

## Planned Charts

1. Churn Rate by Contract Type
2. Churned vs Retained Customers
3. Revenue at Risk by Payment Method
4. Churn Rate by Tenure Group

## Key Findings

- Month-to-Month contracts account for all 7 churned customers in this sample.
- Churn is higher among customers with shorter tenure.
- Debit Card customers have the highest revenue at risk in this sample.
- These findings are indicative because the dataset contains only 15 customers.

## How I Built It

- Imported and cleaned the customer churn dataset in Excel.
- Created a Tenure Group helper column using an IF formula.
- Calculated key business KPIs using Excel formulas.
- Prepared Data Validation dropdowns for dashboard filtering.
- Planned charts to communicate churn and revenue patterns.

## Tools

Microsoft Excel (Tables, Data Validation, SUMPRODUCT, IF formulas and Charts) 

## project file

![Churn rate by contract type](Churn%20rate%20by%20contract%20type%20Task%202.png)

![Churned vs retained customers](Churned%20vs%20retained%20customers%20Task%202.png)

![Revenue at risk by payment method](Revenue%20at%20risk%20by%20payment%20method%20Task%202.png)

![Churn rate by tenure group](Churn%20rate%20by%20tenure%20group%20Task%20%202.png)


The Excel workbook contains the original dataset, data audit, and cleaned dataset.

## Conclusion
The initial data quality assessment confirmed that the dataset was complete, consistent in its checked numeric fields, and contained no duplicate customer IDs or IQR outliers. The dataset was retained for further exploratory analysis.
