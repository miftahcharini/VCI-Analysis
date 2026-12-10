# Exploratory Data Analysis

Analysis objectives: the purpose of this exploratory analysis is to understand the data and the patterns that emerge.

The analysis consists of the following stages: <br>
A. Database Exploration <br>
B. Dimension Exploration <br>
C. Date Exploration <br>
D. Measure Exploration <br>
E. Magnitude Analysis <br>
F. Ranking Analysis <br>

### A. Database Exploration

Objective: To understand the database structure, tables, data types, and overall characteristics of the data in the dataset.

Technical exploration: Use the `INFORMATION_SCHEMA` functions to retrieve information about an object in the database. `INFORMATION_SCHEMA` itself is a set of views that serves as a metadata catalog storing information related to the database structure, such as tables, columns, and other objects.

Analytical Findings:
- There are three distinct schemas: bronze, silver, and gold. The bronze and silver schemas each contain six tables, while the gold schema contains three views.
- There are three tables in the gold schema that will be used in this exploratory analysis. These tables are `gold.fact_sales`, `gold.dim_product`, and `gold.dim_customers`.

Recommendations for Advanced Data Analysis:
- The tables in the gold schema can be analyzed to generate insights regarding sales activity by time, product, and customer.

### B. Dimension Exploration

Objective: To identify the unique values or categories within each dimension. This helps us understand how the data can be grouped.

Technical exploration: Use the `DISTINCT` clause to remove duplicates from a dataset and return only unique records.

Analytical Findings:
- Table `gold.dim_customers`: There are 6 countries of residence for customers when they make transactions: Germany, the U.S., Australia, the U.K., Canada, and France.
- Table `gold.dim_products`: There are 3 product levels, ranging from category to subcategory to product. There are 4 main categories: Accessories, Bikes, Clothing, and Components. Meanwhile, there are 6 subcategories, and 295 distinct product types.

Recommendations for Advanced Data Analysis:
- Customer country of origin can be used to identify which countries’ customers make the most transactions and why.
- To identify top-selling products, they can be broken down by category and subcategory. Which category’s products sell the best on the market?

### C. Date Exploration

Objective: To identify the earliest and latest data points in order to understand the scope and time range of the data.

Technical exploration: Use the MIN and MAX clauses for date data to determine the start and end dates. Use DATEDIFF to calculate the difference between two dates; here, it is used to determine the difference in years between those dates.

Analytical findings:
- Table gold.fact_sales: The first order was placed on December 29, 2010, and the last on January 28, 2014.
- Table `gold.fact_sales`: Sales data is available for a 4-year period from December 2010 to January 2014.
- Table `gold.dim_customers`: (Based on the analysis date of February 1, 2014) the oldest customer is currently 98 years old, and the youngest is 28 years old.

Recommendations for Advanced Data Analysis:
- Sales trends can be identified from December 2012 through January 2014.
- Customer segmentation by age can also be performed to compare their purchasing habits.

### D. Measure Exploration

Objective: Calculate key metrics and business metrics.

Technical exploration: Use the `SUM`, `AVG`, and `COUNT` functions to determine the total or average of a set of numerical data.

Business findings:
- Table `gold.fact_sales`: Total revenue from product sales over 4 years is $29,356,250.
- Table `gold.fact_sales`: The company’s average daily revenue over 4 years is $486.
- Table `gold.fact_sales`: There were 60,398 orders placed over 4 years. However, this figure includes orders from the same customers who purchased different products during their transactions.
- Table `gold.fact_sales`: There were a total of 27,659 transactions over the past 4 years.
- Table `gold.dim_products`: There are 295 products available.
- Table `gold.dim_customers`: There are 18,484 customers registered in the system; they have signed up and placed orders.

### E. Magnitude Analysis

Objective: To compare measure values by category, which will help us understand the differences between each category.

Technical exploration: Use aggregate functions, specifically `GROUP BY` and `SUM`, `COUNT`, or `AVG` to determine the total and average for each data group. Then use the ORDER BY clause to sort the aggregated results from largest to smallest or vice versa.

Business findings:

Table `gold.dim_customers`: Customers from the United States account for 40% of the total, followed by Australia at 19%, with other countries making up the remainder. There are also 2% of customers whose location is unknown.
| country | total_customers |
| --- | --- |
| United States | 7,482 |
| Australia | 3,591 |
| United Kingdom | 1,913 |
| France |	1,810 |
| Germany	| 1,780 |
| Canada	| 1,571 |
| n/a |	337 |

