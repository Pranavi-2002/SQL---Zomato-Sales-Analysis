
# Zomato Data Analysis: A Deep Dive with SQL

## Overview

This project is a comprehensive analysis of a Zomato-like food delivery service's database. It showcases advanced SQL skills to solve real-world business problems, transforming raw data into actionable insights. The primary goal is to demonstrate proficiency in complex query writing, data modeling, and business intelligence, skills crucial for a Product Analyst role.

The analysis covers key business areas including:

  * **Customer Behavior and Segmentation:** Understanding customer ordering patterns, identifying high-value customers, and analyzing churn.
  * **Restaurant Performance:** Evaluating restaurant revenue, popularity, and operational metrics.
  * **Operational Efficiency:** Analyzing delivery times, rider performance, and sales trends.

This repository contains the complete project, from database setup and data cleaning to the final SQL queries and their business implications.

## Table of Contents

1.  Project Structure
2.  Tools and Technologies
3.  Data Model and ERD
4.  Database Setup and Initialization
5.  Data Cleaning
6.  Business Problems and SQL Solutions
7.  Conclusion
8.  Contributors
9.  Disclaimer

## Project Structure

The project is organized as follows:

  - **`data/`**: Contains all the raw `.csv` files used for populating the database (`customers.csv`, `orders.csv`, `restaurants.csv`, `riders.csv`, `deliveries.csv`).
  - **`erd - zomato.png`**: The Entity-Relationship Diagram illustrating the database schema.
  - **`zomato.sql`**: SQL script for creating the database schema, including all tables and relationships, all the data analysis i did.
 

## Tools and Technologies

  * **Database:** MySQLWorkbench
  * **Language:** SQL
  * **Key SQL Concepts Applied:**
      * Joins (INNER, LEFT)
      * Common Table Expressions (CTEs)
      * Window Functions (`RANK()`, `DENSE_RANK()`, `LAG()`)
      * Aggregate Functions (`COUNT()`, `SUM()`, `AVG()`)
      * Date/Time Functions (`EXTRACT`, `TO_CHAR`)
      * Subqueries
      * Conditional Logic (`CASE` statements)

## Data Model and ERD

The database follows a schema designed to capture the core entities of a food delivery platform: customers, restaurants, orders, riders, and deliveries. The relationships between these entities are visualized in the ERD below.
<img width="1326" height="772" alt="erd - zomato" src="https://github.com/user-attachments/assets/7dcfbbfc-f19a-4444-b20d-1e5e7b043c8f" />


## Database Setup and Initialization

The database `zomato` is created and populated using the provided SQL scripts.

### 1\. Dropping Existing Tables

To ensure a clean setup, we first drop any existing tables.

```sql
DROP TABLE IF EXISTS deliveries;
DROP TABLE IF EXISTS Orders;
DROP TABLE IF EXISTS customers;
DROP TABLE IF EXISTS restaurants;
DROP TABLE IF EXISTS riders;
```

### 2\. Creating Tables

The tables are created with appropriate primary keys, foreign keys, and constraints to maintain data integrity.

```sql
-- 2. Creating Tables
CREATE TABLE restaurants (
    restaurant_id SERIAL PRIMARY KEY,
    restaurant_name VARCHAR(100) NOT NULL,
    city VARCHAR(50),
    opening_hours VARCHAR(50)
);

CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    reg_date DATE
);

CREATE TABLE riders (
    rider_id SERIAL PRIMARY KEY,
    rider_name VARCHAR(100) NOT NULL,
    sign_up DATE
);

CREATE TABLE Orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT,
    restaurant_id INT,
    order_item VARCHAR(255),
    order_date DATE NOT NULL,
    order_time TIME NOT NULL,
    order_status VARCHAR(20) DEFAULT 'Pending',
    total_amount DECIMAL(10, 2) NOT NULL,
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id),
    FOREIGN KEY (restaurant_id) REFERENCES restaurants(restaurant_id)
);

CREATE TABLE deliveries (
    delivery_id SERIAL PRIMARY KEY,
    order_id INT,
    delivery_status VARCHAR(20) DEFAULT 'Pending',
    delivery_time TIME,
    rider_id INT,
    FOREIGN KEY (order_id) REFERENCES Orders(order_id),
    FOREIGN KEY (rider_id) REFERENCES riders(rider_id)
);
```

## Data Cleaning

Data integrity is paramount for accurate analysis. A key step in this project was handling missing values. For example, `total_amount` in the `orders` table could have nulls, which would skew financial calculations. This was addressed by updating `NULL` values to `0`.

```sql
-- Example: Handling NULLs in total_amount
UPDATE orders
SET total_amount = COALESCE(total_amount, 0);
```

## Business Problems and SQL Solutions

 I have placed all the business problems i have resolved and there querys in the zomato.sql file.

## Conclusion

This project successfully demonstrates the power of SQL in extracting meaningful insights from a transactional database. By tackling distinct business challenges, this analysis showcases a strong capability in data manipulation, problem-solving, and deriving actionable intelligence. The queries, ranging from simple aggregations to complex window functions and CTEs, provide a comprehensive view of customer behavior, restaurant performance, and operational logistics, laying the groundwork for data-driven decision-making in a fast-paced food delivery business.

## Disclaimer

All customer names and data used in this project are computer-generated using AI and random functions. They do not represent real data associated with Zomato or any other entity. This project is solely for learning and educational purposes, and any resemblance to actual persons, businesses, or events is purely coincidental.
