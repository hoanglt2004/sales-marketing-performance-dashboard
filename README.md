# Sales & Marketing Performance Dashboard (Power BI)

Power BI dashboard project to monitor **Sales performance** and **Marketing spend** for a global sportswear business.  
Focus: **descriptive analytics**, KPI tracking, and business insights/recommendations.

---

## 1) Project Goals
- Track revenue/orders over time and across regions, products, and customers
- Understand marketing spend distribution by time/region/strategy
- Highlight concentration risks/opportunities (Pareto, top contributors)
- Provide recommendations and a roadmap for deeper attribution analytics

---

## 2) Dataset (CSV Files)

This project uses **6 CSV files**:

| File | Rows | What it contains | Key columns |
|---|---:|---|---|
| `Sales Orders.csv` | 64,104 | Transaction-level sales orders (USD) | `OrderNumber`, `OrderDate`, `Customer Name Index`, `Product Description Index`, `Delivery Region Index`, `Channel`, `Order Quantity`, `Unit Price`, `Line Total`, `Total Unit Cost` |
| `Customers.csv` | 175 | Customer master data | `Customer Index`, `Customer Names` |
| `Products.csv` | 30 | Product master data | `Index`, `Product Name` |
| `Regions.csv` | 994 | Delivery location (city/area) with geo & socio info | `id`, `name`, `state_code`, `state`, `population`, `median_income`, ... |
| `State Regions.csv` | 48 | State → macro region mapping | `State Code`, `State`, `Region` (Northeast/Midwest/South/West) |
| `Marketing Campaigns.csv` | 500 | Campaign-level marketing spend | `Campaign Name`, `Campaign Start`, `Campaign End`, `Region`, `Strategy`, `Cost` |

### Coverage
- Sales orders date range: **2014-01-01 → 2018-02-28**
- Marketing campaigns date range: **2014-01-05 → 2018-04-16**
- Channels in sales: **Wholesale / Distributor / Export**
- Currency: **USD** (in sales table)

---

## 3) Data Model (Star Schema)

### Fact
- **FactSalesOrders** (`Sales Orders.csv`)
  - Grain: **one row per order line**
  - Measures: `Line Total` (Revenue), `Order Quantity`, `Total Unit Cost`

### Dimensions
- **DimDate** (from `OrderDate`)
- **DimCustomers** (`Customers.csv`)  
  - Join: `Sales Orders[Customer Name Index]` → `Customers[Customer Index]`
- **DimProducts** (`Products.csv`)  
  - Join: `Sales Orders[Product Description Index]` → `Products[Index]`
- **DimDeliveryRegion** (`Regions.csv`)  
  - Join: `Sales Orders[Delivery Region Index]` → `Regions[id]`
- **DimMacroRegion** (`State Regions.csv`)  
  - Join: `Regions[state_code]` → `State Regions[State Code]`
  - Produces macro region buckets: Northeast / Midwest / South / West

### Marketing Table (Campaign-level)
- **FactMarketingCampaigns** (`Marketing Campaigns.csv`)
  - Grain: **one row per campaign**
  - Measures: `Cost` (Marketing Spend)
  - Joins (for analysis): `Region` (macro region) + `Campaign Start`/`End` (time)

> Note on granularity: Marketing is **campaign-level**, Sales is **order-level**.  
> This dashboard analyzes **spend distribution & trends**, not direct campaign-to-order ROI attribution.

---

## 4) Dashboard Contents (What you can explore)

### Sales Performance
- Total Revenue, Orders, Customers
- Revenue trend over time (monthly)
- Top states/regions by revenue & orders
- Top products/customers and Pareto contribution

### Marketing Performance
- Total marketing spend
- Spend trend over time
- Spend by macro region and strategy (channel mix)

---

## 5) Screenshots (Power BI)


### 5.1 Dashboard Overview
![Dashboard Overview](images/01_overview.png)  
*High-level view of sales & marketing KPIs with key filters (time, region, channel).*

### 5.2 Sales Performance
![Sales Performance](images/02_sales_performance.png)  
*Revenue/orders trend over time, top states/regions, and top contributors (products/customers) to identify concentration risks.*

### 5.3 Marketing Performance
![Marketing Performance](images/03_marketing_performance.png)  
*Marketing spend trend and breakdown by macro region (Northeast/Midwest/South/West) and strategy/channel mix.*

### 5.4 Data Model (Star Schema)
![Data Model](images/04_data_model.png)  
*Star schema with FactSalesOrders and dimensions (Date, Customers, Products, Delivery Region). Marketing campaigns are campaign-level and analyzed separately by time/region.*

---

## 6) Insights & Recommendations (Summary)
Examples of analysis outcomes:
- Total revenue is high (~$1.236B) with periods of decline → investigate demand/market saturation & channel mix
- Revenue/orders show concentration across a few states/regions and top contributors → dependency risk
- Pareto pattern: a small portion of products contributes a large portion of revenue → prioritize pricing/bundling and inventory strategy
- Marketing spend is concentrated in a few regions/strategies → review allocation efficiency before scaling




