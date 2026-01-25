 -- Global Layoffs Data Cleaning & Analysis (SQL Project)


This project focuses on cleaning, standardizing, and preparing a global layoffs finance dataset using SQL, originally sourced from Excel and converted to CSV before ingestion into a relational database.

The goal of the project is to demonstrate real-world data cleaning techniques, uncover high-quality, analysis-ready financial data, and lay a strong foundation for downstream exploratory analysis and business insights related to global workforce reductions.

This project mirrors how messy, real corporate data is handled in professional analytics environments.

-- Dataset Description

The dataset captures global layoff events across companies and industries, including:

Company name

Location

Industry

Total number of employees laid off

Percentage of workforce affected

Date of layoffs

Company funding stage

Country

Funds raised (in millions)

 Original format: Excel
  -- Converted to: CSV
  -- Analyzed using: SQL

 🧠 Skills Demonstrated;

SQL data cleaning & transformation

Window functions (ROW_NUMBER)

Data standardization & normalization

Handling missing and inconsistent data

Finance-oriented analytical thinking

Production-style data workflow design


-- Data Cleaning Process (Step-by-Step)

The cleaning process followed a structured, production-style workflow;

1. Data Staging-

To preserve the raw dataset and ensure data integrity:

A staging table was created from the original layoffs table.

All cleaning operations were performed on the staging tables only.

This practise is best used in enterprise data pipelines.

2. Duplicate Detection & Removal-

Duplicates were identified using window functions:

ROW_NUMBER() was applied across key business columns such as:

Company

Location

Industry

Layoff metrics

Date

Country

Funding details

Records with row_num > 1 were flagged as duplicates.

A Secondary Staging table was used to clean the data safely, keeping only one correct record for each event.

✅ Outcome:
All duplicate layoff records were removed without impacting valid observations.

3. Data Standardization-

Several inconsistencies were corrected to ensure analytical accuracy:

(Company Names)

Leading and trailing whitespaces were removed using TRIM().

(Industry Labels)

Industry values were standardized (e.g., all crypto-related entries unified under "crypto").

Blank industry values were converted to NULL.

(Country Names)

Trailing punctuation (e.g "United States.") was removed.

Country names were normalized for consistent grouping and filtering.

Date Formatting

Date values stored as text were converted using STR_TO_DATE().

The column was altered to a proper DATE data type to support time-series analysis which could helpful in future analysis.

4. Handling Missing Values

To resolve incomplete records:

Rows where both *total_laid_off* and *percentage_laid_off* were missing were removed, as they provided no analytical value meaning there was no way that data would be useful in our analysis.

Missing industry values were intelligently populated by:

Matching records with the same company and location

Using existing non-null industry values from related entries

This ensured maximum data retention while maintaining accuracy.

5. Final Cleanup

Temporary helper columns (such as row_num) were removed.

The final dataset contains only clean, structured, analysis-ready fields.

📈 Dataset Highlights & Observations

The dataset spans multiple countries and industries, allowing for global financial workforce analysis.

Layoffs vary significantly by:

Industry

Company funding stage

Geographic location

Many companies experienced multiple layoff events, reinforcing the importance of duplicate handling and temporal accuracy.

Cleaning revealed how inconsistent labeling and formatting can distort financial insights if left unaddressed.

These insights form a strong base for:

Trend analysis

Industry risk assessment

Workforce impact evaluation

Economic and financial storytelling

🛠 Tools & Technologies

SQL (MySQL)

Excel (initial data source)

CSV (data interchange format)

💼 Business Value

This project demonstrates the ability to:

Prepare messy financial data for decision-making

Apply SQL to real business problems

Ensure data quality before analytics or modeling

Support finance, HR, and strategy teams with reliable datasets

🧠 Skills Demonstrated

SQL data cleaning & transformation

Window functions (ROW_NUMBER)

Data standardization & normalization

Handling missing and inconsistent data

Finance-oriented analytical thinking

Production-style data workflow design


📌 Author: Daramola Adedeji 

📌 Role: Data Analyst | Business Analytics | Finance-Focused SQL Projects

Feel free to reach out to me via [Linkedin](https://www.linkedin.com/in/adedeji-daramola-729250247/)   collaboration and assistance 
