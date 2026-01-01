# SQL Beginner Challenge #14: Filtering Ranges with BETWEEN

**Difficulty:** Beginner  
**Estimated time:** 10–15 minutes  
**Concepts:** `BETWEEN`, range filtering, inclusive boundaries  

This challenge introduces how to filter rows that fall within a numeric range using the `BETWEEN` operator—a common pattern in pricing, dates, and thresholds.

---

## 🧠 The Problem

A product manager asks:

> “Show me all products priced between **30 and 100**.”

You need to return only the products whose prices fall within that range.

---

## 📊 Table Schema

### `products`

| Column Name | Type | Description |
|------------|------|-------------|
| product_id | INTEGER | Unique product ID |
| name | TEXT | Product name |
| category | TEXT | Product category |
| price | DECIMAL | Product price |

---

## 🧪 Sample Data

| product_id | name | category | price |
|-----------:|------|----------|------:|
| 101 | Wireless Mouse | Accessories | 24.99 |
| 102 | Mechanical Keyboard | Accessories | 89.00 |
| 103 | 27-inch Monitor | Displays | 229.99 |
| 104 | USB-C Hub | Accessories | 34.50 |
| 105 | Laptop Stand | Workspace | 39.99 |
| 106 | Webcam | Accessories | 59.99 |

---

## ✅ Requirements

Your query must:

- Return:
  - `name`
  - `price`
- Include only products priced **between 30 and 100**
- Use the `BETWEEN` operator
- Not use `SELECT *`

---

## ✍️ Your Task

Write a SQL query that fulfills the requirements.

```sql
-- Write your query here

