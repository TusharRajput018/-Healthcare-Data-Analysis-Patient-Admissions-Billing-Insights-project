# Methodology

## 1. Project Objective

The objective of this project is to analyze hospital patient data to understand admission trends, treatment costs, length of stay, and healthcare service utilization.
The dashboard is designed to help healthcare administrators monitor operational efficiency and identify patterns across medical conditions, hospitals, and insurance providers.

---

## 2. Data Source

Two datasets were used in this project:

* **Raw Dataset:** `Healthcare_Raw_Dataset.xlsx`
* **Cleaned Dataset:** `Healthcare_Dataset.xlsx`

The raw dataset contained patient-level hospital records including demographic details, admission information, billing amount, and treatment data.

---

## 3. Data Understanding

The dataset included the following key fields:

* Patient Information: Name, Age, Gender, Blood Type
* Medical Details: Medical Condition, Medication, Test Results
* Hospital Information: Hospital, Doctor, Room Number
* Admission Data: Admission Type, Date of Admission, Discharge Date
* Financial Data: Billing Amount, Insurance Provider

---

## 4. Data Cleaning & Preparation

The raw dataset required preprocessing before analysis. The following steps were performed in Excel:

### 4.1 Standardization

* Corrected inconsistent text formatting in **patient names, hospitals, and doctors**.
* Ensured consistent capitalization and removed irregular entries.

### 4.2 Date Formatting

* Converted *Date of Admission* and *Discharge Date* into proper date format.
* Enabled time-based analysis.

### 4.3 Derived Columns Created

New analytical fields were created:

* **Month of Admission** → extracted from Date of Admission
* **Year of Admission** → extracted for trend analysis
* **Length of Stay** → calculated as:

[
Length\ of\ Stay = Discharge\ Date - Date\ of\ Admission
]

This allowed evaluation of hospital utilization and patient duration.

### 4.4 Data Validation

* Checked for missing or incorrect billing values.
* Ensured numeric formatting for **Billing Amount**.
* Verified categorical fields like Admission Type and Insurance Provider.

### 4.5 Insurance Mapping

Insurance providers were mapped to an **Insurance Type** category using lookup logic to classify payer groups.

---

## 5. Data Modeling in Power BI

The cleaned dataset was imported into Power BI for visualization.

Steps performed:

* Verified correct data types (Date, Numeric, Text).
* Created calculated measures using DAX.
* Structured the dataset for KPI-driven analysis.
* Enabled filtering by Admission Type, Medical Condition, and Insurance Provider.

---

## 6. KPI Development

The following key performance indicators were designed:

* Total Patients Admitted
* Total Billing Amount (Revenue Indicator)
* Average Length of Stay
* Admissions by Medical Condition
* Admissions by Hospital
* Insurance Provider Distribution
* Admission Type Comparison (Emergency vs Elective vs Urgent)

---

## 7. Dashboard Design Approach

The dashboard was structured to support executive-level decision making:

* **Top Section:** High-level KPIs (Patients, Billing, Stay Duration)
* **Middle Section:** Comparison across Medical Conditions and Hospitals
* **Bottom Section:** Trends over time (Year / Month of Admission)
* Interactive slicers allow dynamic filtering by:

  * Admission Type
  * Insurance Provider
  * Year of Admission

---

## 8. Validation of Analysis

Results were cross-checked using Excel pivot tables to ensure consistency between the cleaned dataset and dashboard aggregations.

---

## 9. Tools Used

* **Microsoft Excel** — Data cleaning and transformation
* **Power BI** — Data modeling and visualization
* **DAX** — KPI calculations and measures

---

## 10. Outcome

This methodology enabled transformation of raw hospital data into a structured analytical model, allowing meaningful insights into patient flow, cost patterns, and healthcare service utilization.
