# Coffee Shop Sales and Customer Traffic Analysis

## The Decision

How should coffee shop managers adjust staffing, inventory, and product promotions based on when customers visit, what they buy, and how demand changes across store locations?

This project analyzes approximately **149K transactions** across three coffee shop locations to identify the sales and customer traffic patterns most useful for staffing, inventory planning, and product promotion decisions.

The analysis is presented through an **interactive Excel dashboard**. Users can select a store using the **location slicer**, and the dashboard updates to show the sales patterns, customer traffic, product performance, and stakeholder recommendations for the selected location.

![Coffee Shop Sales Dashboard](images/dashboard.png)

## Key Findings

### 1. Revenue more than doubled from January to June

Monthly revenue increased from **$81,678 in January to $166,486 in June, a 104% increase**. After a slight decline in February, revenue increased every month through June, with particularly strong growth between April and May.

![Total Revenue by Month](images/revenue-by-month.jpg)

<p align="center">
  <img src="images/revenue-by-month.jpg" alt="Total Revenue by Month" width="650">
</p>

This growth suggests that inventory and staffing decisions based on earlier months may quickly become outdated as demand increases.

### 2. Customer traffic is heavily concentrated in the morning

The strongest customer traffic occurs between **7:00 AM and 10:00 AM**, with transactions rising sharply during the morning and reaching their highest level at 10:00 AM with **18,545 transactions**.

![Transactions by Hour](images/transactions-by-hour.jpg)

Traffic drops considerably after 10:00 AM and remains relatively stable through much of the afternoon. This makes the morning period the most important operating window for staffing and product preparation.

### 3. Coffee and tea are the core traffic drivers

Coffee generated **58,416 transactions** and tea generated **45,449 transactions**. Together, these two categories account for approximately **70% of all transactions**.

![Transactions by Product Category](images/transactions-by-category.jpg)

Bakery products are the next-largest category with **22,796 transactions**, creating an opportunity to pair food purchases with the store's high-volume beverage categories.

### 4. The most popular product is not necessarily the highest revenue contributor

Brewed Chai Tea had the highest transaction volume among the top products with **17,183 transactions**, generating **$77,082 in revenue**.

Barista Espresso had fewer transactions at **16,403**, but generated **$91,406 in revenue**, the highest revenue among the products shown.

![Top Products by Transactions and Revenue](images/top-products.png)

This difference shows why product decisions should consider both **customer demand and revenue contribution** rather than ranking products by transaction volume alone.

### 5. Overall transaction volume is relatively balanced across the week

Transactions range from **20,510 on Saturday to 21,701 on Friday**, a relatively narrow difference compared with the much larger variation in customer traffic by hour.

![Transactions by Day of Week](images/transactions-by-day.jpg)

This suggests that company-wide staffing decisions should place greater emphasis on **time of day** than on day of week. Individual store patterns can still differ, so managers can use the dashboard's location filter to evaluate their specific location.

## Recommendations

### 1. Concentrate staffing and preparation around the morning rush

Customer traffic rises sharply during the morning and reaches its highest level at 10:00 AM.

**Recommended action:** Schedule stronger front-line coverage during the morning rush and complete preparation of high-demand beverages and supplies before peak traffic begins.

Managers should use the location slicer to evaluate the traffic pattern for their individual store rather than assuming that every location requires identical staffing.

### 2. Adjust inventory planning as demand grows

Revenue increased **104% from January to June**, indicating that demand at the end of the period was substantially higher than at the beginning.

**Recommended action:** Use recent sales trends when setting inventory and preparation levels rather than relying on a fixed average from earlier months. Particular attention should be given to coffee and tea products because they account for the majority of transactions.

### 3. Use high-volume beverages to support cross-selling

Coffee and tea account for approximately **70% of transactions**, while bakery products represent the third-largest product category.

**Recommended action:** Test beverage-and-bakery bundles or point-of-sale recommendations that encourage customers purchasing coffee or tea to add a bakery item.

The results should then be measured to determine whether bundling increases average transaction value rather than assuming that the promotion will automatically increase revenue.

### 4. Evaluate products using both volume and revenue

The product analysis shows that transaction volume alone does not determine a product's financial contribution. Barista Espresso generated more revenue than Brewed Chai Tea despite having fewer transactions.

**Recommended action:** Consider both transaction volume and revenue when selecting products for promotions, menu placement, or featured offers. High-volume products can help drive customer traffic, while higher-revenue products may provide opportunities to increase transaction value.

### 5. Prioritize hourly demand while allowing for store-level differences

Overall transaction volume is relatively balanced across the week, while customer traffic varies substantially by hour.

**Recommended action:** Build base staffing plans around hourly demand first, then use location-specific patterns to make additional adjustments for each store.

## Explore the Interactive Dashboard

The Excel dashboard allows stakeholders to explore the analysis without relying only on the overall company results.

Using the **store location slicer**, users can select an individual coffee shop location and dynamically update the dashboard to examine:

* Revenue and transaction performance
* Monthly sales trends
* Customer traffic by hour
* Customer traffic by day of week
* Product category performance
* Top-selling products
* Location-specific stakeholder recommendations

This allows each store manager to move from a company-wide view to the operating patterns most relevant to their own location.

### View the Dashboard

[View Interactive Excel Dashboard](https://1drv.ms/x/c/fffe1bf0e25e649b/IQDhI5_EunqBTaNEs0Zeah7YAVQIvESmVTMHgmbUaI7pYpQ?e=7KOXOq)

## Business Questions

The analysis was designed to answer practical operating questions:

* When does customer traffic peak?
* How should staffing and product preparation respond to peak periods?
* Which product categories drive the majority of transactions?
* Which individual products contribute the most transaction volume and revenue?
* How has revenue changed over time?
* Do sales and traffic patterns differ across store locations?
* How should managers adjust staffing, inventory, and product strategies for their individual locations?

## Technical Approach

* **Data:** Approximately 149K coffee shop transactions covering January through June across three store locations
* **Analysis:** Revenue trends, transaction volume by hour and day, product category performance, individual product performance, and store-level comparisons
* **Dashboard:** Interactive Excel dashboard with PivotTables, PivotCharts, location slicers, KPI summaries, and stakeholder recommendations that update based on the selected store
* **Tools:** Microsoft Excel, PivotTables, PivotCharts

The workbook includes the source data, supporting PivotTables, analysis, and interactive dashboard so the findings and recommendations can be traced back to the underlying results.

## Data Source

Dataset: **Coffee Shop Sales** from Maven Analytics Data Playground.