Table `gold.dim_customers`: The gender breakdown of customers is nearly balanced, the difference in numbers is only 1%. Meanwhile, 0.1% of customers did not specify their gender.
| gender	| total_customers |
| --- | --- |
| Male | 9,341 |
| Female | 9,128 |
| n/a |	15 |

Table `gold.dim_products`: The products available in the store are dominated by the “components” category, which accounts for 43% of the total number of products. The second-largest category is “bikes” at 33%, followed by ‘accessories’ at 12% and “clothes” at 10%. Other items account for 2%.
| category | total_products |
| --- | --- |
| Components | 127 |
| Bikes | 97 |
| Clothing | 35 |
| Accessories | 29 |
| NULL | 7 |

Table `gold.dim_products`: Products in the “bikes” category require the most capital—up to $949—nearly five times as much as the ‘components’ category, which requires only $264. The “clothing,” “accessories,” and “other” product categories have significantly lower capital costs than the top two product categories, with the difference exceeding $200.
| category | avg_costs |
| --- | --- |
| Bikes | $949 |
| Components | $264 |
| NULL | $28 |
| Clothing | $24 |
| Accessories | $13 |

Tables `gold.dim_products` & `gold.fact_sales`:  96% of the company’s revenue comes from sales of products in the “bikes” category. The “accessories” and “clothing” product categories contribute 2% and 1%, respectively. In fact, products in the “components” and “other” categories are not recorded as contributing to the company’s revenue.
| category | total_revenue |
| --- | --- |
| Bikes | $28,316,272 |
| Accessories | $700,262 |
| Clothing | $339,716 |
| Components | NULL |
| NULL | NULL |

Tables `gold.dim_customers` and `gold.fact_sales`: The highest nominal customer transaction amount is $13,294, while the lowest is $2.
| Customer_key | First_name | Last_name | Total_revenue |
| --- | --- | --- | --- |
| 1302 | Nicole | Nara | $13,294 |
| 1133 | Kaitlyn | Henderson | $13,294 |
| … | … | … | … |
| 17017 | Cody | Sanders | $2 |
| 17096 | Nataline | Bryant | $2 |

Tables `gold.dim_customers` & `gold.fact_sales`: The United States accounted for the largest share of product sales, at 34% of the Company’s total product sales. Australia ranked second at 22%, followed by Canada at 13%, with other countries accounting for less than that percentage.
| country |	total_sold_item |
| --- | --- |
| United States | 20,481 |
| Australia | 13,346 |
| Canada | 7,630 |
| United Kingdom | 6,910 |
| Germany | 5,626 |
| France | 5,559 |
| n/a | 871 |

### F. Ranking Analysis

Objective: Sort dimension components based on their calculated values.

Technical approach: Use a Window Function to perform aggregation calculations and then create a sort order. Additionally, use aggregation functions such as GROUP BY, SUM, and TOP to determine the top-ranked data based on specific groupings.

Business findings:

Tables `gold.fact_sales` & `gold.dim_products`: The 5 products with the highest sales are all from the Mountain Bikes category, with total revenue accounting for 5% of the Company’s total revenue.
| product_name | total_revenue | rank_products |
| --- | --- | --- |
| Mountain-200 Black- 46 |	$1,373,454 | 1 |
| Mountain-200 Black- 42 |	$1,363,128 | 2 |
| Mountain-200 Silver- 38 |	$1,339,394 | 3 |
| Mountain-200 Silver- 46 |	$1,301,029 | 4 |
| Mountain-200 Black- 38 |	$1,294,854 | 5 |

Tables `gold.fact_sales` & `gold.dim_products`: The five products with the lowest sales are from the “clothes” and “accessories” categories; these products account for less than 0.01% to 0.03% of the company's revenue.
| product_name | total_revenue |
| --- | --- |
| Racing Socks- L |	$2,430 |
| Racing Socks- M | 	$2,682 |
| Patch Kit/8 Patches |	$6,382 |
| Bike Wash - Dissolver |	$7,272 |
| Touring Tire Tube |	$7,440 |

