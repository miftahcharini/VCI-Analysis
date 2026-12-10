# Velocity Cycles International: Sales, Customer & Product Performance Analysis (2014)

### Project Background

Velocity Cycles International (VCI) is a bicycle and cycling equipment retailer founded in the United States in 2010, with its first sales recorded in December 2010. By 2014, VCI had expanded beyond the U.S. market to reach international markets, including Canada, the United Kingdom, Germany, France, and Australia. The company operates its sales channels entirely online, whether through its own website or via growing e-commerce platforms. Most customers come from the recreational cycling, commuter, and amateur athlete communities.

In this project, I served as a staff member in the Data Analysis division, working on a report for the Sales and Product Teams based on the company’s sales data from 2010 to 2014.

Business questions to be answered using the data include:

1. Sales <br>
How has the company’s sales performance evolved over time?

2. Customer <br>
- Which customer segments contribute the most to sales? <br>
- How does customer purchasing behavior differ across segments? <br>

3. Product <br>
- Which product categories contribute the most to total revenue? <br>
- Which products generate the highest revenue?

> ⚠️ **Heads up!**
> This project is part of a free course by [Data with Baraa](https://www.blog.datawithbaraa.com/). The dataset and query in this repository follow his original course material. <br>
> The data is aligned with the business context, resulting in findings and recommendations that are developed entirely independently

### Data Structured

VCI's database structure as seen below consist of three tables: gold.fact_sales, gold.dim_customers, and gold.dim_products, here's the relation between each table.

![table_relation](https://github.com/miftahcharini/VCI-Analysis/blob/main/image/table_relation.png)

The data has gone through a transformation phase including cleaning and validation, before reaching the gold layer. This process takes place in the silver layer during the construction of the data warehouse. As a result, the analysis phase can begin immediately.

### Executive Summary

#### Overview of Findings

The analysis provides an overview of the company's sales performance, customer behavior, and product portfolio based on Exploratory Data Analysis (EDA) and Advanced Data Analysis. Over the analysis period, the company generated approximately **$29.36 million in revenue** from **27,659 transactions**, supported by 18,484 customers and a portfolio of 295 products. Sales performance peaked in 2013, reaching approximately $16 million, with the United States and Australia emerging as the company's largest markets.

The findings also reveal several important business patterns. Revenue is heavily concentrated in the Bikes category, contributing approximately **96% of total revenue**, while the customer base is dominated by the New segment, with 14,629 customers. Sales trends show recurring increases in June followed by declines in July, alongside stronger performance toward the end of the year. These findings highlight opportunities to improve customer retention, optimize sales strategies, and evaluate the product portfolio to support sustainable business growth.

![revenue_performance](https://github.com/miftahcharini/VCI-Analysis/blob/main/image/revenue_performance.png)

**Sales Performance**
- The company generated $29.36 million in total revenue from 27,659 transactions and 60,398 orders over the analysis period, with an average daily revenue of approximately $486.
- Sales performance peaked in 2013, reaching approximately $16 million. This growth coincided with a 432% increase in customers (around 14,000 additional customers) and a 1,455% increase in the number of items purchased compared with the previous year.
- Sales consistently increased in June before declining in July across 2011–2013. June sales grew by 24% in 2011, 35% in 2012, and 22% in 2013, followed by declines of 11%, 25%, and 20%, respectively.
- Monthly sales showed an overall upward trend from Q3 2012 through December 2013, reaching a peak of $1.87 million in December 2013. However, the apparent decline in January 2014 should be interpreted cautiously because the dataset only covers one month of that year.

**Customer Performance**
- The company recorded 18,484 customers who registered and completed at least one transaction. Customers from the United States accounted for 40% of the customer base, followed by Australia at 19%.
- Customer demographics were relatively balanced by gender, with only a 1% difference between male and female customers. Approximately 0.1% of customer gender records and 2% of customer location records were unavailable.
- Customer segmentation revealed that 14,629 customers belonged to the New segment, significantly exceeding the combined number of Regular and VIP customers, which remained below 3,000.
- Customer transaction values ranged from $2 to $13,294, with nine out of the ten highest-spending customers recording approximately $13,000 in total purchases. Some customers also made only one transaction, indicating an opportunity to improve repeat purchases and customer retention.

**Product Performace**
- The company offered 295 products across several categories, with Components representing the largest share at 43%, followed by Bikes at 33%, Accessories at 12%, Clothing at 10%, and Other items at 2%.
- Despite representing only 33% of the product portfolio, Bikes generated 96% of total company revenue. Accessories and Clothing contributed approximately 2% and 1%, respectively, while Components and Other items recorded no revenue contribution.
- The five best-selling products were all Mountain Bikes, collectively contributing approximately 5% of total company revenue. Conversely, the five lowest-performing products came from Clothing and Accessories, each contributing between less than 0.01% and 0.03% of revenue.
- Products priced below $100 represented the largest group in the product portfolio, while products priced above $1,000 were the least common, with only 39 product types. Geographically, the United States accounted for 34% of total items sold, followed by Australia at 22% and Canada at 13%.

#### Recommendation

Based on the uncovered insights, the following recommendation have been provided:

**Sales Team**

1. **Prepare a sales campaign** ahead of June, taking into account the recurring pattern of sales growth in 2011, 2012, and 2013. Sales increased by 24%, 35%, and 22%, respectively, in June before declining in July.
2. **Prioritize sales activities** in the United States and Australia, as these two countries account for 34% and 22%, respectively, of total items sold. Tailor promotions and product offerings based on customer purchasing patterns in these two markets.
3. **Develop a new customer retention program** by prioritizing approximately 14,629 customers in the “New” category. Offer second-purchase incentives, product recommendations based on previous transactions, and special promotions to encourage them to become ‘Regular’ or “VIP” customers.
4. **Evaluate the sales strategy** for July by reviewing the 11% decline in sales in 2011, the 25% decline in 2012, and the 20% decline in 2013. Compare the number of customers, transaction frequency, and products purchased to identify the factors contributing to these declining trends.

**Product Team**

1. **Prioritize the management of the Bikes category**, given that it accounts for 96% of the company’s total revenue, even though it represents only about 33% of the total product lineup. Ensure that products with high sales contributions receive special attention in inventory planning and management. <br>
Specifically the **five best-selling mountain bike models**, as this product group as a whole accounts for approximately 5% of the company’s total revenue.
2. **Re-evaluate the “Components” category portfolio**, taking into account that this category has a relatively high average capital investment of $264 and accounts for 43% of the total 295 products, but does not appear to contribute to the company’s revenue. Review product status, inventory availability, pricing, and transaction records to determine whether these products are not in demand or if there are issues with the sales process or data recording.
3. **Develop a cross-selling strategy between the Bikes and Accessories** categories by leveraging the fact that Bikes account for 96% of the company’s revenue, while Accessories currently account for only about 2%. The Product Team can identify relevant complementary products.
