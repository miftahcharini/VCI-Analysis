# Advanced Data Analysis

Analysis objective: the purpose of this analysis is to conduct a more in-depth analysis in order to obtain more detailed and comprehensive findings.

The stages of this analysis include: <br>
A. Sales Performance <br>
B. Customer Performance <br>
C. Product Performance 

### A. Sales Performance

Analysis Objective: Track changes in the company's revenue over time and identify which periods had the highest and lowest sales.

Technical Approach:
- Changes-Over-Time Analysis: Use the `GROUP BY` – `SUM` and `COUNT` aggregation functions to determine the total for each data category by year and month.
- Cumulative Analysis: Using the `GROUP BY` – `SUM` aggregation function to calculate total revenue based on specific date ranges, and also using the `DATETRUNCT` function to extract specific time periods—in this case, the first day of each month.

Business Findings:

1. Changes-over-Time Analysis

- 2013 was the year with the highest total sales, reaching $16 million, accompanied by a 432% increase in the number of customers from the previous year, equivalent to an addition of 14,000 customers. Due to the increase in the number of customers, there was also a rise in the number of items purchased by customers, which increased by 1,455% from the previous year.
- After 2013, sales data for 2014 showed a decline. However, this may be because sales data for that year is only available for a single month, January.

| order_year | total_sales | total_customers | total_quantity |
| --- | --- | --- | --- |
| 2010 | $43,419 | 14 |	14 |
| 2011 | $7,075,088 | 2,216 | 2,216 |
| 2012 | $5,842,231 | 3,255 | 3,397 |
| 2013 | $16,344,878 | 17,427 |	52,807 |
| 2014 | $4,5642 | 834 | 1,970 |

- After analyzing monthly sales performance, sales trends can now be compared overall, given that sales data for 2010 and 2014 is only available for one month.
- Since transaction recording began in December 2010, direct sales increased the following month, in January 2011. This increase reached 982%, driven by a rise in the number of customers to 130.
- Overall sales continued to rise from the start of Q3 in 2012 through December 2013. Sales in December 2013 peaked at $1,874,128 before dropping sharply in January 2014.
- Sales in January 2014 totaled only $45,642, a 4,006% drop from the previous month.
- In 2011, 2012, and 2013, a consistent pattern emerged: sales increased every June and then dropped immediately in July.
    - In June 2011, sales increased by 24% from the previous month before dropping to 11% in July. This was due to an increase in the number of customers to 56 in June, which then decreased to 42 in July.
    - In June 2012, sales also increased by 35% before dropping to 25% in July. The increase in the number of customers to 111 in June contributed to this trend before the number decreased to 72 in July.
    - Similarly, in June 2013, sales increased by 22% before eventually declining to 20% in July. The number of customers increased to 625 in June, but then decreased by 354 in the following month.

| order_year | order_month | total_sales | total_customers | total_quantity |
| --- | --- | --- | --- | --- |
| 2010 | 12 | $43,419 | 14 | 14 |
| 2011 | 1 | $469,795 | 144 | 144 |
| 2011 | 2 | $466,307 | 144 | 144 |
| 2011 | 3 | $485,165 | 150 | 150 |
| … | … | … | … | … |

