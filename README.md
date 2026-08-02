# zepto_sql_SalesAnalysis_P1
# Zepto Retail Data Analysis – SQL Project

## Project Overview

**Project Title:** Zepto Retail Data Analysis  
**Level:** Beginner  
**Database:** `zepto`

This project is designed to demonstrate SQL skills and techniques typically used by data analysts to explore, clean, and analyze e-commerce retail data. The project involves creating a product-level database, performing data exploration, cleaning inconsistent values, and answering business questions related to pricing, discounts, inventory, and categories. This project is ideal for students who are beginning their journey in data analytics and want to strengthen their SQL fundamentals.

---

## Objectives

1. **Set up the database:** Create and structure a table for Zepto product and inventory data.  
2. **Data Cleaning:** Identify and remove invalid pricing values and standardize data.  
3. **Exploratory Data Analysis (EDA):** Analyze product categories, stock status, and duplicates.  
4. **Business Analysis:** Use SQL queries to answer real-world business questions on discounts, revenue, and product value.

---

## Project Structure

```
Zepto-SQL-Analysis/
│
├── README.md
├── data/
│   └── zepto_dataset.csv
├── sql/
│   └── zepto_analysis.sql
└── outputs/
    └── screenshots/
```

---

## 1. Database Setup

### Table Creation
```sql
DROP TABLE IF EXISTS zepto;

CREATE TABLE zepto (
    sku_id SERIAL PRIMARY KEY,
    category VARCHAR(120),
    name VARCHAR(150) NOT NULL,
    mrp NUMERIC(8,2),
    discountPercent NUMERIC(5,2),
    availableQuantity INTEGER,
    discountedSellingPrice NUMERIC(8,2),
    weightInGms INTEGER,
    outOfStock BOOLEAN,
    quantity INTEGER
);
```

---

## 2. Data Cleaning

```sql
--Check for NULL values
SELECT * FROM zepto 
WHERE name IS NULL
   OR category IS NULL
   OR mrp IS NULL
   OR discountPercent IS NULL
   OR discountedSellingPrice IS NULL
   OR weightInGms IS NULL
   OR availableQuantity IS NULL
   OR outOfStock IS NULL
   OR quantity IS NULL;

-- Remove products with zero price
DELETE FROM zepto
WHERE mrp = 0;

-- Convert paise to rupees
UPDATE zepto
SET mrp = mrp / 100.0,
    discountedSellingPrice = discountedSellingPrice / 100.0;
```

---

## 3. Exploratory Data Analysis (EDA)

```sql
-- Total number of records
SELECT COUNT(*) FROM zepto;

-- Sample data
SELECT * FROM zepto LIMIT 10;

-- Distinct product categories
SELECT DISTINCT category
FROM zepto
ORDER BY category;

-- Products in stock vs out of stock
SELECT outOfStock, COUNT(sku_id)
FROM zepto
GROUP BY outOfStock;

-- Duplicate product names
SELECT name, COUNT(sku_id) AS "Number of SKUs"
FROM zepto
GROUP BY name
HAVING COUNT(sku_id) > 1
ORDER BY COUNT(sku_id) DESC;
```

---

## 4. Business Analysis

```sql
-- Top 10 best-value products by discount
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;

-- High MRP products that are out of stock
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE AND mrp > 300
ORDER BY mrp DESC;

-- Estimated revenue by category
SELECT category,
       SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue;

-- Products with MRP > 500 and discount < 10%
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
WHERE mrp > 560 AND discountPercent < 10
ORDER BY mrp DESC, discountPercent DESC;

-- Top 5 categories by average discount
SELECT category,
       ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;

-- Best value products by price per gram
SELECT DISTINCT name, weightInGms, discountedSellingPrice,
       ROUND(discountedSellingPrice / weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;
```

---

## 5. Analysis Problems

```sql
-- Q1. Find the top 10 best-value products based on the discount percentage.
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;

-- Q2. Products with high MRP but out of stock
SELECT DISTINCT name, mrp
FROM zepto
WHERE outOfStock = TRUE AND mrp > 300
ORDER BY mrp DESC;

-- Q3. Calculate estimated revenue for each category
SELECT category,
       SUM(discountedSellingPrice * availableQuantity) AS total_revenue
FROM zepto
GROUP BY category
ORDER BY total_revenue;

-- Q4. Products where MRP is greater than 500 and discount is less than 10%
SELECT DISTINCT name, mrp, discountPercent
FROM zepto
WHERE mrp > 560 AND discountPercent < 10
ORDER BY mrp DESC, discountPercent DESC;

-- Q5. Top 5 categories offering the highest average discount percentage
SELECT category,
       ROUND(AVG(discountPercent), 2) AS avg_discount
FROM zepto
GROUP BY category
ORDER BY avg_discount DESC
LIMIT 5;

-- Q6. Price per gram for products above 100g (best value)
SELECT DISTINCT name, weightInGms, discountedSellingPrice,
       ROUND(discountedSellingPrice / weightInGms, 2) AS price_per_gram
FROM zepto
WHERE weightInGms >= 100
ORDER BY price_per_gram;

-- Q7. Group products into Low, Medium, and Bulk categories
SELECT DISTINCT name, weightInGms,
CASE 
    WHEN weightInGms < 1000 THEN 'Low'
    WHEN weightInGms < 5000 THEN 'Medium'
    ELSE 'Bulk'
END AS weight_category
FROM zepto;

-- Q8. Total inventory weight category per product
SELECT DISTINCT name, weightInGms,
CASE 
    WHEN weightInGms < 1000 THEN 'Low'
    WHEN weightInGms < 5000 THEN 'Medium'
    ELSE 'Bulk'
END AS weight_category
FROM zepto;
```

---

## Key Insights

- Certain product categories offer significantly higher discounts.  
- Several high-MRP products are frequently out of stock, indicating demand trends.  
- Revenue is concentrated in a few major categories.  
- Price-per-gram analysis helps identify the best-value products.

---

## What I Learned

- Creating and managing SQL tables.  
- Cleaning real-world datasets using SQL.  
- Performing exploratory data analysis (EDA).  
- Solving business problems using aggregation, filtering, and CASE statements.

---

**Project: Zepto Retail Data Analysis (SQL)**  
- Built and analyzed an e-commerce product database using SQL.  
- Performed data cleaning, EDA, and business analysis on pricing, discounts, and inventory.  
- Identified top discount categories, best-value products, and revenue drivers.

---

## Author

**Nikhil Mamidala**  
B.Tech – Data Science Student  

---

## GitHub Repository
**Instagram**: [Follow me for daily tips and updates](https://www.instagram.com/nikhil_.mamidala?igsh=MTc5MHNreWgwaXJ2dw==)
**LinkedIn**: [Connect with me professionally](https://www.linkedin.com/in/nikhil-mamidala-5324573a4/)


