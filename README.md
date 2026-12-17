# VirtualWorks Data Analytics Internship
## Task 1: Data Cleaning & Structural Validation

### Project Overview
This project focuses on cleaning and validating a retail orders dataset containing 1,251 records. The objective was to improve data quality, standardize inconsistent values, identify duplicates, handle missing data and validate the dataset structure using Microsoft Excel and Power Query.

### Tools Used
- Microsoft Excel
- Power Query

### Dataset Information
The dataset contains online retail order information, including:
- Order ID and Order Date
- Customer Name
- City and State
- Category and Product
- Quantity and Unit Price
- Discount and Payment Method
- Delivery Status and Rating

### Data Cleaning Activities
1. Identified and removed 37 exact duplicate records.
2. Identified duplicate order IDs for further review.
3. Standardized date formats and data types.
4. Cleaned customer names by removing extra spaces and standardizing capitalization.
5. Standardized city names and category labels.
6. Reviewed missing values in relevant columns.
7. Identified invalid quantity values, including negative and zero quantities.
8. Standardized unit prices and discount values.
9. Standardized payment methods and delivery statuses.
10. Identified invalid ratings and created validation flags.

### Validation Summary
| Metric | Result |
|---|---:|
| Original Records | 1,251 |
| Exact Duplicate Rows Removed | 37 |
| Final Cleaned Records | 1,214 |
| Final Columns | 15 |
| Duplicate Order ID Records Identified | 6 |
| Invalid Quantity Records | 18 |
| Invalid Rating Records | 15 |

### Missing Values
Missing values were reviewed and retained where appropriate rather than replaced with unsupported assumptions.

### Deliverables
The Excel workbook contains three worksheets:
- `retail_orders_raw` – Original dataset.
- `Cleaned data` – Cleaned and validated dataset.
- `Cleaning Log` – Documentation of cleaning operations, rules applied and reasons.

### Key Learning Outcomes
- Practical experience with Excel and Power Query.
- Data cleaning and standardization.
- Duplicate detection and missing-value analysis.
- Data type conversion and structural validation.
- Documentation of data quality issues.

---
**Project:** VirtualWorks Data Analytics Internship – Task 1  
**Focus:** Data Cleaning & Structural Validation