![revenue_trend_2010_2014](https://github.com/miftahcharini/VCI-Analysis/blob/main/image/revenue_performance.png)

2. Cumulative Analysis

- Based on the running total, it is evident that sales increased significantly during the 2010–2011 period. This period actually marked the Company’s launch into business. It was a strong start, as sales rose by 24% since 2010.
- The 2012–2013 period saw the highest revenue growth, reaching 126%, with the Company’s revenue reaching $29,310,608 by the end of that year.
- As of January 2014, the Company’s total revenue had reached $29,351,258.

| order_date | total_sales | running_total |
| --- | --- | --- |
| 2010-12-01 | $43,419 | $43,419 |
| 2011-01-01 | $7,075,088 | $7,118,507 |
| 2012-01-01 | $5,842,231 |	$12,960,738 |
| 2013-01-01 | $16,344,878 | $29,305,616 |
| 2014-01-01 | $45,642 | $29,351,258 |

### B. Customer Performance

Analysis Objective: Understanding customer purchasing behavior is essential for creating targeted marketing and loyalty programs.

Technical Approach:
- Data Segmentation: Using `CTE` to structure a step-by-step analysis process, aided by `CASE-WHEN` statements to manually create data categories based on predefined criteria.

Business Findings:

There are more customers in the “New” category or customers with less than 12 months of membership and total spending under $5,000. There are 14,629 customers in this category, a stark contrast to the VIP and Regular categories, which together have fewer than 3,000 customers.

| customer_segment | total_customer |
| --- | --- |
| New | 14,629 |
| Regular |	2,200 |
| VIP |	1,653 |

### C. Product Performance

Analysis Objective: review product performance metrics to determine which products or categories need performance improvements and which products need to be evaluated.

Technical Approach:
- Part-to-Whole Analysis: Using CTE to structure a step-by-step analysis process. Additionally, using CAST to convert data types, ROUND within a window function to round the results of operations, and CONCAT to add the % symbol so that percentage calculations in the table are clearer.
- Performance Analysis and Data Segmentation: Using CTEs to structure a step-by-step analysis process, aided by the use of CASE-WHEN statements to manually categorize data based on predefined criteria.

Business Findings:

1. Part-to-Whole Analysis
- The Bicycles product category made the largest contribution to total sales, accounting for 96.46%.
- Of the four categories, only the Components category lacks revenue data.

| category | total_sales | overall_sales | perc_of_total |
| --- | --- | --- | --- |
| Bikes | $28,316,272 | $29,356,250 | 96.46% |
| Accessories | $700,262 | $29,356,250 | 2.39% |
| Clothing | $339,716 | $29,356,250 | 1.16% |

2. Performance Analysis

The results of this analysis allow us to compare the performance of each product year by year, ranging from total annual sales to whether the product experienced an increase or decrease in sales. <br>
For example, sales of the All-Purpose Bike Stand were below average in 2012 and 2014; only in 2013 were sales above average and also increased from the previous year.

| order_year | product_name | Current_sales | avg_sales | diff_avg | avg_change | prev_year_sales | diff_prev_year | prev_year_change |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2012 | All-Purpose Bike Stand | 159 | 13,197 | -13,038 | Below Avg | NULL | NULL | No Change |
| 2013 | All-Purpose Bike Stand | 37,683 | 13,197 | 24,486 | Above Avg | 159 | 37,524 | Increase |
| 2014 | All-Purpose Bike Stand | 1,749 | 13,197 | -11,448 | Below Avg | 37,683 | -35,934 | Decrease |
| 2012 | AWC Logo Cap | 72 | 6,570 | -6,498 | Below Avg	| NULL | NULL | No Change |
| … | … | … | … | … | … | … | … | … |

3. Data Segmentation

Products priced under $100 are the most numerous among all price ranges. Meanwhile, products priced above $1,000 are the least numerous, with 39 types.

| cost_range |	total_products |
| --- | --- |
| Below 100 | 110 |
| 100 - 500 | 101 |
| 500 - 1000 | 45 |
| Above 1000 | 39 |

### Bussiness Findings Summary

#### A. Sales Performance
- 2013 was the year with the highest total sales, reaching $16 million, accompanied by a 432% increase in the number of customers from the previous year, equivalent to an addition of 14,000 customers. Due to the increase in the number of customers, there was also a rise in the number of items purchased by customers, which increased by 1,455% from the previous year.
- After 2013, sales data for 2014 appeared to show a decline. However, this may be due to the fact that sales data for that year was only available for a single month, January.
- After analyzing monthly sales performance, sales trends can now be compared overall, given that sales data for 2010 and 2014 was only available for a single month.
- Since transaction recording began in December 2010, direct sales increased the following month, in January 2011. This increase reached 982%, driven by a rise in the number of customers to 130.
- Overall sales continued to rise from the start of Q3 2012 through December 2013. Sales in December 2013 peaked at $1,874,128 before dropping sharply in January 2014.
- Sales in January 2014 totaled only $45,642, a 4,006% drop from the previous month.
- In 2011, 2012, and 2013, a consistent pattern emerged: sales increased every June and immediately declined in July.
- In June 2011, sales increased by 24% from the previous month before falling by 11% in July. This was due to an increase in the number of customers to 56 in June, which then decreased to 42 in July.
- In June 2012, sales also increased by 35% before dropping to 25% in July. The increase in the number of customers to 111 in June contributed to this trend, before the number decreased to 72 in July.
- Similarly, in June 2013, sales increased by 22% before eventually declining to 20% in July. There was an increase in the number of customers in June to 625, after which the number decreased by 354 in the following month.
- Based on the running total, it is evident that sales increased significantly during the 2010–2011 period. This period actually marked the Company’s inception. It was a strong start, as sales rose by 24% since 2010.
- The 2012–2013 period saw the highest revenue growth at 126%, with the Company’s revenue reaching $29,310,608 by the end of that year.
- As of January 2014, the Company’s total revenue had reached $29,351,258.

#### B. Customer Performance
There are more customers in the “New” category, or customers with less than 12 months of membership and total spending under $5,000. There are 14,629 customers in this category, a stark contrast to the VIP and Regular categories, which together have fewer than 3,000 customers.

#### C. Product Performance
Products priced under $100 are the most numerous among all price ranges. Meanwhile, products priced above $1,000 are the least numerous, with 39 types.
