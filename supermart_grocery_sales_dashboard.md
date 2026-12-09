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
- DASHBOARD PDF - [Supermart Grocery Sales SN WORKBOOK.pdf](https://github.com/user-attachments/files/36117217/Supermart.Grocery.Sales.SN.WORKBOOK.pdf)
- DASHBOARD PREVIEW - <img width="1918" height="901" alt="image" src="https://github.com/user-attachments/assets/92cf54f7-7c5b-4ce3-ab73-863d09622df0" />
- OBJECTIVE SCREENSHOTS:
- OBJ 1 - <img width="1378" height="798" alt="image" src="https://github.com/user-attachments/assets/c5c06c88-922a-4b3e-a91b-265b704321e6" />
- OBJ 2 - <img width="1729" height="571" alt="image" src="https://github.com/user-attachments/assets/0e8edd12-0550-4907-816e-43f58ee290da" />
- OBJ 3 - <img width="1898" height="721" alt="image" src="https://github.com/user-attachments/assets/04e8f829-808a-400b-8d05-68cc23f6ee78" />
- OBJ 4 - <img width="1558" height="736" alt="image" src="https://github.com/user-attachments/assets/25875746-fa05-412a-b653-9c6c95cec295" />




