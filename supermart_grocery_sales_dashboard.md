# Supermart Grocery Sales Dashboard
**Student:** SABOORA NASEEM | **Tool used:** Excel

## 1. Project overview :
- The Supermart Grocery business has sales data , but management needs a simple way to understand its overall business performance.
- Currently, important information about sales , profit , products , discounts and geographical performance is spread across the dataset.
- Management needs an interactive dashboard that converts raw sales data into meaningful insights , helping them identify business performance and make informed decisions without manually examining the complete dataset.
  

## 2. Dataset 
- Number of rows : 9,995
- Number of columns : 12
- Date range : 1/1/2015 - 1/12/2018
- Each section of the brief asked for :
1. understand overall sales performance.
2. understand product performance.
3. understand profit and discount.
4. understand geopraphic performance.


## 3. Data preparation- 
Checks done: No missing and duplicate values are found.

- Fields I created: 
1. order_month column is created using exisiting order_date column to analyze monthly sales and profitability trends.
2. converted transaction dates into month-year format ( JAN-15 ).

-  Number Formatting :
1. Sales column - Applied Indian Rupee currency formatting.
2. Profit column - Applied Indian rupee currency formatting.

- How I treated cancelled and returned orders: no cancelled and returned orders data found.


## 4. KPI definitions
1. Total Sales = =SUM('RAW DATA'!H2:H9995) ; sum of total sales.
2. Total profits = =SUM('RAW DATA'!J2:J9995) : sum of total profit.
3. Profit Margin % = =SUM('RAW DATA'!J2:J9995)/SUM('RAW DATA'!H2:H9995) ; profits/sales.
4. Total orders =COUNTA of all order_ids.
5. Average order value = total sales/number of orders.
- [NOTE - FORMULAS ARE USED IN WORKSHEETS AT REQUIRED PLACES ACCORDING TO THE CELL REFERENCES]


