# Employee Attrition Overview — Power BI HR Analytics Dashboard

https://github.com/user-attachments/assets/5cde060d-ea03-4879-b4d5-8cb6130fc58c

## Project Overview
An interactive Business Intelligence report built in Microsoft Power BI to analyze workforce retention and attrition drivers across **1,470 employee records**. Before designing the visuals, the dataset was audited in Power Query to verify 100% data validity, standardize currency formatting for `MonthlyIncome`, and ensure accurate percentage calculations across all KPIs and cross-filters.

## Key Insights
* **Overall Workforce Snapshot:** Out of **1,470 employees**, **237 left** the company—an overall **16.12% attrition rate**—with a company-wide average monthly income of **$6,502.93** ($6.50K).
* **Compensation Gap:** Employees who left earned significantly less on average (**$4,787.09/month**) than those who stayed (**$6,832.74/month**)—a gap of more than **$2,045 per month**. This pattern holds across every department, with the widest gap in Human Resources ($3,715.75 vs. $7,345.98) and Research & Development ($4,108.08 vs. $6,630.33).
* **Overtime as a Primary Driver:** Employees working overtime accounted for **127 of the 237 departures** (a **30.5% attrition rate** among overtime staff), compared to **110 departures out of 1,054** non-overtime employees (**10.4% attrition rate**)—nearly triple the turnover risk.
* **Department & Demographic Breakdown:** Research & Development recorded the highest total departures (**133**), followed by Sales (**92**) and Human Resources (**12**). Across gender, attrition was **17.01%** for male employees (150 of 882) and **14.80%** for female employees (87 of 588).

## Dashboard Components
* **KPI Summary Cards:** Dynamic cards tracking *Avg Monthly Income*, *Employee Count*, *Total Attrition*, and *Attrition Rate*.
* **Overall Attrition & Attrition by Over Time:** Color-coded column charts comparing *Stayed* vs. *Left* headcount with full interactive cross-filtering.
* **Average Monthly Salary Matrix:** Department-level breakdown comparing average monthly income and headcount side by side for *Left*, *Stayed*, and *Total* populations.
* **Hierarchical Slicer:** Interactive filtering by *Gender* and *Marital Status*.

## Tools Used
* **Microsoft Power Query** — Data quality verification (100% valid column audit), currency and percentage formatting, and data preparation
* **Microsoft Power BI** — Interactive report design, DAX KPI measures, matrix reporting, and hierarchical slicers
