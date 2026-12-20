# Supermarket Sales Analysis Dashboard
**Student:** SABOORA NASEEM  |  **Tool used:** EXCEL

## 1. Project overview :
- Business Problem : The supermarket management faces challenges in understanding overall sales performance because the available data is stored in a raw dataset. This makes it difficult to identify the best performing product categories, compare sales across different outlets ad understand patterns.
- Dashboard Audience : The dashboard is designed for the Supermarket Management Team, who need a clear overview of sales performance across product categories and store outlets to support business decisions.
- Project goal : To analyze supermarket sales data using excel and develop an interactive dashboard that presents key business metrics, category wise sales contributions, outlet comparisons and statistical insights. 

## 2. Dataset 
1. No.of Rows : 8,524
2. No.of columns : 12
3. Date range : 2011 - 2022
4. Briefs asked :
-  Overall sales performance
-  Product category and sales comparisons
-  Outlet Performance and Sales Relationships
-  Statistical Analysis of Sales

## 3. Data preparation
The dataset (**BlinkIT Grocery Data**, `8,523` records across `12` columns) was audited and prepared in Excel prior to building PivotTables, KPIs, and dashboard visuals:
- Checks done: Found 1,463 missing values in item weight. No duplicate records found.
- Typecasting : Verified and enforced proper data types in the columns.
- Category Standardization : Standardized inconsistent category labels (LF, low fat to Low Fat ; reg to regular) and trimmed consistent text casing so summary tables, charts and slicers group records accurately .
- Zero-value Imputation : Handled 526 zero visibility entries (approx 6.2%) in a new adjacent column named Imputed Item Visibility using each products item-wise non-zero average (AVERAGEIFS with ">0") to preserve SKU-level shelf display behaviour.
- Missing Value Imputation : Filled 1,436 blank item weight cells (approx 17.2%) in a new column (Imputed Item Weight) using item-wise average weight (item identifier), falling back category wise average (item type) when an item had no recorded weight across outlets.
- Currency formatting : Formatted sales with the Rupee currency symbol for clear executive and dashboard presentation while keeping underlying numeric values intact for calculations.   
- Fields I created: Imputed Item visibility , Imputed Item Weight , sales classification (for outlier analysis).
- no returned or cancelled order records are found . 

## 4. KPI definitions
- TOTAL SALES REVENUE : =SUM('BlinkIT Grocery Data'!M2:M8524)
- AVG SALES VALUE PER RECORD : =SUM('BlinkIT Grocery Data'!M2:M8524)/COUNT('BlinkIT Grocery Data'!M2:M8524)
- AVG VISIBILITY OF PRODUCTS : =AVERAGE('BlinkIT Grocery Data'!I2:I8524)
- TOTAL PRODUCTS : =COUNTA(UNIQUE('BlinkIT Grocery Data'!B2:B8524))
- TOTAL OUTLETS : =COUNTA(UNIQUE('BlinkIT Grocery Data'!E2:E8524))
- AVG PRODUCT RATING : =AVERAGE('BlinkIT Grocery Data'!O2:O8524)
- AVG SALES PER OUTLET : =SUM('BlinkIT Grocery Data'!M2:M8524)/COUNTA(UNIQUE('BlinkIT Grocery Data'!E2:E8524))
- SALES CONTRIBUTION : =sum_of_sales/grand_total
- CORRELATION BETWEEN ITEM VISIBILITY AND SALES : =CORREL('BlinkIT Grocery Data'!J2:J8524,'BlinkIT Grocery Data'!M2:M8524)
- AVG SALES : =AVERAGE('BlinkIT Grocery Data'!M2:M8524)
- MEDIAN SALES : =MEDIAN('BlinkIT Grocery Data'!M2:M8524)
- MINIMUM SALES : =MIN('BlinkIT Grocery Data'!M2:M8524)
- MAXIMUM SALES : =MAX('BlinkIT Grocery Data'!M2:M8524)
- RANGE : =maximum_sales_value - minimum_sales_value
- VARIANCE : =VAR.S('BlinkIT Grocery Data'!M2:M8524)
- STANDARD DEVIATION : =STDEV.S('BlinkIT Grocery Data'!M2:M8524)
- COEFFICENT OF VARIATION : =standard_deviation_value/average_sales_value
- Q1 : =QUARTILE.INC('BlinkIT Grocery Data'!M2:M8524,1)
- Q3 : =QUARTILE.INC('BlinkIT Grocery Data'!M2:M8524,3)
- IQR(INTERQUARTILE RANGE) : =Q3-Q1
- LOWER LIMIT : =Q1-1.5*IQR
- UPPER LIMIT : =Q3+1.5*IQR

## 5. Dashboard preview 
- Original dataset : [Supermarket Sales Analysis Dashboard (V.2).xlsx](https://github.com/user-attachments/files/36280906/Supermarket.Sales.Analysis.Dashboard.V.2.xlsx)
- DASHBOARD .XLXS FILE : [Supermarket Sales Analysis SN Dashboard.xlsx](https://github.com/user-attachments/files/36622378/Supermarket.Sales.Analysis.SN.Dashboard.xlsx)
- DASHBOARD PDF FILE : [dashboard pdf.pdf](https://github.com/user-attachments/files/36622312/dashboard.pdf.pdf)
- DASHBOARD SCREENSHOT : <img width="873" height="449" alt="image" src="https://github.com/user-attachments/assets/33a8bc3b-ab53-4335-9889-bd3258105c33" />
- OBJECTIVES:
- OBJ 1 - <img width="1720" height="627" alt="image" src="https://github.com/user-attachments/assets/041a7b15-17bd-4267-84dd-20ffc6ee98da" />
- OBJ 2 - <img width="1325" height="702" alt="image" src="https://github.com/user-attachments/assets/bcae9817-a419-49f1-9c2e-7f4513ac17a0" />
- OBJ 3 - <img width="1300" height="652" alt="image" src="https://github.com/user-attachments/assets/ba369678-ce66-4586-910f-cc294238708c" />
- OBJ 4 -
   <img width="673" height="455" alt="image" src="https://github.com/user-attachments/assets/1e519195-3ce5-4b70-b6b7-0db0b33110b3" />


## 6. Key findings
1. [A finding with a number, for example: Category X gives Y% of total sales] 
2. [Finding 2]
3. 3. [Finding 3]

## 7. Recommendations
1. [An action the business can take, and the finding that supports it]
2. [Recommendation 2]

## 8. Expected Business impact

## 9. How to use the dashboard [Which slicers and filters exist and what they do]

## 10. Limitations [What the dashboard does not cover]





















