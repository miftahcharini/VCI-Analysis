# Developing Business Recommendation

### A. Conclusion of Business Context

Here is some background information on the company that may help in formulating recommendations.

- The company was founded in 2010 and recorded its first transaction in December 2010.
- Its main products are bicycles; it also sells accessories, components, and clothing, as well as several other items.
- The company is based in the United States.
- In addition to the United States, its markets extend to Canada, the United Kingdom, Germany, France, and Australia.
- This indicates that successful marketing efforts have been made to reach these markets.
- The company’s sales channels include its own website and e-commerce platforms.
- There are no physical stores, as all items are shipped directly to individual buyers; this is evidenced by the fact that all transactions include a shipping date and a due date.
- The recommendations were intended for the Sales and Product Division from the Data Analysis Division.

### B. Conclusion on Business Findings

#### 1. Sales

**Exploratory Data Analysis**

- Total revenue from product sales over the past 4 years was $29,356,250.
- The company’s average daily revenue over the past 4 years was $486.
- There were 60,398 orders placed over the past 4 years. However, this figure includes orders from the same customers who purchased different products during their transactions.
- There were a total of 27,659 transactions over these 4 years.

**Advanced Data Analysis**

General
- In 2011, 2012, and 2013, a consistent pattern emerged: sales increased every June and immediately declined in July.
    - In June 2011, sales increased by 24% from the previous month before falling by 11% in July. This was due to an increase in the number of customers to 56 in June, which then decreased to 42 in July.
    - In June 2012, sales also increased by 35% before dropping to 25% in July. The increase in the number of customers to 111 in June contributed to this trend, before the number decreased to 72 in July.
    - Similarly, in June 2013, sales increased by 22% before eventually declining to 20% in July. There was an increase in the number of customers in June to 625, after which the number decreased by 354 in the following month.

Early Period (December 2010 – November 2011)
- Since transaction recording began in December 2010, direct sales increased the following month, in January 2011. This increase reached 982%, driven by a rise in the number of customers to 130.
- Based on the running total, it is evident that sales increased significantly during the 2010–2011 period. This period actually marked the Company’s inception. It was a strong start, as sales rose by 24% since 2010.

Middle Period (December 2011 – December 2012)
-  Overall sales continued to rise from the start of Q3 2012 through December 2013. Sales in December 2013 peaked at $1,874,128 before dropping sharply in January 2014.
- The 2012–2013 period saw the highest revenue growth at 126%, with the Company’s revenue reaching $29,310,608 by the end of that year.

Late Period (January 2013 – January 2014)
- 2013 was the year with the highest total sales, reaching $16 million, accompanied by a 432% increase in the number of customers from the previous year, equivalent to an addition of 14,000 customers. Due to the increase in the number of customers, there was also a rise in the number of items purchased by customers, which increased by 1,455% from the previous year.
- After 2013, sales data for 2014 appeared to show a decline. However, this may be due to the fact that sales data for that year was only available for a single month, January.
- Sales in January 2014 totaled only $45,642, a 4,006% drop from the previous month.
- As of January 2014, the Company’s total revenue had reached $29,351,258.

#### 2. Customer

**Exploratory Data Analysis**

General
- There are 18,484 customers registered in the system; they have signed up and placed orders.
- The highest transaction amount was $13,294, while the lowest was $2.
- Nine out of ten customers with the highest total transaction amounts reached $13,000.
- There are still some customers who have made only one transaction.

By Country
- Customers from the United States account for 40% of the total, followed by Australia at 19%; other countries account for less than that. There are also 2% of customers whose location is unknown.

By Gender
- The gender breakdown of customers is nearly balanced, with a difference of only 1%. There are customers who did not specify their gender, accounting for 0.1%.

**Advanced Data Analysis**

There are more customers in the “New” category, or customers with less than 12 months of membership and total spending under $5,000. There are 14,629 customers in this category, a stark contrast to the VIP and Regular categories, which together have fewer than 3,000 customers.

#### 3. Product

**Exploratory Data Analysis**

General
- There are 295 products available.
- The products available in the store are dominated by the “components” category, which accounts for 43% of the total products. The second-largest category is “bikes” at 33%, followed by “accessories” at 12% and “clothes” at 10%. Other items account for 2%.

Good Performance 
- Products in the “bikes” category require the highest capital investment, at $949, nearly five times that of the “components” category, which requires only $264. The “clothing,” “accessories,” and “other” product categories have significantly lower capital costs than the top two categories, with the difference exceeding $200.
- 96% of the company’s revenue comes from sales of products in the “bikes” category. The accessories and clothing product categories contribute 2% and 1%, respectively. In fact, products from the components and other categories do not appear to contribute to revenue.
- The top 5 best-selling products all come from the Mountain Bikes category, with total revenue accounting for 5% of the Company’s total revenue.

Bad Performance
- The 5 products with the lowest sales come from the clothes and accessories categories; these products contribute at least less than 0.01% to 0.03% of the Company’s revenue.

By Country 
- Most products are sold in the United States, accounting for 34% of the total number of items sold by the company. Australia ranks second at 22%, followed by Canada at 13%, with other countries accounting for less than that.

**Advanced Data Analysis**

Products priced under $100 are the most numerous among all price ranges. Meanwhile, products priced above $1,000 are the least numerous, with 39 types.

### C. Recommendation

These recommendations are intended for the Sales Team, which deals directly with customers, as well as the Product Team, which manages the products offered to customers.

Based on findings from EDA and Advanced Data Analysis, the recommendations are focused on two main objectives:
- Sales Team: increasing transaction value, retaining customers, optimizing sales by country and period, and building customer loyalty.
- Product Team: optimizing the product portfolio, evaluating category and product performance, and ensuring product availability based on their contribution to revenue.

#### Sales Team

1. **Prepare a sales campaign** ahead of June, taking into account the recurring pattern of sales growth in 2011, 2012, and 2013. Sales increased by 24%, 35%, and 22%, respectively, in June before declining in July.
2. **Prioritize sales activities** in the United States and Australia, as these two countries account for 34% and 22%, respectively, of total items sold. Tailor promotions and product offerings based on customer purchasing patterns in these two markets.
3. **Develop a new customer retention program** by prioritizing approximately 14,629 customers in the “New” category. Offer second-purchase incentives, product recommendations based on previous transactions, and special promotions to encourage them to become ‘Regular’ or “VIP” customers.
4. **Evaluate the sales strategy** for July by reviewing the 11% decline in sales in 2011, the 25% decline in 2012, and the 20% decline in 2013. Compare the number of customers, transaction frequency, and products purchased to identify the factors contributing to these declining trends.

#### Product Team

1. **Prioritize the management of the Bikes category**, given that it accounts for 96% of the company’s total revenue, even though it represents only about 33% of the total product lineup. Ensure that products with high sales contributions receive special attention in inventory planning and management. <br>
Specifically the **five best-selling mountain bike models**, as this product group as a whole accounts for approximately 5% of the company’s total revenue.
2. **Re-evaluate the “Components” category portfolio**, taking into account that this category has a relatively high average capital investment of $264 and accounts for 43% of the total 295 products, but does not appear to contribute to the company’s revenue. Review product status, inventory availability, pricing, and transaction records to determine whether these products are not in demand or if there are issues with the sales process or data recording.
3. **Develop a cross-selling strategy** between the Bikes and Accessories categories by leveraging the fact that Bikes account for 96% of the company’s revenue, while Accessories currently account for only about 2%. The Product Team can identify relevant complementary products.
