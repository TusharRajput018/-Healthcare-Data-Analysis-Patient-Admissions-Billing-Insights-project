# Data Dictionary – Healthcare Data Analysis

This document describes the structure and meaning of tables used in the
Healthcare Data Analysis project.

---

## Fact_Healthcare

| Column Name | Description |
|------------|------------|
| Name | Name of the patient |
| Age | Age of the patient |
| Gender | Gender of the patient |
| Blood Type | Blood group of the patient |
| Medical Condition | Diagnosed medical condition |
| Date of Admission | Date when the patient was admitted |
| Month of Admission | Month of patient admission |
| Year of Admission | Year of patient admission |
| Discharge Date | Date when the patient was discharged |
| Length of Stay | Number of days the patient stayed admitted |
| Doctor | Name of the treating doctor |
| Hospital | Hospital where treatment was provided |
| Insurance Provider | Insurance company name |
| Insurance Type | Type of insurance coverage |
| Billing Amount | Total billing amount for the admission |
| Room Number | Hospital room assigned |
| Admission Type | Type of admission (Emergency, Elective, etc.) |
| Medication | Medication prescribed to the patient |
| Test Results | Results of medical tests |

---

## Dim_Calendar

| Column Name | Description |
|------------|------------|
| Dates | Unique admission dates used for time-based analysis |
| Discharge Date | Corresponding discharge date |

---

## Dim_Doctor

| Column Name | Description |
|------------|------------|
| Doctor | Doctor name |
| Hospital | Hospital associated with the doctor |

---

## Insurance_Master (Excel Reference Table)

| Column Name | Description |
|------------|------------|
| Insurance Provider | Name of the insurance provider |
| Insurance Type | Type of insurance offered |

---

## Pivot_Analysis (Excel)

| Item | Description |
|-----|------------|
| Pivot Tables | Exploratory analysis created using Excel |
| Data Source | Derived from Fact_Healthcare table |
| Purpose | Used to validate KPIs and trends before Power BI modeling |
| Role | Not part of the final analytical data model |
