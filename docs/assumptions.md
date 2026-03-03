# Assumptions – Healthcare Data Analysis

1. Each row in the Fact_Healthcare table represents one patient admission.
2. Billing Amount is assumed to be final and inclusive of all charges.
3. Length of Stay was derived by calculating the difference between Discharge Date and Date of Admission.
4. Month and Year of Admission columns are assumed to be correctly derived from the Date of Admission.
5. Dim_Calendar contains unique admission dates to maintain a one-to-many relationship with the fact table.
6. Discharge Date is included in Dim_Calendar for reference and descriptive analysis.
7. Doctor and Hospital relationships are maintained through the Dim_Doctor table.
8. Insurance Provider and Insurance Type mappings are assumed to be accurate as per the Insurance Master table.
9. A patient may appear multiple times in the dataset if they have multiple admissions.
10. Medication and Test Results are treated as descriptive attributes and not clinical evaluations.
11. No external adjustments such as inflation, currency conversion, or medical cost normalization were applied.
