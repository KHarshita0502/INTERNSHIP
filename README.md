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


# Segmentation and Risk Score Model (Excel)

Task 3 of my Data Analytics virtual internship. I split customers into behavior-based segments and built a transparent, rule-based churn-risk score.

## 1. Features
**Used:** Contract Type, Tenure Months, Support Tickets. They show the clearest link to churn and are easy to explain.

**Excluded:**
- Churn: it is the outcome, so using it in the score would leak the answer. It is only used to check the score.
- Gender and Age: scoring by these is unfair and hard to defend.
- Monthly Charges and Subscription Type: they move together. Monthly Charges is used only to size revenue.
- Payment Method: small groups, and the pattern is explained by contract type.


## 2. Customer segments
Each customer falls into exactly one segment, checked in this order:

1. **Loyal Long-Term:** Two Year contract
2. **Stable Mid-Term:** One Year contract
3. **New and Frustrated:** Month-to-Month, tenure 12 months or less and 4 or more tickets
4. **Month-to-Month Watchlist:** all other Month-to-Month customers

| Segment | Customers | Churned | Churn Rate | Monthly Revenue | Avg Tenure | Avg Tickets |
|---|---:|---:|---:|---:|---:|---:|
| New and Frustrated | 5 | 5 | 100% | 279.95 | 4.6 | 4.8 |
| Month-to-Month Watchlist | 2 | 2 | 100% | 129.98 | 13.0 | 3.0 |
| Stable Mid-Term | 4 | 0 | 0% | 259.96 | 19.8 | 1.5 |
| Loyal Long-Term | 4 | 0 | 0% | 599.96 | 38.5 | 0.5 |

All 7 churned customers are in the two Month-to-Month segments. Loyal Long-Term holds 47% of monthly revenue and none of it has churned.


## 3. Churn-risk score
The score is 0 to 100, the sum of three rules. All point values sit in a visible `Score_Rules` sheet, so anyone can read or change them.

| Feature | Condition | Points |
|---|---|---:|
| Contract | Month-to-Month | 40 |
| Contract | One Year | 15 |
| Contract | Two Year | 0 |
| Tenure | 12 months or less | 30 |
| Tenure | 13 to 24 months | 15 |
| Tenure | 25 months or more | 0 |
| Tickets | 3 or more | 30 |
| Tickets | 2 | 15 |
| Tickets | 0 or 1 | 0 |

**Bands:** Low is below 40, Medium is 40 to 69, High is 70 or more.


### Check against real churn
The score never uses the Churn column, so this is a fair comparison.

| Risk Band | Customers | Churned | Churn Rate |
|---|---:|---:|---:|
| High | 7 | 7 | 100% |
| Medium | 2 | 0 | 0% |
| Low | 6 | 0 | 0% |


### Edge cases
I tested 10 hand-made customers on the boundaries: 12 vs 13 months, 24 vs 25 months, 2 vs 3 tickets, a score of exactly 40, a brand-new customer, and the highest and lowest possible customers. Each expected result was worked out by hand first, and all 10 passed.


## 4. Recommended retention actions
| Segment | Action | Why |
|---|---|---|
| New and Frustrated | Call new Month-to-Month customers in their first 30 days and fix repeated support issues | All 5 churned and they average 4.8 tickets |
| Month-to-Month Watchlist | Offer a discounted switch to a One Year plan | Both churned, and no One Year customer churned |
| Stable Mid-Term | Offer an incentive to upgrade to a Two Year plan at renewal | None churned, and Two Year has the longest tenure |
| Loyal Long-Term | Keep them with loyalty perks and watch for rising ticket counts | 47% of monthly revenue, none churned |


## Limits
- The sample has only 15 customers.
- I chose the point values after looking at these same customers, so the clean result above is expected. It is not proof that the score works on new customers. It needs testing on separate data.
- The recommended actions are ideas to test on a small group first, not proven fixes.

## How to reproduce
1. Load the CSV into an Excel table named `ChurnData`.
2. Add the `Segment` column with a nested `IF` formula.
3. Put the point values and bands in the `Score_Rules` sheet.
4. Add the `Risk Score` and `Risk Band` columns, which read their values from `Score_Rules`.
5. Compare the bands with the Churn column, using `SUMPRODUCT`.

## Tools
Microsoft Excel (tables, IF, SUMPRODUCT, data validation of results with edge cases)


# Executive Analytics Capstone

Task 4 of my Data Analytics virtual internship. I combined my earlier analysis into a short executive deck: five insights, the impact in ranges, the limits of the data, and a recommended action.

