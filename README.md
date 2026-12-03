# Amazon India Sales Dashboard

**Student:** Yuvashree  
**Tool Used:** Microsoft Power BI  
**Project Title:** Amazon India Sales and Business Performance Analysis

## 1. Project Overview
The project focuses on analysing Amazon India's sales performance, profitability, product categories, order statuses, payment methods and geographical distribution.
The dashboard is designed for business managers, particularly non-technical users, to understand business performance through interactive visualisations, key performance indicators (KPIs) and charts. It helps management identify sales trends, profitable categories and areas requiring improvement.

## 2. Dataset
The project uses an Amazon India Sales dataset containing:
- **Total Records:** 10,000 rows
- **Total Columns:** 13
- **Date Range:** January 2024 – August 2026
- **Data Format:** Excel (.xlsx)
- **Visualisation Tool:** Microsoft Power BI

### Dataset Columns
1. Order_ID – Unique order identification number.
2. Order_Date – Date on which the order was placed.
3. Category – Product category.
4. Product – Name of the product.
5. Quantity – Number of units purchased.
6. Unit_Price_INR – Price per unit in Indian Rupees.
7. Discount_Pct – Discount percentage.
8. Total_Sales_INR – Total sales value in Indian Rupees.
9. Profit_INR – Profit earned from the order.
10. Payment_Method – Method used for payment.
11. Fulfillment – Order fulfillment method.
12. Order_Status – Current status of the order.
13. Ship_State – Indian state where the order was shipped.

### Project Requirements
The project brief required four major dashboard sections:

**1. Overall Sales & Profit Performance**
- Total Sales
- Total Profit
- Total Orders
- Total Units Sold
- Average Order Value
- Profit Margin Percentage
- Monthly Sales and Profit Trends

**2. Category & Product Performance**
- Category-wise Sales
- Category-wise Profit
- Category-wise Units Sold
- Top 10 Products by Sales

**3. Order Status & Revenue Loss**
- Delivered Orders
- Shipped Orders
- Returned Orders
- Cancelled Orders
- Return Rate Percentage
- Cancellation Rate Percentage
- Category-wise Returns and Cancellations

**4. Payment, Fulfillment & Geographic Performance**
- Sales and Profit by Payment Method
- Sales and Profit by Fulfillment Method
- State-wise Sales
- State-wise Profit
- State-wise Orders

## 3. Data Preparation
The dataset was imported into Microsoft Power BI and prepared for analysis.

### Data Quality Checks
- Checked for missing values.
- Checked for duplicate records.
- Verified column names and data consistency.
- Converted Order_Date into Date format.
- Converted Quantity into Whole Number format.
- Converted sales, profit and price fields into Decimal Number format.
- Verified categorical fields such as Category, Payment_Method, Fulfillment and Order_Status.

### Measures Created
The following DAX measures were created:

- Total Sales
- Total Profit
- Total Orders
- Total Units
- Average Order Value
- Profit Margin %
- Delivered Orders
- Shipped Orders
- Returned Orders
- Cancelled Orders
- Return Rate %
- Cancellation Rate %
- Category Returns
- Category Cancellations

### Treatment of Cancelled and Returned Orders
Cancelled and returned orders were retained in the dataset to analyse order status and calculate return and cancellation rates.
They were separately identified using the Order_Status column.
The dashboard uses these records to understand order-related issues. Sales and profit figures are based on the supplied Total_Sales_INR and Profit_INR fields. These figures should not automatically be interpreted as net realised revenue after refunds unless refund adjustments are available.

## 4. KPI Definitions
The following DAX measures were used:

**Total Sales**
Total Sales =
SUM('Sheet1'[Total_Sales_INR])

**Total Profit**
Total Profit =
SUM('Sheet1'[Profit_INR])

**Total Orders**
Total Orders =
DISTINCTCOUNT('Sheet1'[Order_ID])

**Total Units Sold**
Total Units =
SUM('Sheet1'[Quantity])

**Average Order Value**
Average Order Value =
DIVIDE([Total Sales], [Total Orders], 0)

**Profit Margin %**
Profit Margin % =
DIVIDE([Total Profit], [Total Sales], 0)

