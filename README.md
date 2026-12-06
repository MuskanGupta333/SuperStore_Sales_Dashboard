# SuperStore Sales Dashboard (Power BI)

Day 3 of my **5 Days, 5 Dashboards** series. Sales grew fast in 2020, but did profit keep up? A year-over-year view of a retail store.

![SuperStore Sales dashboard](dashboard.png)

## Business questions
- How did sales, profit and orders change from 2019 to 2020?
- Is the profit margin healthy?
- Which categories and states make or lose money?
- How do customers pay, and how long does shipping take?

## Dataset
`SuperStore_Sales_Dataset.csv`: 5,901 order lines covering 3,003 orders (2019 and 2020), with Order ID, dates, ship mode, segment, region, state, category, sub-category, sales, quantity, profit and payment mode.

## Data cleaning and modeling
- Fixed dates (day-month-year format) and data types in Power Query.
- Removed empty and helper columns.
- Built a **date table** and related it to `Order Date` for time intelligence.
- Counted **distinct orders** (3,003), not rows or quantity.

## Headline numbers
| Total sales | Total profit | Orders | Profit margin | Avg ship days |
|---|---|---|---|---|
| 1.57M | 175.3K | 3,003 | 11.2% | 3.9 |

## Key insights
- **2020 sales rose 77.3%, but profit rose only 14.2%.** Orders were up 28.4%.
- **Margin fell from 14.5% (2019) to 9.3% (2020).** Growth came with lower profitability.
- **Top profit sources:** Copiers (42.8K), Accessories and Phones.
- **Loss makers:** Tables (-11.1K) and Supplies. Loss-making states: Texas (-14.1K), Illinois (-9.6K), Ohio (-9.3K), Pennsylvania (-9.3K), Colorado (-5.8K).
- Standard Class is the most used ship mode (912K of sales).

**Recommendation:** review discounts and pricing on Tables and in the loss-making states before pushing more volume.

## Key measures (logic)
```DAX
Total Sales   = SUM(SuperStore[Sales])
Total Profit  = SUM(SuperStore[Profit])
Total Orders  = DISTINCTCOUNT(SuperStore[Order ID])
Profit Margin = DIVIDE([Total Profit], [Total Sales])
Sales PY      = CALCULATE([Total Sales], SAMEPERIODLASTYEAR('Date'[Date]))
Sales YoY %   = DIVIDE([Total Sales] - [Sales PY], [Sales PY])
```
The same pattern is used for profit and orders. Rename the table and column names to match your model.

## What I built
Five KPI cards with year-over-year labels, sales and profit by month (2019 vs 2020), top 3 and bottom 3 sub-categories by profit, sales by region, segment, payment mode, ship mode and category, loss-making states, plus Region and Segment slicers.

## Tools
Power BI Desktop, DAX, Power Query

## Files
- `SuperStore Sales Dashboard.pbix`
- `SuperStore_Sales_Dataset.csv`
- `dashboard.png`

## Author
Muskan Gupta · [LinkedIn](https://www.linkedin.com/in/muskan-gupta-591671224) · [GitHub](https://github.com/MuskanGupta333)
