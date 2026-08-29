# Coffee Shop Sales and Customer Traffic Analysis

## The Decision

How should coffee shop managers adjust staffing, inventory, and product strategy as demand changes across locations and throughout the day?

The analysis points to **morning staffing and preparation, demand-based inventory planning, and beverage-driven cross-selling** as the strongest opportunities to improve store operations and revenue.

## What the Business Needs to Know

| Transactions | Locations | Jan–Jun Revenue Growth | Peak Traffic |
|---|---|---|---|
| ~149K | 3 | +104% | 7–10 AM |

Revenue increased from **$81,678 in January to $166,486 in June, a 104% increase**, while customer traffic is heavily concentrated between **7:00 AM and 10:00 AM**, with 10:00 AM reaching **18,545 transactions**.

Coffee and tea account for approximately **70% of all transactions**, creating an opportunity to use high-volume beverages to support bakery cross-selling. Product volume alone, however, does not determine financial contribution: **Barista Espresso generated $91,406 in revenue despite fewer transactions than Brewed Chai Tea.**

## Explore the Dashboard

The interactive Excel dashboard allows managers to filter by location and compare revenue trends, customer traffic, product performance, and store-specific recommendations.

![Coffee Shop Sales Dashboard](images/dashboard.png)

[View Interactive Excel Dashboard](https://1drv.ms/x/c/fffe1bf0e25e649b/IQDhI5_EunqBTaNEs0Zeah7YAVQIvESmVTMHgmbUaI7pYpQ?e=7KOXOq)

## Recommended Actions

### 1. Align staffing and preparation with peak demand

Customer traffic is concentrated between **7:00 AM and 10:00 AM**, reaching its highest level at 10:00 AM.

Prioritize staffing and product preparation before the morning rush, then use the dashboard's location filter to adjust coverage for individual stores.

<img src="images/transactions-by-hour.jpg" alt="Total Revenue by Month" width="550">

### 2. Adjust inventory as demand grows

Revenue increased **104% from January to June**, making inventory decisions based on earlier months increasingly unreliable.

Use recent sales trends to set inventory and preparation levels, with particular attention to coffee and tea products that account for approximately **70% of transactions**.

<img src="images/revenue-by-month.jpg" alt="Total Revenue by Month" width="550">

### 3. Test beverage-driven cross-selling

Coffee and tea dominate transaction volume, while bakery is the third-largest product category.

Test beverage-and-bakery bundles or point-of-sale recommendations and measure whether they increase **average transaction value** before scaling the strategy.

<img src="images/transactions-by-category.jpg" alt="Total Revenue by Month" width="550">

**Additional insight:** Product popularity does not always translate into higher revenue. **Barista Espresso generated $91,406 from 16,403 transactions**, exceeding **Brewed Chai Tea's $77,082 from 17,183 transactions**, reinforcing the importance of evaluating both transaction volume and revenue contribution.

## How I Built It

- **Excel:** Cleaned and analyzed approximately 149K transactions using PivotTables, PivotCharts, and Excel formulas.
- **Dashboard:** Built an interactive location-filtered dashboard covering revenue trends, hourly and daily traffic, product performance, and store-level insights.
- **Decision Support:** Created dynamic stakeholder recommendations that update based on the selected store location.
- **Tools:** Microsoft Excel, PivotTables, PivotCharts
