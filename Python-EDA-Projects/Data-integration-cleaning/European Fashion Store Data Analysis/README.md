# Retail Store Data Integration & Cleaning

## Project Overview
This project focuses on integrating multiple CSV datasets from a retail store into a single consolidated dataset and performing data cleaning and validation using Python and Pandas.

The goal is to create a reliable dataset that can be used for further Exploratory Data Analysis (EDA).

## Objectives
- Combine multiple datasets using appropriate merge operations.
- Understand relationships between tables and validate merge keys.
- Handle missing values and duplicate records.
- Correct data types and inspect categorical values.
- Validate numerical values, dates, and business rules.
- Identify and document potential data-quality issues.

## Tools & Technologies
- Python
- Pandas
- Jupyter Notebook

## Key Activities

### 1. Data Integration
- Loaded multiple CSV files.
- Examined dataset structures, columns, and relationships.
- Checked primary and foreign keys.
- Used Pandas `merge()` to combine related datasets.
- Validated merged records and resolved column naming conflicts.

### 2. Data Cleaning & Validation
- Investigated missing values and their causes.
- Checked duplicate rows and duplicate business keys.
- Corrected data types.
- Checked categorical inconsistencies and whitespace.
- Validated numerical ranges and pricing calculations.
- Checked date consistency and campaign periods.
- Verified item-level and sale-level totals.
- Investigated campaign discount inconsistencies.

## Key Findings
- Consolidated dataset: **2,253 rows × 34 columns**.
- No duplicate rows or duplicate item IDs.
- Missing campaign and stock values were investigated and explained.
- All 905 sale-level totals matched the sum of their item totals.
- Identified date and campaign discount inconsistencies for further investigation.

## Outcome
Created a consolidated and validated retail dataset, ready for Exploratory Data Analysis (EDA).

The project demonstrates practical use of Pandas for multi-table data integration, data cleaning, and business-rule validation.
