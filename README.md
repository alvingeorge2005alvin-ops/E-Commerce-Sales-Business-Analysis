🛒 E-Commerce Sales & Business Analysis (SQL Project)

A MySQL project that models a small e-commerce business and answers real business questions about customers, orders, revenue, and product performance using SQL. The queries progress from basic filtering to joins, aggregations, window functions, and stored procedures.

📌 Project Overview

Database-MySQL (sql_project)

Tool-MySQL Workbench

Tables-customers, orders

Total queries-25 (Beginner → Advanced)

Currency-Indian Rupees (₹)

Goals

Understand customer distribution and sign-up trends

Measure revenue by customer and by product category

Identify top customers and best-selling categories

Segment customers and orders using business rules

Practice core and advanced SQL concepts



🔍 Queries Covered

🟠 Intermediate / Advanced Queries (Q16–Q20)

Question	Concepts

16	Customers whose spending is above ₹20,000	HAVING

17	Customer who spent the most	ORDER BY, LIMIT

18	Average order value	AVG

19	Category with the highest total sales	GROUP BY, LIMIT

20	City with the most customers	COUNT, GROUP BY

🔴 Advanced — Stored Procedures, CASE, Window Functions (Q21–Q25)

Question	Concepts

21	Classify each order as High / Medium / Low value	Stored procedure, CASE

22	Rank customers by total spending	RANK() OVER

23	Rank products within each category	RANK() OVER (PARTITION BY ...), subquery

24	Classify orders by status and rank by value	Stored procedure, CASE, RANK()

25	Rank customers and segment them (Premium / Regular / Basic)	CASE, RANK()


Business rules used

Segment	Rule

Order: High Value	order value ≥ ₹50,000

Order: Medium Value	order value ≥ ₹20,000

Order: Low Value	below ₹20,000

Customer: Premium	total spent ≥ ₹60,000

Customer: Regular	total spent ≥ ₹20,000

Customer: Basic	below ₹20,000

Order status: Delivered → Completed, Pending → Waiting	Other statuses → Other

📊 Sample Insights (from the current dataset)

Based on delivered orders:

Total revenue: ₹1,38,500

Average order value: ₹34,625

Top category: Electronics (₹1,31,000), far ahead of Accessories (₹7,500)

Top customer: Abhinav P.D (₹65,000)

Customers spending above ₹20,000: Abhinav P.D and Meera Rahul

Most customers by city: Thrissur and Kochi are tied at 3 each

🧠 SQL Skills Demonstrated

Database and table design with primary and foreign keys

Filtering and sorting (WHERE, ORDER BY, LIMIT)

Aggregate functions (SUM, COUNT, AVG)

INNER JOIN and LEFT JOIN

GROUP BY and HAVING

Conditional logic with CASE

Subqueries
Window functions (RANK() OVER, PARTITION BY)
Stored procedures
