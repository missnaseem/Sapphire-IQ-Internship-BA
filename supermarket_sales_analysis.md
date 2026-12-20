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
- Generated total sales of ₹12.02 lakh across 8,523 product records and 10 outlets.
- Average sales per record were ₹140.99, with an average product rating of 3.97/5.
- Fruits & Vegetables and Snack Foods were the top sales-generating categories, while Seafood recorded the lowest sales.
- Supermarket Type 1 contributed the highest share of total sales at 65.54%.
- Low Fat products contributed 64.6% of sales, outperforming Regular products across all outlets; OUT035 recorded the highest overall sales.
- Average sales were ₹140.99, median ₹143.01, with a standard deviation of ₹62.28, showing variation across product records.
- IQR-based analysis detected no high or low outliers among the 8,523 records.

## 7. Recommendations
1. Prioritize high-performing categories: Maintain appropriate product availability for Fruits & Vegetables and Snack Foods, as they contribute significantly to overall sales.

2. Review low-performing categories: Investigate the reasons behind lower sales in categories such as Seafood. Review product assortment, availability and customer demand before making stocking decisions.

3. Evaluate outlet-level performance: Study the operational practices and product assortment of high-performing outlets such as OUT035 and compare them with lower-performing outlets.

4. Review product assortment by fat content: Since Low Fat products contribute a larger share of sales, examine their availability and assortment across outlets while continuing to monitor Regular product demand.

5. Avoid relying on visibility alone: Since the correlation between visibility and sales is almost zero, product visibility should not be treated as the only factor when making merchandising decisions.

6. Monitor average sales alongside total sales: Evaluate both total sales and average sales per record to distinguish high sales volume from stronger average record-level performance.

7. Conduct regular performance reviews: Use the dashboard periodically to identify changes in category and outlet performance.

   
## 8. Expected Business impact
- Implementing the recommendations could support the following business outcomes:

1. Improved product assortment: Better alignment of product availability with observed category-level sales patterns.

2. Better outlet-level decisions: Identification of outlets and formats that require further performance investigation.

3. More informed merchandising: Reduced dependence on visibility alone when evaluating product performance.

4. Improved sales monitoring: Regular tracking of average sales, total sales and category contributions.

5. Better resource allocation: Management can prioritize further investigation of high- and low-performing categories and outlets.

6.Evidence-based planning: Statistical analysis can help management understand sales distribution and identify potential unusual records when they occur.

7.These are expected benefits, not measured improvements. Actual business impact would need to be evaluated after implementing the recommendations.



## 9. How to use the dashboard

- The dashboard is designed to help management explore sales performance through key metrics, visualizations and interactive filters.

Step 1: Review Overall Performance

Begin with the KPI cards to understand total sales, average sales, product ratings and other key performance indicators.

Step 2: Explore Category Performance

Use the category-wise sales charts to identify leading and low-contributing product categories.

Step 3: Compare Outlet Performance

Review outlet-level and outlet-type visualizations to understand how sales contributions differ across locations and outlet formats.

Step 4: Analyze Product Fat Content

Compare Low Fat and Regular product sales across outlets to understand their respective contributions.

Step 5: Examine Visibility and Sales

Use the scatter plot and correlation result to explore the relationship between product visibility and sales.

Step 6: Review Statistical Distribution

Use the histogram to understand the distribution of sales values and the IQR analysis to review potential outliers.

Step 7: Apply Interactive Filters

Use available slicers to filter the dashboard by relevant product categories and outlet types. Compare the results under different selections to explore specific business questions.


## 10. Limitations 

The analysis provides useful insights into sales performance, but certain limitations should be considered:

- Limited time information: The dataset does not contain transaction dates, so monthly, seasonal and year-over-year sales trends cannot be examined.

- No profit or cost information: The dataset contains sales values but does not provide product costs, expenses or profit margins. Therefore, profitability cannot be evaluated.

- No customer-level information: Customer identifiers and demographic details are unavailable, limiting customer segmentation and purchasing behaviour analysis.

- No discount information: The dataset does not include discount details, so the impact of promotional pricing on sales cannot be measured.

- Limited sales relationship analysis: Correlation measures linear association and does not establish causation. Other factors may influence sales.

- Missing data treatment: Missing item weights and zero visibility values were handled through imputation. Imputed values are estimates and may differ from the original values.

- No inventory information: Stock levels and stockout records are unavailable, preventing direct analysis of inventory efficiency and product availability.

- Scope of outlier analysis: No outliers were detected using the IQR method, but this does not guarantee that every record is free from unusual business behaviour.