**Analysis workbook:** (https://github.com/KHarshita0502/INTERNSHIP/blob/main/TASK-4%20Executive%20Analytics%20Capstone.xlsx)
**Deck (PowerPoint):**  (https://github.com/KHarshita0502/INTERNSHIP/blob/main/Task%204%20Executive%20Analytics%20Capstone.pptx)


Task 4 of my Data Analytics virtual internship. I combined my earlier analysis into a short executive deck: five insights, the impact in ranges, the limits of the data, and a recommended action.


## The story
**Problem:** 7 of 15 customers (46.67%) have left. That is 409.93 of monthly revenue, which is 32% of the total 1,269.85, or about 4,919 a year.

**Five insights**
1. **Churn sits in Month-to-Month contracts:** 7 of 7 Month-to-Month customers left; 0 of 8 on One Year or Two Year plans.
2. **Churn happens early:** 6 of 6 customers with 12 months or less left; 1 of 5 at 13-24 months; 0 of 4 at 25+ months.
3. **Support tickets are an early warning:** 7 of 7 customers with 3 or more tickets left; 0 of 8 with 0-2 tickets.
4. **Churn is costly:** the lost revenue is about a third of monthly revenue.
5. **The best customers are safe and valuable:** Two Year customers hold 47% of monthly revenue (599.96) and none has left.

**Recommendation: pilot three retention actions**
- Call new Month-to-Month customers in their first 30 days and fix repeated support issues.
- Offer a discounted switch to a One Year plan to the other Month-to-Month customers.
- Trigger outreach at the third support ticket.

## Expected impact
| Scenario | Share of at-risk revenue saved | Monthly saved | Yearly saved |
|---|---:|---:|---:|
| Low | 10% | 40.99 | 491.92 |
| Medium | 25% | 102.48 | 1,229.79 |
| High | 40% | 163.97 | 1,967.66 |

## Assumptions
- Future customers behave like these 15: the same contract mix and the same churn pattern.
- The 10%, 25% and 40% rates are illustrative scenarios, not measured results.
- Revenue means monthly charges only. The cost of the actions is not subtracted.
- Yearly figures are monthly × 12. The data has no currency, so amounts are in currency units.

## Limitations
- Only 15 customers, so one customer moves a churn rate by about 7 percentage points.
- The first three insights overlap: all 7 churned customers are Month-to-Month and have 3 or more tickets. The data cannot show which is the real driver.
- The data shows association, not cause. Tickets may be a symptom of leaving.
- The risk score from Task 3 was built on these same customers and needs testing on new data.
- The data has no dates, so I cannot tell whether churn is rising or falling.

**Next step:** run a small pilot, measure churn before and after, then scale.

## Tools
Microsoft Excel and PowerPoint)
**Dataset:** [customer_churn_sample.csv](customer_churn_sample.csv) (15 customers)

## The story
**Problem:** 7 of 15 customers (46.67%) have left. That is 409.93 of monthly revenue, which is 32% of the total 1,269.85, or about 4,919 a year.

**Five insights**
1. **Churn sits in Month-to-Month contracts:** 7 of 7 Month-to-Month customers left; 0 of 8 on One Year or Two Year plans.
2. **Churn happens early:** 6 of 6 customers with 12 months or less left; 1 of 5 at 13-24 months; 0 of 4 at 25+ months.
3. **Support tickets are an early warning:** 7 of 7 customers with 3 or more tickets left; 0 of 8 with 0-2 tickets.
4. **Churn is costly:** the lost revenue is about a third of monthly revenue.
5. **The best customers are safe and valuable:** Two Year customers hold 47% of monthly revenue (599.96) and none has left.

**Recommendation: pilot three retention actions**
- Call new Month-to-Month customers in their first 30 days and fix repeated support issues.
- Offer a discounted switch to a One Year plan to the other Month-to-Month customers.
- Trigger outreach at the third support ticket.

## Expected impact
| Scenario | Share of at-risk revenue saved | Monthly saved | Yearly saved |
|---|---:|---:|---:|
| Low | 10% | 40.99 | 491.92 |
| Medium | 25% | 102.48 | 1,229.79 |
| High | 40% | 163.97 | 1,967.66 |

## Assumptions
- Future customers behave like these 15: the same contract mix and the same churn pattern.
- The 10%, 25% and 40% rates are illustrative scenarios, not measured results.
- Revenue means monthly charges only. The cost of the actions is not subtracted.
- Yearly figures are monthly × 12. The data has no currency, so amounts are in currency units.

## Limitations
- Only 15 customers, so one customer moves a churn rate by about 7 percentage points.
- The first three insights overlap: all 7 churned customers are Month-to-Month and have 3 or more tickets. The data cannot show which is the real driver.
- The data shows association, not cause. Tickets may be a symptom of leaving.
- The risk score from Task 3 was built on these same customers and needs testing on new data.
- The data has no dates, so I cannot tell whether churn is rising or falling.

**Next step:** run a small pilot, measure churn before and after, then scale.

## Tools
Microsoft Excel and PowerPoint

