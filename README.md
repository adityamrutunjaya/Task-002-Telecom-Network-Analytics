# Task 002 – Telecom Network & Customer Experience Analytics

## Project Overview

This project explores telecom customer demographics, network usage, network complaints, and billing behaviour using Python and Jupyter Notebook.

The goal is to identify patterns in network service issues, compare customer and city-level service indicators, review payment behaviour, and create an illustrative customer risk indicator from complaint and payment information.

The analysis is documented in `Task_002.ipynb`. The source Excel workbook is provided as `Task_002_Dataset.xlsx`.

## Dataset

The Excel workbook contains four worksheets:

| Worksheet | Records | Description |
|---|---:|---|
| `customers` | 500 | Customer type, age, city, and signup date |
| `network_usage` | 6,000 | Daily data usage, call minutes, and network type |
| `network_issues` | 3,000 | Network issue type, issue date, resolution time, and resolution status |
| `billing` | 5,000 | Bill date, bill amount, and payment status |

The usage, network issue, and billing dates range from 1 January 2022 to 18 June 2024.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Excel (`.xlsx`)
- SQL Server / T-SQL (relational schema and example queries)
- Tableau (dashboard build plan)

## Analysis Performed

1. Loaded and inspected the four Excel worksheets.
2. Checked data types, missing values, duplicate records, and customer-key relationships.
3. Standardised text fields and converted date columns.
4. Created month/year fields and a high-usage flag using a documented threshold of 5 GB per usage record.
5. Built city-wise network issue summaries and pivot tables.
6. Aggregated usage, complaints, and billing data into customer-level profiles.
7. Created a rule-based customer risk score using issue volume, unresolved issues, and payment problems.
8. Explored city-level network performance, payment behaviour, and 4G/5G usage patterns.
9. Included a SQL Server relational schema and example queries.
10. Outlined Tableau dashboards and exported cleaned data for further analysis.

## Key Metrics and Findings

The supplied workbook contains:

- 500 customers
- 6,000 network usage records
- 3,000 network issue records
- 5,000 billing records
- 303 unresolved network issues
- 992 delayed or failed billing records
- Average issue resolution time of approximately 36.40 hours
- Average bill amount of approximately 1,100.69

The city-level analysis reports Mumbai with the highest number of network issues per 100 customers (approximately 629.23), followed by Chennai (approximately 619.78). This is a descriptive comparison and should be considered alongside customer counts and resolution times.

The rule-based customer risk indicator classifies 120 customers as High, 294 as Medium, and 86 as Low risk. The score is an analyst-defined prioritisation indicator, not a trained predictive model.

## Visualisations

The notebook includes charts for:

- Customer counts by city
- Network issue volume by city
- Monthly network issue trend
- Billing payment status distribution

It also generates city-level performance summaries and customer risk comparisons.

## How to Run

1. Download or clone this repository.
2. Install Python and Jupyter Notebook.
3. Install the required Python libraries:

   ```bash
   pip install pandas numpy matplotlib openpyxl
   ```

4. Keep `Task_002.ipynb` and `Task_002_Dataset.xlsx` in the same folder.
5. Open `Task_002.ipynb` in Jupyter Notebook or JupyterLab.
6. Run the notebook cells from top to bottom.

## Important Limitations

- The dataset does not contain an explicit churn field or cancellation date. Therefore, the notebook does not calculate actual churn or train a churn prediction model.
- The customer risk score is rule-based and uses analyst-defined thresholds and weights. It should be validated before operational use.
- The 5 GB high-usage threshold is an analysis assumption, not a threshold supplied by the dataset.
- The 4G/5G comparison is indicative and is not a controlled experiment. Customers may have usage records for more than one network type.
- Associations between network issues and payment behaviour do not establish causation.

## Repository Structure

```text
Task-002-Telecom-Network-Analytics/
├── README.md
├── Task_002.ipynb
└── Task_002_Dataset.xlsx
```

## Author

**Aditya Rajabansi**

Data Analytics Project
