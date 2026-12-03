# SWYNEX Technologies – Data Analyst Internship

## Task 01: Clean Transaction Records

**Project:** Retail Profitability Analysis  
**Tool Used:** Microsoft Excel Power Query

### 1. Objective
To clean and validate a simulated retail transaction dataset for further sales and profitability analysis.

### 2. Input Dataset
- Source: retail-sales-raw.csv
- Original records: 525
- Original fields: 8

### 3. Data Cleaning Methodology
- Inspected duplicate order IDs.
- Removed exact duplicate records while retaining the first occurrence.
- Validated transaction dates using the yyyy-MM-dd format.
- Identified missing unit prices.
- Quarantined invalid records.
- Standardized category labels.
- Calculated sales amounts for non-returned transactions.

### 4. Expected Data Cleaning Results
- Exact duplicates removed: 25
- Quarantined records: 17
- Accepted records: 483
- Reconciliation difference: 0

### 5. Validation
Three validation scenarios are planned: normal input, empty input and constraint violation. Actual results and evidence will be recorded in validation-results.csv.

### 6. Assumptions and Limitations
- Return status 0 represents non-returned transactions.
- Return status 1 represents returned transactions.
- Category labels are standardized using capitalization and trimming.
- Missing prices are not replaced with estimated values.
- Sales amounts for returned transactions are left blank.
- The dataset represents a simulated retail business.

### 7. Reproduction Instructions
Open the working Excel workbook, configure the source CSV path in Power Query and select Refresh All. Compare the generated outputs with the quality log.

### 8. Conclusion
The objective is to produce a clean and validated dataset suitable for subsequent retail sales and profitability analysis. Final completion status will be updated after validation.