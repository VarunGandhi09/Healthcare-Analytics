# 🏥 Healthcare Analytics — Patient Flow Analysis

## Project Overview
SQL-based analysis of 9,216 patient records using MS SQL Server Management Studio (SSMS).
Covers wait time analysis, admission rates, demographic equity, data quality cleansing,
and quarterly volume trends across 7 hospital departments.

## Dataset
Source: [Kaggle — Healthcare Analytics Patient Flow Data](https://www.kaggle.com/datasets/hassanjameelahmed/healthcare-analytics-patient-flow-data)
- 9,216 patient records
- 11 columns covering demographics, wait time, admission, and satisfaction

## Tools Used
- MS SQL Server Management Studio (SSMS)
- Database: HealthcareAnalyticsDB

## Queries Covered
| # | Query | Purpose |
|---|---|---|
| 1 | Dataset Overview & Data Quality | Validate data completeness |
| 2 | Avg Wait Time by Department | Identify bottleneck departments |
| 3 | Admission Rate by Age Group | Demographic care planning |
| 4 | Satisfaction by Race & Gender | Equity analysis |
| 5 | Gender Data Quality Fix | Data cleansing |
| 6 | Quarterly Volume Trend | Seasonal staffing insights |
| 7 | Department Admission Rate | Resource allocation |

## Files
| File | Description |
|------|-------------|
| `healthcare_analytics_patient_flow_data.csv` | Raw dataset from Kaggle |
| `Healthcare_Analytics_Project_Report.docx` | Full project documentation |
| `queries.sql` | All SQL queries (coming soon) |

## Key Insights
- Average patient wait time: 35.3 minutes
- ~72% of satisfaction scores missing — key data gap identified
- ~58% of patients had no department referral (walk-ins)
- Gender dirty value detected and corrected
- 7 departments analyzed for admission rates and wait times
