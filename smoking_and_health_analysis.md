# Smoking and Health Analysis
**Student Name**  SABOORA NASEEM  |  **Tool Used**  POWER BI
## PROJECT OVERVIEW

## DATASET

The dataset contains **10,000 patient records and 15 columns**, covering patient demographics, smoking behaviour, and health-related measurements.

| Attribute | Details |
|---|---|
| Total Records | 10,000 |
| Total Columns | 15 |
| Domain | Healthcare Analytics |
| Data Granularity | Patient-level records |
| Date Range | January 2021 – September 2026 |
| Age Range | 18–85 years |
| Regions | North, South, East, West, Central |
| Gender | Male, Female, Other |
| Smoking Categories | Current Smoker, Former Smoker, Never Smoked |

### Key Data Attributes

**1. Demographic Information**
- Age
- Gender
- Region
- Date

**2. Smoking Behaviour**
- Smoking Status
- Cigarettes Consumed Per Day
- Years of Smoking

**3. Health Indicators**
- BMI
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- Resting Heart Rate

**4. Health Condition Information**
- Diagnosed Organ Category
- Recorded Health Condition

### Smoking Status Distribution

| Smoking Status | Patient Count |
|---|---:|
| Never Smoked | 4,263 |
| Current Smoker | 3,015 |
| Former Smoker | 2,722 |
| **Total** | **10,000** |


## DATA PREPARATION

Data preparation was performed using **Power Query Editor in Power BI** to inspect, validate, and prepare the raw dataset for analysis.

### 1. Data Import
- Imported the original CSV dataset into Power BI.
- Verified the dataset structure, including 10,000 records and 15 columns.
- Examined column names, data types, and overall data distribution.

### 2. Data Quality Assessment
- Used Column Quality, Column Distribution, and Column Profile to inspect the dataset.
- Checked numerical health indicators for valid values, missing entries, errors, and unusual observations.
- Reviewed the distributions of BMI, total cholesterol, systolic BP, diastolic BP, and resting heart rate.

### 3. Data Validation
- Verified smoking status against cigarette consumption and smoking duration.
- Checked age against years of smoking for consistency.
- Examined systolic and diastolic blood pressure readings for consistency.
- Investigated unusual records without automatically treating them as incorrect.

### 4. Statistical Outlier Analysis
Applied the **Interquartile Range (IQR) method** to identify potential outliers in five numerical health indicators:

- BMI
- Total Cholesterol
- Systolic Blood Pressure
- Diastolic Blood Pressure
- Resting Heart Rate

Calculated Q1, Q3, IQR, lower bounds, and upper bounds for each indicator.

### 5. Outlier Classification
Created separate classification columns in Power Query to identify:
- Lower Potential Outlier
- Higher Potential Outlier
- Within Range

The original numerical values were retained rather than automatically removing potential outliers.

### 6. Data Loading
- Completed the Power Query preparation process.
- Applied the transformations using Close & Apply.
- Successfully loaded all 10,000 records into Power BI for further analysis using DAX and interactive visualizations.

**Preparation Tools:** Power BI, Power Query Editor, M Language, Statistical Profiling, and IQR Method.

## POWER QUERY OVERVIEW
## KPI DEFINATIONS
## DAX MEASURES
## DASHBOARD OVERVIEW
- ORIGINAL DATASET :
- DASHBOARD .PBIX FILE :
- DASHBOARD PDF FILE :
- DASHBOARD SCREENSHOTS :
- OBJECTIVES:
- OBJ 1 :
- OBJ 2 :
- OBJ 3 :
- OBJ 4 :
## KEY FINDINGS
## BUSINESS RECOMMENDATIONS
## EXPECTED BUSINESS IMPACT
## HOW TO USE DASHBOARD
## PROJECT LIMITATIONS