The `gold.fact_sales` & `gold.dim_customers` tables: 9 out of 10 customers with the highest total transaction amounts reached $13,000.
| customer_key | first_name | last_name | total_revenue |
| --- | --- | --- | --- |
| 1302 | Nichole |	Nara |	$13,294 |
| 1133 | Kaitlyn |	Henderson |	$13,294 |
| 1309 | Margaret |	He |	$13,268 |
| 1132 | Randall |	Dominguez |	$13,265 |
| 1301 | Adriana |	Gonzalez |	$13,242 |
| 1322 | Rosa |	Hu |	$13,215 |
| 1125 | Brandi |	Gill |	$13,195 |
| 1308 | Brad |	She |	$13,172 |
| 1297 | Francisco |	Sara |	$13,164 |
| 434 |	Maurice |	Shan |	$12,914 |

Table `gold.fact_sales` & `gold.dim_customers`: There are still some customers who have made only one transaction.
| customer_id |	first_name | last_name | total_orders |
| --- | --- | --- | --- |
| 11015 | Chloe | Young | 1 |
| 11016 | Wyatt | Hill | 1 |
| 11020 | Jordan | King | 1 |

### EDA Findings Summary

#### A. Analytical Findings

- There are 3 different schemas: bronze, silver, and gold. The bronze and silver schemas each contain 6 tables, while the gold schema contains 3 views.
- There are 3 tables in the gold schema that will be used in this exploratory analysis. These tables are gold.fact_sales, gold.dim_product, and gold.dim_customers.
- There are 6 countries of residence for customers when they make transactions: Germany, the U.S., Australia, the U.K., Canada, and France.
- There are 3 product levels, ranging from category to subcategory to product. There are 4 main categories: Accessories, Bikes, Clothing, and Components. Meanwhile, there are 6 subcategories, and there are 295 different product types.
- The first order was placed on December 29, 2010, and the last order was placed on January 28, 2014.
- The available sales data covers a 4-year period from December 2010 to January 2014.
- (Based on the analysis date of February 1, 2014), the oldest customer is now 98 years old, and the youngest is 28 years old.

#### B. Business Findings

**1. Sales Performance**

- Total revenue from product sales over the past 4 years was $29,356,250.
- The company’s average daily revenue over the past 4 years was $486.
- There were 60,398 orders placed over the past 4 years. However, this figure includes orders from the same customers who purchased different products during their transactions.
- There were a total of 27,659 transactions over these 4 years.

**2. Customer Performance**

- There are 18,484 customers registered in the system; they have signed up and placed orders.
- Customers from the United States account for 40% of the total, followed by Australia at 19%; other countries account for less than that. There are also 2% of customers whose location is unknown.
- The gender breakdown of customers is nearly balanced, with a difference of only 1%. There are customers who did not specify their gender, accounting for 0.1%.
- The highest transaction amount was $13,294, while the lowest was $2.
- Nine out of ten customers with the highest total transaction amounts reached $13,000.
- There are still some customers who have made only one transaction.

**3. Product Performance**

- There are 295 products available.
- The products available in the store are dominated by the “components” category, which accounts for 43% of the total products. The second-largest category is “bikes” at 33%, followed by “accessories” at 12% and “clothes” at 10%. Other items account for 2%.
- Products in the “bikes” category require the highest capital investment, at $949, nearly five times that of the “components” category, which requires only $264. The “clothing,” “accessories,” and “other” product categories have significantly lower capital costs than the top two categories, with the difference exceeding $200.
- 96% of the company’s revenue comes from sales of products in the “bikes” category. The accessories and clothing product categories contribute 2% and 1%, respectively. In fact, products from the components and other categories do not appear to contribute to revenue.
- Most products are sold in the United States, accounting for 34% of the total number of items sold by the company. Australia ranks second at 22%, followed by Canada at 13%, with other countries accounting for less than that.
- The top 5 best-selling products all come from the Mountain Bikes category, with total revenue accounting for 5% of the Company’s total revenue.
- The 5 products with the lowest sales come from the clothes and accessories categories; these products contribute at least less than 0.01% to 0.03% of the Company’s revenue.

#### Recommendations for Advanced Data Analysis
- The tables in the “gold” schema can be analyzed to generate insights regarding sales activity by time, product, and customer.
- Customers’ countries of origin can be used to determine which countries’ customers make more transactions and why.
- To identify top-selling products, they can be grouped by category and subcategory. Which category’s products sell the best in the market?
- Sales trends can be tracked from December 2012 through January 2014.
- Customer segmentation by age can also be analyzed to compare their purchasing habits.