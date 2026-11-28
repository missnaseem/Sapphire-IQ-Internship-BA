# Amazon India Sales Dashboard
**Student:** SABOORA NASEEM | **Tool used:** Excel


# 1. Project overview
Amazon India generates large volumes of sales transactions across multiple product categories, payment methods and fulfillment channels. Analysing these transactions individually makes it difficult to identify sales trends, profitability, patterns and operational issues.

This dashboard is designed in a simple and easy-to-understand management dashboard for Manoj to submit to his manager, Ravi, who comes from a non-technical background. The dashboard will help Ravi monitor sales trends, profit performance, product and order performance, customer order status, payment methods, fulfillment status and geographic performance supporting better business understanding and decision-making. 

## 2. Dataset
- Number of rows - 10,000; 
- Number of columns - 13; 
- Date range -  1/1/2024 - 30/8/2026; 
-- Briefs asked in each section:
- section 1 - Overall sales and profit performance;
- section 2 - Category and product performance;
- section 3 - Order status and revenue loss;
- section 4 - Payment, fulfillment and geographic performance
  

## 3. Data preparation
- Checks done: neither duplicate values nor missing values found in the dataset
- Fields I created: created order_month column to analyze changing sales and profit trends over the months and years.  
- How I treated cancelled and returned orders: Kept all the cancelled and returned records as provided in the dataset.Analyzed orders separately using order_status.Compared order counts and sales values to understand cancellations and returns.Did not treat cancelled or returns sales as actual financial loss statements for business because this approach provides  a more accurate picture of business performance whole helping identify potential issues in order fulfillment  , customer satisfaction and returns.
  

## 4. KPI definitions
- Total Sales = =SUM('Amazon sales raw data'!H2:H10001) ; sum of all the sales
- Profit Margin % = =SUM('Amazon sales raw data'!I2:I10001)/SUM('Amazon sales raw data'!H2:H10001) ; profits/sales
- Total orders =COUNTA of all order_ids
- Return Rate % = total orders returned / total orders
- Cancellation rate % = total orders cancelled / total orders
- [NOTE - FORMULAS ARE USED IN WORKSHEETS AT REQUIRED PLACES ACCORDING TO THE CELL REFERENCES]

  
## 5. Dashboard preview
- ORIGINAL DATASET - [Amazon Sales Data India.xlsx](https://github.com/user-attachments/files/35541806/Amazon.Sales.Data.India.xlsx)
- DASHBOARD .XLXS FILE - [Amazon Sales Data dashboard file.xlsx](https://github.com/user-attachments/files/35550555/Amazon.Sales.Data.dashboard.file.xlsx)
- DASHBOARD PDF - [Amazon Sales Data India (1).pdf](https://github.com/user-attachments/files/35541982/Amazon.Sales.Data.India.1.pdf)
- DASHBOARD SCREENSHOT- <img width="1282" height="762" alt="image" src="https://github.com/user-attachments/assets/43ff9909-8d10-4b84-86e9-d1fb78fc8153" />
- OBJECTIVES SCREENSHOTS- <img width="1250" height="719" alt="image" src="https://github.com/user-attachments/assets/58b3130b-726e-4dce-a713-56e24e0bf600" />
<img width="1740" height="862" alt="image" src="https://github.com/user-attachments/assets/5cff02d4-55d3-485e-b9db-d6bdc0cc52ba" />
<img width="1458" height="848" alt="image" src="https://github.com/user-attachments/assets/616d1745-3f87-47e2-88b4-388d41e93475" />
<img width="1310" height="866" alt="image" src="https://github.com/user-attachments/assets/a10d97a7-e1cf-464a-8d25-0e79e1d912e4" />


## 6. Key findings
1. PROFIT MARGIN TREND : The profit margin remained around 21% in 2024. It declined to approximately 14% in first half of 2025, before recovering to approximately 22% by the second half of 2025. This indicates a significant improvement in profitability during the latter half of the year.
2. CATEGORY PERFORMANCE : Electronics and mobiles is the largest category in terms of sales and profit, generating approximately 12.36 CR recorded sales. Pantry and groceries has the lowest sales contribution , indicating an opportunity to investigate its product demand and performance.
3. ORDER STATUS : out of 10,000 orders, 81.47% of were delivered , while 4.85% were returned and 5.0% were cancelled. The recorded sales value associated with returned and cancelled orders is approximately 1.56 CR , which represents 10.04% of total sales. This value is an exposure indicator, not a confirmed financial loss. 
4. PAYMENT AND GEOGRAPHIC PERFORMANCE : UPI is the leading payment method, contributing approximately 7.8 crore in sales . Amazon FBA leads fulfillment sales with contributing approximately 10.7 crore. Maharashtra is the leading state in sales and profit , generating approximately 2.9 crore in sales , Kerala has the lowest recorded sales and profits.

   
## 7. Recommendations
1. IMPROVE PROFIT MARGIN - Monitor monthly profit margins and investigate periods of decline . Review operating costs, pricing and product- level profitability to identify opportunity to maintain stronger margins.
2. IMPROVE LOW-SELLING CATEGORIES - Examine demand , product assortment and pricing in lower-performing categories such as pantry & groceries . Test targeted promotions and improve product information and customer reviews to support category growth.
3. REDUCE RETURNS AND CANCELLETAIONS - Analyze returns and cancellations patterns by category and product . Investigate possible causes such as product quality , inaccurate descriptions , delivery issues and order cancellations before implementing corrective measures. 
4. IMPROVE DELIVERY PERFORMANCE - Review fulfillment and delivery outcome across shipping methods, identify operating bottleneck and improve order handling , dispatch processes and delivery coordination to support successful order comlpetion.
5. FOCUS ON HIGH SELLING STATES - Maintain the strong performance of Maharashtra through effective inventory and service planning, investigate demand and competition in lower-performing states such as Kerala to identify realistic opportunities for expansion. 
   
## 8. How to use the dashboard
- Use the KPI cards to understand key performance indicators, including total sales, total profit, total orders, profit margin, return rate and cancellation rate .
- Use the charts to compare monthly sales, profit and category performance. top selling products , order status , payment methods, fulfillment methods and state-wise performance.
- TOP 10 filters are applied to the relevant product and state performance analyses to identify leading performers.
- Slicers are available in the objective sheets to filter detailed analysis according to the selected criteria.  
- clear the  applied filters to return to the full dataset view.
  

## 9. Limitations
- The analysis is based only on the available dataset and its recorded fields.
- The dataset does not provide the exact reasons behind returned and cancelled orders.
- The dashboard does not forecast future sales or profits.
- The analysis does not compare Amazon's performance with other performance.
- The recorded sales value associated with returned and cancelled orders is not confirmed as an actual financial loss.
- This project was developed using Microsoft Excel Online. Some advanced desktop excel features and formatting controls were limited in the online environment . These limitations affected certain dashboard customization and slicer operation. Despite these constraints , the project includes KPI calculations , pivot tables , charts interactive filters where supported and separate objective-based analyses.  
  

