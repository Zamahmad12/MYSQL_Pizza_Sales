Pizza Sales Analysis Using MySQL

Hi there! Welcome to the Pizza Sales Analysis project. This is a beginner‑friendly SQL data analytics project where we analyze pizza sales data using MySQL. The goal is simple: ask business questions and answer them using SQL queries.

1: Project Overview

In this project, we work with 4 relational tables that store information about orders, pizzas, pizza types, and order details. By joining these tables, we perform meaningful analysis like total revenue, best‑selling pizzas, popular sizes, and sales trends over time.

This project is perfect if you are:

Learning SQL for data analytics

Practicing JOINs, GROUP BY, aggregate functions

Building projects for resume / GitHub / Power BI

2: Database Tables (4 Tables)

Let’s quickly understand the data 

1️ orders

Stores order‑level information.

order_id – Unique ID for each order

date – Order date

time – Order time

Used for time‑based analysis (daily sales, hourly trends).

2 order_details

Contains item‑level details for each order.

order_details_id – Unique row ID

order_id – Linked to orders

pizza_id – Linked to pizzas

quantity – Number of pizzas ordered

This table connects orders with pizzas.

3️  pizzas

Stores price and size information.

pizza_id – Unique pizza ID

pizza_type_id – Linked to pizza_types

size – S, M, L, XL, XXL

price – Price of the pizza

 Used to calculate revenue and analyze pizza sizes.

4️ pizza_types

Stores descriptive information about pizzas.

pizza_type_id – Unique ID

name – Pizza name

category – Veg / Chicken / Classic / Supreme

ingredients – Ingredients used

 Helps in category‑wise and type‑wise analysis.

3: Analysis Performed Using SQL

We answered real business questions using SQL queries, such as:

 Total number of orders placed

 Total revenue generated from pizza sales

 Highest‑priced pizza

 Most common pizza size ordered

 Most common quantity ordered

 Top 5 most ordered pizza types

 Category‑wise pizza sales

 Hour‑wise order distribution

 Average pizzas ordered per day

 Top 3 pizzas based on revenue

 Percentage contribution of each pizza type to total revenue

 Cumulative revenue over time

All analysis is done using:

JOIN

GROUP BY

SUM(), COUNT(), AVG()

ORDER BY

Subqueries & window functions

4: Tools & Technologies

Database: MySQL

Language: SQL

IDE: MySQL Workbench
