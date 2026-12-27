# Amazon India Sales Dashboard
Student: Naveen Bajaj | **Tool Used:** Excel
## 1. Project Overview: 
The main objective of this project is to design a simple and easy-to-understand management dashboard for Manoj to
submit to his manager, Ravi, who comes from a non-technical background.
The dashboard will provide a clear overview of Sales, Profit, Products, Orders, Customer Order Status, Payment,
Fulfilment, and Geographic Performance in one place. It will present important business information through simple charts,
graphs, and KPIs, enabling Ravi to quickly understand the overall business performance without requiring technical
knowledge.
## 2. Dataset
10001 Rows, 13 columns, Date range 01/01/2024:30/08/2026.
## 3. Data Preparations
Checks Done: [Missing Values, Duplicates, Data Types]
Treatment of Cancelled and Returned Orders: I have disclosed Cancelled and Returned Orders Saperately.
## KPI Definitions
1. Total Sales - Sum of Total_Sales_INR for all orders[=SUM(Data!H2:H10001)].
2. Profit Margin % - Total Profit ÷ Total Sales × 100[=SUM(Data!I2:I10001)/SUM(Data!H2:H10001)].
3. Return Rate % - Returned orders ÷ all orders × 100[=COUNTIF(Data!L2:L10001,"Returned")/COUNTA(Data!A2:A10001)].
## Dashboard Preview
Amazon India Dashboard.pdf
## Key Findings
1. Overall: sales are ₹15.58 Cr and profit ₹3.32 Cr (21.3% margin), from 10,000 orders and 24,926 units. The average order is ₹15,579.
2. Growth is recent: 2025 was almost flat against 2024 (sales up 0.7%). January–August 2026 is up 7.5% on the same months of 2025, and profit is up 9.6%.
3. Heavy reliance on one category: Electronics & Mobiles brings in 79% of sales and profit.
4. Five products carry the business: Laptop Backpack, Power Bank, 5G Smartphone, Wireless Earbuds and Smartwatch also make up 79% of sales.
5. Uneven category growth: comparing January–August 2026 with 2025, Home & Kitchen grew 11%, Electronics 8% and Beauty 7%. Apparel fell 6% and Pantry 12%.
6. Lost orders: 485 orders were returned (4.9%) and 500 cancelled (5.0%), worth ₹1.56 Cr, or 10% of sales.
7. Fulfilment: the share of orders returned or cancelled is 9.3% for Amazon (FBA), 10.9% for Merchant (FBM) and 11.2% for Seller Flex.
8. Payment: UPI provides 50% of sales. Cash on Delivery has fewer returned or cancelled orders (9.1%) than cards (11.0%).
9. States: Maharashtra, Karnataka and Delhi provide 49% of sales.
## Recommendations
Action;	Supporting findings;	How to judge success
1. Keep the top five products well stocked and visible;	They make up 79% of sales,	No stock-outs and sales hold or grow
2. Grow Home & Kitchen as a second major category;	12% of sales, up 11% this year;	A larger share of total sales.
3. Review Apparel and Pantry range and pricing;	Down 6% and 12% this year;	Decline stops over the next two quarters.
4. Investigate cancellations and returns in Seller Flex and Merchant orders;	11.2% and 10.9% lost, against 9.3% for FBA;	Lost share moves towards 9%.
5. Start recording why orders are returned or cancelled;	₹1.56 Cr of sales is affected, and the data gives no reason;	A reason captured for every lost order.
6. Test campaigns in smaller states before spending heavily;	Kerala and Rajasthan are each about 4% of sales;	Sales growth compared with campaign cost.
## Limitations
1. Data ends on 30 August 2026, so it is about four months old.
2. It shows what happened, not why. There are no return reasons, customer details, stock levels or marketing costs.
3. There are no targets, so it cannot say whether a result is good enough.
4. The profit calculation is unknown. Margins are close to 21% almost everywhere, even at high discounts. Confirm how profit is calculated before making pricing decisions.
5. Total Sales includes returned and cancelled orders. Shipped orders also count towards profit before delivery.
6. Some views ignore the Year filter: the monthly trends and the 2026 vs 2025 comparison.
7. Updates are partly manual. New years, categories, products or states need changes to the calculations tab.