## 5.DASHBOARD PREVIEW
- original dataset : [Supermart Grocery Sales - Retail Analytics Dataset.xlsx](https://github.com/user-attachments/files/36029738/Supermart.Grocery.Sales.-.Retail.Analytics.Dataset.xlsx)
- DASHBOARD .XLSX FILE - [Supermart Grocery Sales SN WORKBOOK.pdf](https://github.com/user-attachments/files/36117596/Supermart.Grocery.Sales.SN.WORKBOOK.pdf)
- DASHBOARD PDF -[Supermart Grocery Sales SN WORKBOOK.pdf](https://github.com/user-attachments/files/36256790/Supermart.Grocery.Sales.SN.WORKBOOK.pdf)
- DASHBOARD PREVIEW - <img width="1696" height="734" alt="image" src="https://github.com/user-attachments/assets/f1606d3b-4279-4f73-83cd-4bf94aa9cda4" />
- OBJECTIVE SCREENSHOTS:
- OBJ 1 - <img width="1378" height="798" alt="image" src="https://github.com/user-attachments/assets/c5c06c88-922a-4b3e-a91b-265b704321e6" />
- OBJ 2 - <img width="1729" height="571" alt="image" src="https://github.com/user-attachments/assets/0e8edd12-0550-4907-816e-43f58ee290da" />
- OBJ 3 - <img width="1907" height="696" alt="image" src="https://github.com/user-attachments/assets/a4652cf6-4d5b-4d11-8302-a08817725467" />
- OBJ 4 - <img width="1558" height="736" alt="image" src="https://github.com/user-attachments/assets/25875746-fa05-412a-b653-9c6c95cec295" />


## 6. Key findings
- OVERALL BUSINESS PERFORMANCE :
1. Total sales reached ₹ 14,956,982 , generating a total profit of ₹ 37,47,121 with profit margin approximately 25.02% .
2. The business recorded 9,994 orders with average order value (AOV) of approximately ₹ 1,497.
   
- PRODUCT PERFORMANCE :
1. Eggs, Meat and Fish recorded the highest sales at ₹ 22,67,401 , generating a profit of ₹ 5,67,357.
2. Snacks generated the highest category level profits of ₹ 5,68,179  with profit margin of 25,395 at category level, despite lower sales than eggs , meat and fish.
3. Oil and Masalas recorded the lowest category-level profit of ₹4,97,859 and the lowest profit margin of 24.43%.
   
- PROFITABILITY AND DISCOUNT ANALYSIS :
1. Category-level profit does not consistently increase with higher average discounts.
2. Snacks generated the highest average discount at 23.03%, but generated comparatively lower profit.
   
- GEOGRAPHIC PERFORMANCE :
1. WEST was the leading region, generating ₹479,8,743 in sales and ₹11,92,005 in profit , whereas EAST ranked second , contributing ₹42,48,368 in sales.
2. Kanyakumari recorded highest city-level sales at ₹7,06,784 and Vellore generated the highest city-level profit at ₹1,74,073.
3. North recorded unusually low sales of ₹1,254 and profit of ₹401.
   
- SALES TREND ANALYSIS :
1. Sales and profit fluctuated over the observed period rather than following a consistent upward trend.


## 7.Business Recommendations
1. OPTIMIZE PRODUCT CATEGORY PERFORMANCE : maintain strong inventory availability for eggs , meat and fish as it generates the highest category sales. Focus on expanding the snacks category , which generates the highest profit and profit margin despite lower sales than eggs, meat and fish. Investigate the cost structure and pricing strategy of oil and masalas to identify opportunities in improvising profits

2. IMPROVE DISCOUNT STRATEGIES : Review discount policies across categories, particularly Beverages, which has the highest average discount but comparatively lower profit. Analyze product-level profitability before introducing additional discounts. Consider testing targeted promotions instead of applying similar discount strategies across all categories.

3. STRENGTHEN REGIONAL PERFORMANCE : Maintain and strengthen business operations in the WEST region, which contributes the highest sales and profit. Explore opportunities to improve sales performance in EAST and central regions through marketing , product availability and promotions. investigate the unusually low sales recorded in the NORTH region to identify possible data inconsistencies or operational issues. Monitor whether discounts increase sales volumes enough to compensate for reduced margins.

4. FOCUS ON CITY-LEVEL OPPORTUNITIES : Prioritize inventory planning and customer retention strategies in Kanyakumari , the highest sales city. Study the business factors contributing to Vellore's highest city level profit and identify practices that could be replicates in other cities. identify cities with comparatively lower sales and profit for targeted promotional campaigns.

5. MONITOR SALES TRENDS : Analyze periods of significant sales fluctuations to identify possible seasonal patterns or changes in customer demand. Align inventory and promotional planning with periods of stronger sales activity. Regularly monitor sales and profit trend to identify emerging performance issues.


 ## 8.Expected Business impact 
 These recommendations aim to improve category profitability, optimize discount allocation, strengthen regional sales performance , improve inventory planning  and support data-driven business decisions.


 ## 9.How to use Dashboard
 The Supermart grocery sales dashboard provides an interactive overview of business performance across sales, profitability, product categories, regions, cities and time.
 - KPI indicators: KPI's show total sales, total profits, regional performance, city performance, total orders and average order value.
 - Analyze sales trends: use the sales trend chart to understand the changes in sales and profits over time. sales trend can be tracked from 2015 to 2018 using the quarterly, half yearly and annual sales table.
 - Explore product performance : Examine category wise sales, profit , and discount patterns to identify high performing and low performing categories. Review the discount vs profit scatter plot to explore the relationship between average discounts and category level profit.
 - Detailed worksheets : navigate through the detailed worksheets to examine the underlying pivot tables, calculations, slicers and detailed analysis.


## 10. Project Limitations
1. Limited data availability - The analysis is completely based on the fields provided in the dataset. Information such as inventory , costs , operating expenses and marketing expenditure is not included.
2. Discount analysis - The relationship between discounts and profit is does not establish a causation . other factors like product cost and sales volume may influence profits.
3. Predictive analysis - The project focuses in historical data analysis and does not include sales forecasting or predictive modeling .
4. Online environment - The project was developed using excel online . Due to its limitations , slicers could not be added to the dashboard. The dashboard provides summary of findings. Detailed analysis , pivot tables, charts and slicers are available on the individual objective worksheets. 






