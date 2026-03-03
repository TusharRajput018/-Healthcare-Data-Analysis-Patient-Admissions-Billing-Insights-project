# Healthcare Data Analysis – Patient Admissions & Billing Insights

## 1. Project Overview

This project focuses on analyzing healthcare admission data to understand patient demographics, treatment patterns, length of stay behavior, and billing trends across hospitals.

The analysis transforms raw healthcare records into structured insights that support hospital management, financial planning, operational efficiency, and strategic decision-making.

---

## 2. Business Objectives

The key objectives of this healthcare data analysis are:

- Analyze patient demographics across age groups, gender, and medical conditions  
- Evaluate billing patterns by admission type, insurance, and length of stay  
- Track total admissions and patient growth over time  
- Identify medical condition trends by age group  
- Support decisions related to financial optimization and hospital operations  

---

## 3. Problem Statement

Healthcare institutions generate large volumes of patient data, but without structured analytics, they struggle to:

- Monitor admission trends  
- Identify cost-driving medical conditions  
- Understand billing distribution patterns  
- Track length of stay variations  
- Evaluate insurance contribution to total revenue  

This project addresses these challenges through structured data analysis and KPI-driven reporting.

---

## 4. Proposed Solution

This project implements a structured healthcare analytics workflow that:

- Cleans and preprocesses admission data using Excel and Power Query  
- Standardizes dates and derives key metrics (e.g., Length of Stay)  
- Develops KPI measures using DAX  
- Applies star-schema data modeling for scalable analysis  
- Generates interactive reports for operational and financial insights  

---

## 5. Tools & Technologies

- Excel – Data cleaning, transformation, and pivot analysis  
- Power Query – Data preprocessing and standardization  
- Power BI – Data modeling and interactive reporting  
- DAX – KPI calculations and time-based analysis  
- Git & GitHub – Documentation and version control  

---

## 6. Dataset Overview

The dataset contains healthcare admission records including:

- Patient demographics  
- Hospital details  
- Admission type  
- Insurance information  
- Billing amounts  
- Length of Stay (LOS)  
- Treatment data  

---

## 7. Data Model Structure

The project follows a star schema data model to ensure scalable KPI analysis, optimized performance, and clear separation between transactional data and descriptive attributes.

### Fact Table

Fact_Healthcare

Contains measurable healthcare transaction data.

Key Columns:
- Patient ID  
- Admission Date  
- Discharge Date  
- Length of Stay (LOS)  
- Admission Type  
- Medical Condition  
- Billing Amount  
- Insurance Type  
- Doctor ID  

This table stores all quantitative metrics used for KPI calculations and trend analysis.

---

### Dimension Tables

Dim_Patient
- Patient ID  
- Age  
- Gender  
- Age Group  

Dim_Calendar
- Date  
- Year  
- Month  
- Quarter  
- Month Name  

Used for time-based analysis such as monthly trends and year-over-year growth.

Dim_Doctor
- Doctor ID  
- Doctor Name  
- Specialization  

Dim_Insurance
- Insurance Type  
- Insurance Category  

---

### Relationships

- Fact_Healthcare → Dim_Patient (Patient ID)  
- Fact_Healthcare → Dim_Calendar (Admission Date)  
- Fact_Healthcare → Dim_Doctor (Doctor ID)  
- Fact_Healthcare → Dim_Insurance (Insurance Type)  

All relationships follow a one-to-many structure, where dimension tables filter the fact table.

---

### Modeling Approach

- Star schema for simplified query performance  
- Central fact table for measurable metrics  
- Dimension tables for filtering and segmentation  
- Optimized for DAX-based KPI calculations and time intelligence analysis  .

---

## 8. Dashboard Overview

### Page 1 – Patient Demographics
Insights into patient distribution by age group, gender, medical condition, admission type, and growth trends.
![image alt](https://github.com/TusharRajput018/-Healthcare-Data-Analysis-Patient-Admissions-Billing-Insights-project/blob/bac18da6f3c27be4703b37fd2ce0f07d9baa824b/images/dashboard_view1.png)

### Page 2 – Admission & LOS Trends
Analysis of patient admissions over time and average length of stay across age groups, gender, and admission categories.
![image alt](https://github.com/TusharRajput018/-Healthcare-Data-Analysis-Patient-Admissions-Billing-Insights-project/blob/bac18da6f3c27be4703b37fd2ce0f07d9baa824b/images/dashboard_view2.png)

### Page 3 – Treatment & Billing Analysis
Billing patterns by admission type, LOS bucket, medical condition, insurance type, and monthly billing trends to identify cost drivers.
![image alt](https://github.com/TusharRajput018/-Healthcare-Data-Analysis-Patient-Admissions-Billing-Insights-project/blob/bac18da6f3c27be4703b37fd2ce0f07d9baa824b/images/dashboard_view3.png)


---

## 9. Key Insights

- Emergency and long-stay admissions contribute significantly to total billing  
- Patient volume shows steady growth over time  
- Certain medical conditions are concentrated within specific age groups  
- Average length of stay varies by admission type  
- Insurance type strongly influences billing distribution  

---

## 10. Functional Capabilities

- Data cleaning and validation  
- Derived metric calculation (Length of Stay)  
- KPI development using DAX  
- Demographic and financial segmentation  
- Trend and time-series analysis  
- Structured reporting  

---

## 11. Non-Functional Considerations

- Accurate metric standardization  
- Scalable star-schema modeling  
- Reproducible analytical workflow  
- Clear visual communication  

---

## 12. Limitations

- Historical static dataset  
- No predictive modeling implemented  
- No real-time hospital system integration  

---

## 13. Future Enhancements

- Admission forecasting using predictive models  
- Patient readmission risk modeling  
- Real-time hospital data integration  
- Deployment via Power BI Service  

---

## 14. Repository Structure

````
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
````
---

## 15. Conclusion

This project demonstrates how structured healthcare data analysis can convert raw patient records into meaningful operational and financial insights.

It provides a scalable analytical foundation for admission trend monitoring, billing optimization, and data-driven hospital management decisions.
