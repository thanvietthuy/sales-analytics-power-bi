# Sales Analytics Dashboard | Power BI

An interactive 4-page Power BI report that tracks revenue, profit, product performance and service quality for an electronics retailer.

- **Author:** Than Thi Viet Thuy
- **Context:** Course project (DA08, DUA Edu)
- **Tools:** Power BI, DAX, Excel

![Overview page](images/01-overview.png)

## Business questions

- Are revenue and profit growing compared with last month and last year?
- Which regions, stores and sales channels contribute the most?
- Which products and brands sell best, and which are declining?
- Where are orders being cancelled, and how do customers rate the service?

## Report pages

### 1. Overview
Revenue, cost of goods sold, gross profit and net profit, with monthly trends and a breakdown by region.

### 2. Sales Analysis
Orders, average order value and revenue by store and sales channel.

![Sales Analysis page](images/02-sales-analysis.png)

### 3. Product Analysis
Best sellers and revenue by category, brand and product.

![Product Analysis page](images/03-product-analysis.png)

### 4. Operations & Service
Shipping cost, order completion rate and customer ratings.

![Operations & Service page](images/04-operations-service.png)

## Key insights (March 2026)

| Finding | Suggested action |
|---|---|
| Revenue was stable at 11,189.1M (-0.8% vs last month), but the South region fell by 24.8% while Central grew by 21.2%. | Investigate the decline in the South region. |
| Completed orders fell by 12.7% year over year, while average order value rose by 14.6%. | Focus on rebuilding order volume. |
| Apple generated 64.2% of revenue. | Reduce dependence on a single brand. |
| Only 78.2% of orders were completed, down from 81.7% the month before. | Record cancellation reasons, starting with Tiki and Q1 Store, which had the lowest rates. |

## Data

5,000 orders from January 1, 2025 to June 25, 2026, covering 5 stores, 5 sales channels, 8 products and 3 regions. The data comes from an Excel file.

## Data model

The model is a star schema with one fact table and five dimensions:

| Table | Role | Key |
|---|---|---|
| `FactSales` | Orders, quantities, revenue, costs, ratings and status | - |
| `DIM_DATE` | Calendar | `OrderDate` → `Date` |
| `DimCustomer` | Customer segment, province and region | `CustomerID` |
| `DimProduct` | Product, category and brand | `ProductID` |
| `DimStore` | Store | `StoreID` |
| `DimChannel` | Sales channel | `SalesChannel` |

![Data model](images/05-data-model.png)

## DAX examples

Revenue counts completed orders only:

```dax
Total Revenue =
CALCULATE ( SUM ( FactSales[SalesAmount] ), FactSales[OrderStatus] = "Completed" )
```

Year-over-year change:

```dax
Total Revenue PY =
CALCULATE ( [Total Revenue], SAMEPERIODLASTYEAR ( DIM_DATE[Date] ) )

Total Revenue % PY =
DIVIDE ( [Total Revenue] - [Total Revenue PY], [Total Revenue PY] )
```

Order completion rate:

```dax
Order Completion Rate =
DIVIDE ( [Completed Orders], [Total Orders] )
```

## Limitations

- Net profit is gross profit minus shipping cost. Taxes and other operating expenses are not in the data.
- The data shows where results changed, not why. The suggested actions are starting points for further analysis.
- June 2026 is incomplete.

## How to open the report

1. Download `DA08_Than_Thi_Viet_Thuy_Sales_Analytics_EN.pbix`.
2. Open it in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only).
3. Use the Year and Month filters. In Power BI Desktop, hold Ctrl and click to use the buttons.
