# Patient Readmission Prediction – Healthcare Analytics Capstone

## Project Overview
ReadmitGuard analytics solution that predicts the likelihood of patient readmission within 30 days of discharge. The project uses exploratory data analysis, SQL querying, Excel reporting, and Tableau dashboards to identify high-risk patients and support proactive clinical interventions.

## Business Problem
Hospital readmissions within 30 days increase costs and indicate gaps in care. This project analyzes patient demographics, medical history, procedures, medications, and admission details to identify patterns associated with readmission risk.

## Dataset
- Source: Diabetic Patient Encounter Data (`diabetic_data.csv`)
- Key features: Demographics, diagnoses, procedures, medications, length of stay, admission type, discharge disposition, and readmission status.

## Tools & Technologies
- **Excel**: Statistical summaries, readmission reports by gender/age, race distribution, and category counts
- **SQL**: Schema creation, aggregate queries, top diagnoses, average length of stay, readmission rates, and payer analysis
- **Python (Pandas, Matplotlib, Seaborn)**: Descriptive statistics, categorical distributions, correlation analysis, outlier detection, and EDA report
- **Tableau**: Interactive dashboards – age buckets, medication/procedure distributions, bubble charts, and multi-view dashboard

## Project Structure
excel/          → Excel analysis screenshots and charts

sql/            → SQL scripts for data loading and analysis

python/         → Jupyter notebook with full EDA

tableau/        → Tableau workbook (.twbx)