**Return Rate %**
Return Rate % =
DIVIDE([Returned Orders], [Total Orders], 0)

**Cancellation Rate %**
Cancellation Rate % =
DIVIDE([Cancelled Orders], [Total Orders], 0)

## 5. Dashboard Preview
The Power BI project contains four interactive dashboard pages:

**Dashboard 1 – Sales & Profit Performance**
Shows overall business performance through KPI cards and monthly sales and profit trends.

**Dashboard 2 – Category & Product Performance**
Displays category-wise sales, profit, units sold and the Top 10 products by sales.

**Dashboard 3 – Order Status & Revenue Loss**
Highlights delivered, shipped, returned and cancelled orders, including return and cancellation rates.

**Dashboard 4 – Payment & Geographic Performance**
Analyses payment methods, fulfillment methods and state-wise business performance.

<img width="1530" height="782" alt="Screenshot 2026-12-03 135743" src="https://github.com/user-attachments/assets/16cce9cc-f275-4b28-968f-589d494f7744" />
<img width="1526" height="773" alt="Screenshot 2026-12-03 135804" src="https://github.com/user-attachments/assets/9c3ff800-89d9-4bbb-b102-7b595649170e" />
<img width="1523" height="775" alt="Screenshot 2026-12-03 135848" src="https://github.com/user-attachments/assets/61337592-5f61-4703-a3cf-a66155bb1284" />
<img width="1522" height="777" alt="Screenshot 2026-12-03 135907" src="https://github.com/user-attachments/assets/4104b043-4a3e-46bd-b709-d72d44eba96e" />

## 6. Key Findings
1. **Sales Performance:** Total sales reached **₹155.79M**, with a total profit of **₹33.17M** across **10K** total orders (averaging **₹15.58K** per order).
2. **Product Performance:** The highest-selling product category was **Electronics & Mobiles**, generating sales of **₹123M** (123.3M) and **₹26.1M** in profit.
3. **Order Performance:** Out of 10K total orders, **8K** were delivered, **868** were shipped, **485** were returned, and **500** were cancelled—resulting in a return rate of **4.85%** and a cancellation rate of **5.00%**.
4. **Payment Performance:** The payment method generating the highest sales was **UPI** (approximately **₹58.7M** in sales and **₹12.7M** in profit), while **Amazon (FBA)** led fulfillment methods.
5. **Geographical Performance:** The highest-sales state was **Maharashtra**, contributing **₹28M** in sales, **₹6.0M** in profit, and **1,840** total orders.

## 7. Recommendations
1. **Improve Product Performance:** Focus on high-performing product categories and identify opportunities to increase sales in low-performing categories.
2. **Reduce Returns:** Analyse frequently returned categories and identify possible product quality or customer satisfaction issues.
3. **Reduce Cancellations:** Investigate cancellation patterns and improve order processing and customer communication.
4. **Optimise Fulfillment:** Compare fulfillment methods to identify opportunities to improve delivery efficiency.
5. **Strengthen Regional Sales:** Focus on states with lower sales and develop suitable regional marketing strategies.

## 8. How to Use the Dashboard
The dashboard is designed to help managers explore business performance easily.
Users can:
- Navigate between the four dashboard pages.
- Compare sales and profit across different product categories.
- Identify the Top 10 products by sales.
- Analyse delivered, shipped, returned and cancelled orders.
- Compare payment and fulfillment methods.
- Identify states generating the highest sales and profit.
- Select chart categories to cross-filter other visuals where Power BI interactions are enabled.

The dashboard presents information visually, reducing the need to manually analyse large Excel datasets.

## 9. Limitations

- The analysis is limited to the data available in the supplied Excel dataset.
- Customer-level demographics and buying behaviour are not included.
- Advertising expenditure and marketing campaign performance are not available.
- Refund amounts and actual post-refund revenue are not separately provided.
- The dashboard analyses historical data and does not currently predict future sales.
- External factors affecting sales, such as competition and seasonal market changes, are not included.

## Conclusion

The Amazon India Sales Dashboard provides a consolidated view of sales, profitability, product performance, order status, payment methods, fulfillment and geographical performance.

By converting raw sales data into meaningful visual insights, the project helps management understand business performance, identify operational challenges and make data-driven decisions.
