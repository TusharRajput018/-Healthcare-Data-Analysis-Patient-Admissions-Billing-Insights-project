#Dax Measures - Healthcare Data Analysis


This document contains all key DAX measures used in the Power BI dashboard.
Measures are grouped by business purpose for clarity.

## Core KPIs

### Total Patients
Total_Patients = countrows(Fact_Healthcare)

### Day Type
day_type = if(WEEKDAY('Dim_Calender'[Dates],2)<=5,"Weekday","Weekend")


### Age Group 
Age group = VAR a='Fact_Healthcare'[Age]
RETURN
IF(
    ISBLANK(a),"unknown",SWITCH(
        TRUE(),a<=18,"0-18",a<=35,"19-35",a<=50,"36-50",a<=65,"50-65","65+"))



### Average Billing 
Average Billing = divide(sum(Fact_Healthcare[Billing Amount]),COUNTROWS(Fact_Healthcare))

### Average Age 
Avg Age = AVERAGE ( Fact_Healthcare[Age] )

### Medication Count
Count_medication = counta(Fact_Healthcare[Medication])

### Lenght of Stay Bucket 
LOS Bucket = 
SWITCH (
    TRUE(),
    Fact_Healthcare[Avg LOS] <= 3, "Short Stay (1–3)",
    Fact_Healthcare[Avg LOS] <= 7, "Moderate Stay (4–7)",
    Fact_Healthcare[Avg LOS] <= 14, "Long Stay (8–14)",
    Fact_Healthcare[Avg LOS] >= 15, "Extended Stay (15+)"
)

### Month Number
Month_no = MONTH('Fact_Healthcare'[Date of Admission])

### Monthly Patient
Monthly Patients = [Total_Patients]

### Patient by  Length of Stay 
Patients by LOS = COUNTROWS ( Fact_Healthcare )

### Patient Year over Year Percentage 
Patients YoY % = 
DIVIDE (
    [Total_Patients]
        - CALCULATE ( [Total_Patients] , SAMEPERIODLASTYEAR ( Dim_Calender[Dates] ) ),
    CALCULATE ( [Total_Patients],SAMEPERIODLASTYEAR ( Dim_Calender[Dates] ) )
)

### Total Billing (Billion)
Totak Billing (B) = FORMAT(DIVIDE([total_billing],1000000000),"0.00""B""")

### Total Doctor 
Total Doctors = DISTINCTCOUNT(Dim_Doctor[Doctor])

### Total Rooms
Total Rooms = 
DISTINCTCOUNT ( Fact_Healthcare[Room Number] )

### Total Admission 
Total_Amdission = counta(Fact_Healthcare[Admission Type] )

### Total Billing
total_billing = sum(Fact_Healthcare[Billing Amount])
