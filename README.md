# SWYNEX – Clean Transaction Records

## Project Overview

This project was completed as part of Task 01 of the Data Analyst Internship at SWYNEX Technologies. The objective is to clean, transform and validate a simulated retail transaction dataset using Microsoft Excel Power Query.

## Tools and Technologies

- Microsoft Excel
- Power Query
- Power Query M Language
- CSV
- GitHub

## Project Objectives

- Identify and remove exact duplicate transactions.
- Identify invalid transaction dates.
- Detect missing unit prices.
- Standardize product category labels.
- Quarantine invalid transaction records.
- Calculate sales amounts for non-returned transactions.
- Perform data validation and reconciliation.

## Data Cleaning Workflow

Raw Data → Data Inspection → Duplicate Removal → Data Validation → Quarantine Invalid Records → Category Standardization → Sales Calculation → Quality Log → Validation Testing

## Data Cleaning Results

| Metric | Record Count |
|---|---:|
| Original Records | 525 |
| Exact Duplicates Removed | 25 |
| Records After Deduplication | 500 |
| Invalid Dates Only | 9 |
| Missing Prices Only | 7 |
| Records With Both Issues | 1 |
| Quarantined Records | 17 |
| Accepted Records | 483 |
| Reconciliation Difference | 0 |

## Key Achievements

- Achieved 92% data acceptance.
- Removed 25 exact duplicate records.
- Identified and quarantined 17 invalid transactions.
- Achieved zero record reconciliation difference.
- Standardized product categories.
- Calculated sales amounts for eligible transactions.

## Validation Testing

The validation process covers:

1. Normal Input Testing
2. Empty Input Testing
3. Constraint Violation Testing

Actual test outcomes and supporting evidence are documented in the validation files.

## Reproducibility

Download the working Excel workbook, update the source CSV path in Power Query and select Refresh All to reproduce the cleaning workflow.

## Limitations

- The dataset represents a simulated retail business.
- Missing unit prices are quarantined rather than estimated.
- Sales amounts are calculated only for non-returned transactions.

## Conclusion

This project demonstrates practical skills in data cleaning, data transformation, data quality management, validation and reproducible analytical workflows using Microsoft Excel Power Query.

## Author

Nikhil Pentapalli

Data Analyst Intern – SWYNEX Technologies
