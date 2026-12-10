# Data Understanding

The following is an explanation of the data sources, tables, and relationships between entities.

### A. Data sources

- Raw dataset: DataWithBaara on GitHub or [here](https://github.com/miftahcharini/SQL-Data-Analysis-Project/tree/main/datasets)
- Cleaned data: Database from the [Data Warehouse Project](https://github.com/miftahcharini/SQL-Data-Warehouse-Project)
- Data period: December 2010 – January 2014
- Number of tables: 3 tables
- Number of rows
    - gold.fact_sales: 60,398 rows
    - gold.dim_products: 295 rows
    - gold.dim_customers: 18,484 rows
- Number of columns
    - gold.fact_sales: 9 columns
    - gold.dim_products: 11 columns
    - gold.dim_customers: 10 columns
- Data Containt
    - gold.fact_sales: This data contains information on transactions made by customers
    - gold.dim_products: This data contains information about the products offered by the company
    - gold.dim_customers: This data contains information on customers who have made transactions

### B. Data Description

The following is a description of each dataset based on the data columns in each table.

1. Table: gold.fact_sales

| No | Column | Data Type | Description |
| --- | --- | --- | --- |
| 1. | order_name | nvarchar | Each row represents a single product purchased by a customer. If a customer purchases multiple products in a single transaction, each product is recorded on a separate row with the same `customer_key` and `order_date`. <br> *Example*: order_name (SO56170) is recorded in 4 rows with different `product_keys` but the same `customer_key` and `order_date`. |
| 2. | product_key | bigint | Each row represents a single product purchased by a customer, so the `product_key` can appear multiple times in this table. This means that a customer can purchase the same item multiple times. <br> *Example*: The `product_key` (46) appears 56 times in the table because it has been purchased that many times by customers. |
| 3. | customer_key | bigint | Each row represents a single product purchased by a customer, so the `customer_key` can appear multiple times in this table. This means that each customer can be recorded as having made multiple purchases, even if the transaction times are the same. <br> *Example*: The `customer_key` (2514) is recorded four times for transactions with different `product_keys` at two different times. |
| 4. | order_date | date | The date the transaction took place; since each row represents a different product, the transaction date may appear multiple times. <br> Example: `order_date` (2013-12-11) appears 3 times because the `product_key` is different, even though the `order_name` and `customer_key` are the same. |
| 5. | shipping_date | date | The date the item was shipped after the transaction was made. Date data may appear multiple times because each row represents a different product. <br> *Example*: `shipping_date` (2011-06-27) is recorded 10 times with different `product_keys`, meaning 10 different types of items have been shipped from the store. |
| 6. | due_date | date | The date the item was delivered to the customer. Date entries may appear multiple times because each row represents a different product. <br> *Example*:`due_date` (2011-07-02) appears 10 times with different `product_keys`, meaning 10 items were successfully delivered to the customer on that date. |
| 7. | sales_amount | int | This is the amount the customer must pay based on the item `price` and the `quantity` purchased. <br> *Example*: If the item price (price) is 5 and the quantity purchased (quantity) is 2, the total amount due (`sales_amount`) is $10. |
| 8. | quantity | int | The number of items purchased by the customer. Each row contains data for the same product, so a customer may purchase more than one of each product per transaction. <br> *Example*: `order_name` (SO55367) is recorded as having purchased 4 different types of products, each in a quantity of 1, on the same date. |
| 9. | price | int | The sales value for each item. This value may be the same for different items. <br> *Example*: The item with `product_key` (247) has a price of $55. Items with `product_keys` (130, 131, …) are priced at $1,000. |

2. Table: gold.dim_products

| No | Column | Data Type | Description |
| --- | --- | --- | --- |
| 1. | product_key | bigint | Each product has a different key number, ranging from 1 to 295. This column serves as the key value or link to the table gold.fact_sales. |
| 2. | product_id | int | A unique identifier for each product, though the numbers are not sequential, ranging from 210 (the smallest) to 606 (the largest). |
| 3. | product_number | nvarchar | A unique identifier for each product, consisting of a combination of numbers and letters based on the product category and name. |
| 4.| product_name | nvarchar | The name of each product offered by the company. |
| 5. | category_id | nvarchar | A unique code representing each product category. <br> *Example*: CO_RF for Road Frame Components, CO_MF for Mountain Frame Components, and so on. |
| 6. | category | nvarchar | These are the product categories available in the store, consisting of 4 categories: Accessories, Bikes, Clothing, and Components. |
| 7. | subcategory | nvarchar | These are subcategories that divide products into more specific groups. There are 37 subcategories, such as Bib-Shorts, Bike Racks, and so on. |
| 8. | maintenance | nvarchar | “Yes” and “No” indicate whether the product requires maintenance after purchase. |
| 9. | cost | int | This is the amount spent to purchase or acquire a product. <br> *Example*: The Mountain-100 Black-38 product (`product_key` = 3) requires an initial investment of $1,898. |
| 10. | product_line | nvarchar | This is a grouping of products based on terrain; there are products specifically designed for Mountain, Road, Touring, and other terrains. |
| 11. | prd_start_dt | date | The date the product was last repurchased or restocked in the warehouse to meet customer demand |

3. Table: gold.dim_customers

| No | Column | Data Type | Description |
| --- | --- | --- | --- |
| 1. | customer_key | bigint | Identifier for each customer. Each customer has a unique key number, ranging from 1 to 18,484. This column serves as the key value or link to the table gold.fact_sales.|
| 2. | customer_id | int | A unique identifier for each customer, with numbers ranging from 11,000 (the smallest) to 29,483 (the largest). |
| 3. | customer_number | nvarchar | A unique identifier for each customer, consisting of a combination of numbers and letters based on each customer’s `customer_id`.|
| 4. | first_name | nvarchar | This is the customer’s first name. |
| 5. | last_name | nvarchar | This is the customer’s last name. |
| 6. | country | nvarchar | This is the customer’s address at the time of ordering and transaction. |
| 7. | marital_status | nvarchar | Marital status, which indicates the customer’s legal marital status. Options are Married and Single. |
| 8. | gender | nvarchar | The customer’s gender; options are Male and Female. |
| 9. | birthdate | date | The customer’s date of birth. |
| 10. | create_date | date | The date the customer’s information was entered into the database. |

### C. Conceptualize The Data

The following information provides additional context for understanding the data:

- Table gold.fact_sales: Updated every time a customer makes a purchase of a specific product.
- Table gold.dim_products: Updated every time inventory is restocked or a new product line is added.
- Table gold.dim_customers: Updated every time a customer successfully registers for a store membership.

#### Narrative of The Record

- Table gold.fact_sales: Order number S043697, consisting of a product with product_key 20, was purchased by a customer with customer_key 10769 on December 29, 2010. The product was shipped from the store on January 5, 2011, and was successfully received on January 10, 2011. The order was valued at $3,578, consisting of 1 item with a sales value of $3,578.
- Table gold.dim_products: A product with product_key 1, product_id 210, and product_number FR-R92B-58, named “HL Road Frame – Black – 58,” in the “Components” category with category_id CO_RF and subcategory “Road Frame,” and also part of the “Road” product line. This type of product requires maintenance and requires no capital at all, i.e., $0. It was last restocked on July 1, 2003.
- Table gold.dim_customers: A customer with customer_key 1, customer_id 11000, and customer_number AW00011000 has the first name Jon and the last name Yang. He was residing in Australia when he placed an order at the store, is married, and is male. He was born on October 6, 1971. His data was entered into the database on October 6, 2025.

### D. Data Categories

The data is categorized by table: sales data, product data, and customer data.

In the sales data table, the `gold.fact_sales` table has a total of 9 columns.
- The metrics that can be used in this table are `sales_amount`, `quantity`, and `price`.
- The dimensions that can be used in this table are `product_key`, `customer_key`, `order_date`, `shipping_date`, and `due_date`.

In the product data table, the `gold.dim_products` table has a total of 11 columns.
- The metrics that can be used in this table are `cost`.
- The dimensions that can be used in this table are `product_key`, `product_name`, `category`, `subcategory`, `maintenance`, `product_line`, and `prd_start_dt`.

In the customer data table, `gold.dim_customers`, there are a total of 10 columns.
- There are no metrics that can be used in this table.
- The dimensions that can be used in this table are `customer_key`, `first_name`, `last_name`, `country`, `marital_status`, `gender`, and `birthdate`.

### E. Data Quality Assessment

The data has gone through a transformation phase including cleaning and validation, before reaching the gold layer. This process takes place in the silver layer during the construction of the data warehouse. As a result, the analysis phase can begin immediately.
