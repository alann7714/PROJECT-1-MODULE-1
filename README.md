Healthcare Data Analysis and Insights
Overview
This project presents a comprehensive healthcare data analysis aimed at understanding patient health profiles, medical histories, and associated healthcare costs. Using Excel, the project involved rigorous data cleaning, transformation, and exploration to uncover insights that support informed decision-making for healthcare providers and policymakers(done in a sample data).
Dataset Description
The analysis integrates three tables—Customer Names, Medical Examinations, and Hospitalization Details—linked by Customer ID. Key variables include demographic details, medical conditions (BMI, HbA1C, heart issues, transplants, cancer history, major surgeries, smoker status), hospital/city tiers, and healthcare charges.-----
Key Project Steps & Objectives
1. Data Cleaning
Missing Value Analysis: Checked and identified missing values (?) across columns in the Medical Examinations and Hospitalization Details tables.
Imputation Strategy:
Filled missing month values with Sep.
Imputed missing year values using the rounded average year.
Replaced missing values in categorical fields (smoker, Hospital tier, and City tier) with their respective modes.
Imputed missing State ID entries with Unknown.
2. Data Transformation
Name Splitting: Parsed the names column into Title, First Name, and Last Name.
Numerical Standardizations: Converted NumberOfMajorSurgeries to numeric values.
Inconsistency Resolution: Audited and corrected inconsistencies in Heart Issues and smoker status.
Calculated Categorical Columns:
Weight Status: Categorized BMI into Underweight (<18.5), Normal Weight (18.5–24.9), Overweight (25.0–29.9), and Obesity (30.0+).
Diabetes Status: Classified HbA1C levels into Normal (<5.7), Prediabetes (5.7–6.4), and Diabetes (6.5+).
Date & Age Calculation:
Merged year, month, and date into a formatted Date of Birth (DD-MMM-YYYY).
Derived patient Age as of the dataset collection reference date (June 8, 2023).
Formatting: Formatted the charges column as currency ($).
3. Data Integration
Created a consolidated master worksheet named Healthcare by merging the relevant fields across all tables via VLOOKUP using Customer ID.
-----
Data Analysis & Visualizations
Cancer History & Transplants (Pie/Donut Charts)
Evaluated the distribution of cancer history split across smokers and non-smokers.
Compared total major surgeries and average HbA1C levels between patients with and without a transplant history.
Healthcare Charges Comparison (Column/Bar Charts)
Analyzed variance in healthcare charges across combined Weight Status and Diabetes Status categories.
Compared average healthcare charges across Hospital Tiers segmented by state.
Age & Health Metrics Correlation (Line/Scatter Plots)
Examined correlations between patient age, BMI, and HbA1C levels.
Visualized the relationship between patient age and total healthcare charges.
-----
Interactive Dashboard
Consolidated all key pivot tables and visual charts into a unified Excel Dashboard.
Interactive Slicers: Included dynamic slicers for Weight Status and Diabetes Status to filter health outcomes and cost distributions across the entire dataset.
# PROJECT-1-MODULE-1
