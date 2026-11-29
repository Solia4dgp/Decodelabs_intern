# 📊 SQL Data Analysis 

## 🎯 Objective

Use SQL queries to extract insights from a dataset.

## 📁 Dataset Description

The dataset contains 14 columns covering order details, customer information, product details, payment methods, shipping information and order status.

## 💻 SQL Concepts Applied

### 1. SELECT Queries

- Retrieved all records from the dataset.
- Selected specific columns for analysis.

```
SELECT * FROM orders;
```
<img width="807" height="409" alt="Table" src="https://github.com/user-attachments/assets/eea71ba9-c542-49c7-8cea-220259e3f6b5" />

```
SELECT
"OrderID","Product","Quantity","UnitPrice","PaymentMethod","OrderStatus"
FROM orders;
```

<img width="784" height="306" alt="table 2" src="https://github.com/user-attachments/assets/5ecd98be-c015-461c-b197-76f97cc2c528" />

### 2. WHERE Clause

- Filtered records based on specified conditions.

```SELECT * FROM orders
WHERE "OrderStatus" = 'Delivered';
```

<img width="763" height="349" alt="where" src="https://github.com/user-attachments/assets/19fd2d8b-6bc5-444a-a349-d618463d8259" />

### 3. ORDER BY Clause

- Sorted records to examine order values and other dataset attributes.

```
SELECT
"OrderID","Product","TotalPrice"
FROM orders
ORDER BY "TotalPrice" DESC;
```

<img width="796" height="371" alt="order by" src="https://github.com/user-attachments/assets/d32613c8-0cf6-4dc7-8d26-218fb036c9c7" />

### 4. GROUP BY Clause

- Grouped records by product, order status and payment method.

```
SELECT "Product",
COUNT("OrderID") AS Total_Orders
FROM orders
GROUP BY "Product"
ORDER BY Total_Orders DESC;
```

<img width="710" height="290" alt="group by" src="https://github.com/user-attachments/assets/5d74e701-0f2c-4e74-a749-c0887a5e36f4" />

### 5. Aggregate Functions

Applied the following functions:

- COUNT() – Counted order records.
- SUM() – Calculated total sales revenue.
- AVG() – Calculated average order value.

```
SELECT COUNT(*) AS Total_Orders,
SUM("TotalPrice") AS Total_Revenue,
AVG("TotalPrice") AS Average_Order_Value
FROM orders;
```

<img width="759" height="401" alt="aggregate" src="https://github.com/user-attachments/assets/2e662992-dc55-4ed9-ad91-9dad864c13b7" />

### Combinations
```
SELECT"OrderStatus",
COUNT(*) AS Number_of_Orders,
SUM("TotalPrice") AS Total_Revenue,
AVG("TotalPrice") AS Average_Order_Value
FROM orders
GROUP BY "OrderStatus"
ORDER BY Total_Revenue DESC;
```

<img width="785" height="332" alt="end" src="https://github.com/user-attachments/assets/924b97e0-88a9-42ba-90fc-161ece7b6bbf" />

```
SELECT "PaymentMethod",
COUNT(*) AS Total_Transactions,
SUM("TotalPrice") AS Total_Sales
FROM orders
GROUP BY "PaymentMethod"
ORDER BY Total_Sales DESC;
```

<img width="770" height="399" alt="end 2" src="https://github.com/user-attachments/assets/6ba791ef-c8f5-45f9-9c18-31ba42861f71" />

## 📈 Analysis Areas

- Order volume
- Product performance
- Sales revenue
- Order status distribution
- Payment method distribution

## 💡 Skills Demonstrated

- SQL querying
- Data extraction and filtering
- Data sorting and grouping
- Aggregate functions
- PostgreSQL

