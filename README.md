# Healthcare Data Analysis – Patient Admissions & Billing Insights

## Project Overview

This project focuses on analyzing healthcare admission data to understand patient demographics, treatment patterns, length of stay behavior, and billing trends across hospitals.

The analysis transforms raw healthcare records into structured insights that support hospital management, financial planning, operational efficiency, and strategic decision-making.

---

## Business Objectives

The key objectives of this healthcare data analysis are:

- Analyze patient demographics across age groups, gender, and medical conditions  
- Evaluate billing patterns by admission type, insurance, and length of stay  
- Track total admissions and patient growth over time  
- Identify medical condition trends by age group  
- Support decisions related to financial optimization and hospital operations  

---

## Problem Statement

Healthcare institutions generate large volumes of patient data, but without structured analytics, they struggle to:

- Monitor admission trends  
- Identify cost-driving medical conditions  
- Understand billing distribution patterns  
- Track length of stay variations  
- Evaluate insurance contribution to total revenue  

This project addresses these challenges through structured data analysis and KPI-driven reporting.

---

## Proposed Solution

This project implements a structured healthcare analytics workflow that:

- Cleans and preprocesses admission data using Excel and Power Query  
- Standardizes dates and derives key metrics (e.g., Length of Stay)  
- Develops KPI measures using DAX  
- Applies star-schema data modeling for scalable analysis  
- Generates interactive reports for operational and financial insights  

---

## Tools & Technologies

- Excel – Data cleaning, transformation, and pivot analysis  
- Power Query – Data preprocessing and standardization  
- Power BI – Data modeling and interactive reporting  
- DAX – KPI calculations and time-based analysis  
- Git & GitHub – Documentation and version control  

---

## Dataset Overview

The dataset contains healthcare admission records including:

- Patient demographics  
- Hospital details  
- Admission type  
- Insurance information  
- Billing amounts  
- Length of Stay (LOS)  
- Treatment data  

---

## Data Model Structure

### Tables Used

- Fact_Healthcare – Admissions, billing, LOS, medical conditions  
- Dim_Calendar – Date attributes for time-based analysis  
- Dim_Doctor – Doctor-related information  
- Dim_Patient – Patient demographic attributes  

The model follows a star-schema structure to support scalable KPI analysis.

---

## Dashboard Overview

### Page 1 – Patient Demographics
Insights into patient distribution by age group, gender, medical condition, admission type, and growth trends.

### Page 2 – Admission & LOS Trends
Analysis of patient admissions over time and average length of stay across age groups, gender, and admission categories.

### Page 3 – Treatment & Billing Analysis
Billing patterns by admission type, LOS bucket, medical condition, insurance type, and monthly billing trends to identify cost drivers.

---

## Key Insights

- Emergency and long-stay admissions contribute significantly to total billing  
- Patient volume shows steady growth over time  
- Certain medical conditions are concentrated within specific age groups  
- Average length of stay varies by admission type  
- Insurance type strongly influences billing distribution  

---

## Functional Capabilities

- Data cleaning and validation  
- Derived metric calculation (Length of Stay)  
- KPI development using DAX  
- Demographic and financial segmentation  
- Trend and time-series analysis  
- Structured reporting  

---

## Non-Functional Considerations

- Accurate metric standardization  
- Scalable star-schema modeling  
- Reproducible analytical workflow  
- Clear visual communication  

---

## Limitations

- Historical static dataset  
- No predictive modeling implemented  
- No real-time hospital system integration  

---

## Future Enhancements

- Admission forecasting using predictive models  
- Patient readmission risk modeling  
- Real-time hospital data integration  
- Deployment via Power BI Service  

---

## Repository Structure

Healthcare-Data-Analysis/
├── README.md
├── data/
│   ├── raw/
│   └── cleaned/
├── excel/
├── powerbi/
├── dax/
├── screenshots/
├── report/
└── docs/

---

## Conclusion

This project demonstrates how structured healthcare data analysis can convert raw patient records into meaningful operational and financial insights.

It provides a scalable analytical foundation for admission trend monitoring, billing optimization, and data-driven hospital management decisions.