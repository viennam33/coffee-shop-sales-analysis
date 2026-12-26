# Coffee Shop Sales and Customer Traffic Analysis

## 1. Business Objective

How can coffee shop managers use sales and transaction data to align staffing, inventory, and product strategy with demand across three locations?

## 2. Executive Summary

Analyzed **149,116 transactions** generating **$698,812 in revenue** from January to June 2023 across Astoria, Hell's Kitchen, and Lower Manhattan.

| Total Revenue | Transactions | Jan–Jun Revenue Growth | Revenue per Transaction |
|---:|---:|---:|---:|
| $698,812 | 149,116 | +104% | $4.69 |

**Decision:** Prioritize morning staffing and preparation, adjust inventory to rising demand, and test beverage-and-bakery cross-selling while tailoring decisions to each store.

## Explore the Dashboard

![Coffee Shop Sales Performance and Transaction Trends | Jan–Jun 2023](images/dashboard.png)

[**View Interactive Excel Dashboard**](https://1drv.ms/x/c/fffe1bf0e25e649b/IQDhI5_EunqBTaNEs0Zeah7YAVQIvESmVTMHgmbUaI7pYpQ?e=7KOXOq)

Use the location slicer to explore revenue, transaction volume, hourly and daily demand patterns, and product performance for individual stores or all three locations.

## 3. Key Findings

### 3.1. Revenue more than doubled in six months

Monthly revenue increased from **$81,678 in January to $166,486 in June (+104%)**, following a February dip. Earlier sales levels may underestimate current inventory and preparation needs.

![Monthly revenue, January–June 2023](images/revenue-by-month.svg)

### 3.2. Morning demand varies by location

Across all stores, **45.2% of transactions occurred during the 7–10 AM hours**, with the 10 AM hour recording the highest transaction volume (18,545).

| Location | Revenue | Transactions | Share in 7–10 AM hours | Revenue per Transaction |
|---|---:|---:|---:|---:|
| Astoria | $232,244 | 50,599 | 38.6% | $4.59 |
| Hell's Kitchen | $236,511 | 50,735 | 47.5% | $4.66 |
| Lower Manhattan | $230,057 | 47,782 | 49.8% | $4.81 |

Lower Manhattan has the highest morning demand concentration and revenue per transaction, despite recording the fewest transactions. A single staffing plan across locations could overlook these differences.

![Transactions by hour](images/transactions-by-hour.svg)

### 3.3. Product volume and revenue tell different stories

Coffee and tea account for **69.7% of transactions**, while bakery is the third-largest category by transaction volume (22,796). This suggests an opportunity to test beverage-and-bakery cross-selling.

Barista Espresso generated **$91,406 from 16,403 transactions**, compared with Brewed Chai Tea's **$77,082 from 17,183 transactions**. Product strategy should consider both popularity and revenue contribution, not volume alone.

![Transactions by product category and top 15 products, side by side](images/product-category-and-top-products.svg)

## 4. Business Recommendations

| Priority | Recommended Action | Measure Success |
|---|---|---|
| 1 | Schedule staffing and preparation ahead of the morning rush, with coverage tailored to each store | Wait times, transactions per labor hour |
| 2 | Update inventory planning using recent monthly and store-level sales | Stockouts, waste, product availability |
| 3 | Test beverage-and-bakery bundles and point-of-sale recommendations | Revenue per transaction, bundle uptake, margin |
| 4 | Evaluate product performance using revenue, volume, and profitability | Revenue contribution, product margin |

Transaction volume is a proxy for demand, not a count of unique customers. Staffing, inventory, and promotional recommendations should be validated using labor costs, margins, stock levels, and campaign results, which are not included in this dashboard. Pilot changes against comparable store, weekday, and time-of-day conditions before attributing improvements to staffing or promotions.

## 5. Analytical Approach

- **Data Preparation:** Organized and analyzed 149,116 transaction records in Excel.
- **Exploratory Analysis:** Calculated revenue, transaction volume, time-based demand patterns, and product performance.
- **Dashboard Development:** Built an interactive Excel dashboard with PivotTables, PivotCharts, dynamic KPI formulas, and a location slicer.
- **Decision Support:** Compared location-level demand and sales patterns to identify operational and revenue opportunities.

**Tools:** Microsoft Excel, PivotTables, PivotCharts, Excel formulas, slicers.

**Resources:** [Source Dataset](dataset/Coffee%20Shop%20Sales.xlsx) · [Interactive Excel Dashboard](https://1drv.ms/x/c/fffe1bf0e25e649b/IQDhI5_EunqBTaNEs0Zeah7YAVQIvESmVTMHgmbUaI7pYpQ?e=7KOXOq)
