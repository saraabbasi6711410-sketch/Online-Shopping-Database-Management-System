Online Shopping Database Management System

A complete relational database schema and implementation built using MySQL 8.0 for managing an e-commerce platform. This project handles customer records, product catalogs, shopping carts, order processing, payments, and shipment tracking.

Repository Files

• OnlineShoppingDB (4).sql – Complete SQL dump file containing table schemas, constraints, and sample records.
• OnlineShoppingDB.mwb – MySQL Workbench EER (Entity-Relationship) diagram model showing table relationships.

Database Structure (onlineshoppingdb)

The database consists of 8 normalized tables connected via Primary and Foreign Key constraints to ensure data integrity:
1. customers – Stores customer profile details (Customer_ID, Name, Email, Phone, Address).
2. categories – Organizes products into distinct categories (Category_ID, Category_Name, Description).
3. products – Manages product inventory, pricing, and category mapping (Product_ID, Product_Name, Price, Stock, Category_ID).
4. cart – Tracks active items added by customers before checkout (Cart_ID, Customer_ID, Product_ID, Quantity, Added_Date).
5. orders – Records placed orders, timestamps, total amounts, and order statuses (Order_ID, Customer_ID, Order_Date, Total_Amount, Status).
6. order_details – Stores line-item breakdowns for each order (Detail_ID, Order_ID, Product_ID, Quantity, Price).
7. payments – Manages transaction records, payment methods, and statuses (Payment_ID, Order_ID, Payment_Method, Amount, Payment_Status).
8. shipping – Tracks delivery addresses, tracking numbers, and shipment statuses (Shipping_ID, Order_ID, Shipping_Address, Tracking_Number, Delivery_Status).

Technologies Used

• Database: MySQL (v8.0) & MySQL Workbench
• Language: SQL (DDL & DML)

How to Use

1. Download OnlineShoppingDB (4).sql (and optionally OnlineShoppingDB.mwb to view the ER diagram) from this repository.
2. Open MySQL Workbench or your MySQL command-line client.
3. Create a new database (CREATE DATABASE onlineshoppingdb;) and select it (USE onlineshoppingdb;).
4. Import and execute the .sql file to generate all tables along with sample data.
