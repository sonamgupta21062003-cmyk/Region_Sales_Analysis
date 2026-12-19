# USA Regional Sales & Financial Performance Intelligence

**An end-to-end business intelligence project: MySQL → Python → Power BI**

![MySQL](https://img.shields.io/badge/MySQL-Data%20Modelling-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20SciPy%20%7C%20Seaborn-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-3--page%20dashboard-F2C811?logo=powerbi&logoColor=black)
![Rows](https://img.shields.io/badge/Order%20lines-64%2C104-257de0)
![Period](https://img.shields.io/badge/Period-Jan%202014%20%E2%80%93%20Feb%202018-6a4ce2)

> **One-line summary:** A US business sold **$1.24 B** of goods at a steady **37.4 % margin** across 47 states, 3 channels and 30 products, but revenue has been **flat for four years**. Margin is almost identical everywhere, so profit is driven by *volume and coverage*, not by pricing, channel or city size.

---

## Table of contents

1. [Business background and problem](#1-business-background-and-problem)
2. [Project structure](#2-project-structure)
3. [Tools and workflow](#3-tools-and-workflow)
4. [Data description](#4-data-description)
5. [SQL workflow](#5-sql-workflow)
6. [Python workflow](#6-python-workflow)
7. [Headline KPIs](#7-headline-kpis)
8. [Business insights, with visuals](#8-business-insights-with-visuals)
9. [Statistical testing](#9-statistical-testing)
10. [Power BI dashboard](#10-power-bi-dashboard)
11. [Recommendations](#11-recommendations)
12. [Data-quality notes and known limitations](#12-data-quality-notes-and-known-limitations)
13. [Future scope](#13-future-scope)
14. [How to reproduce](#14-how-to-reproduce)

---

## 1. Business background and problem

A US-based business sells **30 products** through **3 sales channels** (Wholesale, Distributor, Export) to **175 customers** in about **990 cities** across **47 states**. It holds years of transaction data, product and geography reference tables, and a 2017 product budget, but has no single view of performance.

**Management wants to know**

| # | Question | Answered in |
|---|---|---|
| 1 | Which products and regions contribute most to revenue and profit? | Insights 2, 3, 5 |
| 2 | Which products sell a lot but earn a low margin? | Insight 3 |
| 3 | Which states and cities are under-performing? | Insights 5, 6 |
| 4 | Which channel performs best financially? | Insight 4 |
| 5 | How did 2017 actual sales compare with budget? | Insight 9 |
| 6 | What drives differences in sales performance? | Insights 7, 8 and [Section 9](#9-statistical-testing) |
| 7 | Can history support future planning? | Insight 1 and [Section 13](#13-future-scope) |

---

## 2. Project structure

```
USA-Regional-Sales-Analysis/
│
├── README.md
│
├── data/
│   ├── raw/
│   │   ├── Regional_Sales_Dataset.csv          # 64,104 order lines (fact table)
│   │   ├── Regional_Sales_Dataset3.csv         # 994 delivery cities + demographics
│   │   ├── products.csv                        # 30 products
│   │   ├── stateregion.csv                     # state → US region lookup
│   │   └── 2017budget.csv                      # 2017 budget per product
│   └── processed/
│       └── regional_sales_final_analysis.csv   # cleaned + engineered dataset (34 columns)
│
├── sql/
│   ├── 01_data_demo.sql        # DESCRIBE / preview of raw tables (as imported)
│   ├── 02_auditing.sql         # null checks, duplicate checks
│   ├── 03_cleaning.sql         # rename, retype, date conversion, header-row removal
│   ├── 04_joins_and_view.sql   # vw_sales_master + read-only Python user
│   └── 05_business_insights.sql# 20 business questions
│
├── notebooks/
│   └── USA_regionalsalesanalysis.ipynb         # Python: load view → audit → EDA
│
├── outputs/                                     # analysis exports (Python → CSV)
│   ├── 2_monthly_sales_trends.csv
│   ├── 3_product_profitability_summary.csv
│   ├── 4_regional_performance_summary.csv
│   ├── 5_channel_performance_summary.csv
│   └── 6_statistical_results.csv
│
├── powerbi/
│   └── regionsales.pbix                         # 3-page interactive dashboard
│
├── images/                                      # charts used in this README
│
└── scripts/
    └── generate_charts.py                       # rebuilds every chart in /images
```

---

## 3. Tools and workflow

```mermaid
flowchart LR
    A[5 raw CSV files] --> B[(MySQL<br/>regionalsales)]
    B --> C[Audit<br/>nulls · duplicates · types]
    C --> D[Clean<br/>rename · retype · dates]
    D --> E[Model<br/>fact + 3 dimensions]
    E --> F[[vw_sales_master<br/>64,104 rows × 27 cols]]
    F --> G[Python<br/>EDA · features · stats]
    F --> H[Power BI<br/>3-page dashboard]
    G --> I[Summary CSVs +<br/>final analysis dataset]
    I --> J[Insights and<br/>recommendations]
    H --> J
```

| Layer | Used for |
|---|---|
| **MySQL 8** | Auditing, cleaning, relational modelling, joins, analytical view, KPI queries |
| **Python** (pandas, NumPy, SQLAlchemy + PyMySQL, SciPy, Matplotlib, Seaborn) | Pulling the view, EDA, feature engineering, hypothesis tests, charts |
| **Power BI** | Management dashboard: KPIs, trends, map, product and channel views |

---

## 4. Data description

### 4.1 Source tables

| Table (after cleaning) | Rows | Role | Key columns |
|---|---|---|---|
| `regional_sales` | 64,104 | **Fact**: one row per order line | `OrderNumber`, `OrderDate`, `CustomerName` (an anonymised index), `Channel`, `Warehouse_Code`, `Delivery_Region_Index`, `Product_Description_Index`, `order_quantity`, `Unit_Price`, `Line_Total`, `Total_Unit_Cost` |
| `products` | 30 | Dimension | `Index`, `Product_Name` |
| `sales_orders` | 994 | Dimension (delivery city and demographics; the name is misleading, see [Section 12](#12-data-quality-notes-and-known-limitations)) | `Id`, `name`, `state_code`, `latitude`, `longitude`, `population`, `households`, `median_income`, `time_zone` |
| `stateregion` | 49 | Dimension (state → region) | `State_code`, `state`, `Region` |
| `Budget2017` | 30 | Budget | `Product_name`, `budget` |

### 4.2 Data model

```mermaid
erDiagram
    regional_sales }o--|| products : "Product_Description_Index = Index"
    regional_sales }o--|| sales_orders : "Delivery_Region_Index = Id"
    sales_orders }o--|| stateregion : "state_code = State_code"
    Budget2017 }o--|| products : "Product_name = Product_Name"
    regional_sales {
        text OrderNumber
        date OrderDate
        int CustomerName
        text Channel
        text Warehouse_Code
        int order_quantity
        decimal Unit_Price
        decimal Line_Total
        decimal Total_Unit_Cost
    }
    products { int Index
        text Product_Name }
    sales_orders { int Id
        text name
        text state_code
        int population
        int median_income }
    stateregion { text State_code
        text state
        text Region }
    Budget2017 { text Product_name
        decimal budget }
```

### 4.3 Shape of the data (verified)

| Property | Value |
|---|---|
| Order lines | **64,104** |
| Time span | 1 Jan 2014 to 28 Feb 2018 (1,520 distinct order days; **2018 contains only Jan–Feb**) |
| Customers | 175 (every customer has 222–540 lines) |
| Products | 30 |
| Channels | Wholesale, Distributor, Export |
| Warehouses | 4 (`AXW291`, `GUT930`, `NXH382`, `FLR025`) |
| Delivery cities | 993 with sales, in 47 states (including DC), grouped into 4 US regions |
| Currency | USD only |
| Quantity per line | 5 to 12 units, roughly evenly spread |
| Missing values | **0** in all 27 view columns; **0** fully duplicated rows |

**Engineered columns** (added in Python, 34 columns in the final file): `Profit_Margin_Pct`, `Region_Group` (Coastal = West + Northeast; Inland = South + Midwest), `Is_High_Value_Order` (line value above roughly $56.5 K, the top 3.4 % of lines), `Order_Year`, `Order_Month`, `Order_Month_Name`, `Order_Quarter`.

> **How to read "orders".** `OrderNumber` is *not* a unique transaction ID. The 10,684 distinct order numbers each appear on exactly **6 lines**, one customer and one channel, spread over about 6 different dates. This README therefore counts **order lines** (64,104) as the unit of analysis and reports "per order" figures per line. Revenue per distinct order number is $115,684; revenue per line is $19,281.

---

## 5. SQL workflow

### Step 1: Load and inspect (`01_data_demo.sql`, `02_auditing.sql`)

- Imported the five CSVs into schema `regionalsales`. Every column arrived as `text` and several header names were corrupted by a UTF-8 byte-order mark (`ï»¿OrderNumber`).
- `DESCRIBE` and `LIMIT 5` previews on every table.
- Null audit on every column of the fact, product and geography tables: **no nulls**.
- Duplicate audit on `OrderNumber` and on `OrderNumber + Product`: repeated order numbers confirmed (see the "orders" note above).

### Step 2: Clean (`03_cleaning.sql`)

| Problem found | Fix applied |
|---|---|
| BOM-damaged column names (`ï»¿Index`, `ï»¿id`, `ï»¿Column1`…) | `ALTER TABLE … RENAME COLUMN` |
| Spaces in column names | Renamed to snake_case (`Customer Name Index` → `CustomerName`, etc.) |
| Two empty trailing columns (`MyUnknownColumn`, `MyUnknownColumn_[0]`) | `DROP COLUMN` |
| Prices stored as text with thousands separators (`2,499.10`) | `REPLACE(',','')`, then `MODIFY … DECIMAL(12,2)` |
| Dates stored as text (`01-01-2014`) | `STR_TO_DATE(OrderDate,'%d-%m-%Y')`, then `MODIFY … DATE` |
| Header text loaded as the first data row in `stateregion` and `Budget2017` | Deleted the first row; renamed `Column1/2/3` → `State_code`, `state`, `Region` |
| Budget stored in Indian digit grouping (`30,16,489.21`) | Commas removed → `3016489.21` (correct value) |
| Unclear table names | `Regional Sales Dataset` → `regional_sales`, `Regional Sales Dataset3` → `sales_orders`, `2017budget` → `Budget2017` |

### Step 3: Model and join (`04_joins_and_view.sql`)

One analytical view serves both Python and Power BI, so every tool reads the **same numbers**:

```sql
CREATE OR REPLACE VIEW vw_sales_master AS
SELECT rs.OrderNumber, rs.OrderDate, rs.CustomerName AS Customer_Index, rs.Channel,
       rs.Currency_Code, rs.Warehouse_Code, rs.order_quantity, rs.Unit_Price, rs.Line_Total,
       rs.Total_Unit_Cost,
       (rs.Total_Unit_Cost * rs.order_quantity)                       AS Total_Cost,
       (rs.Line_Total - (rs.Total_Unit_Cost * rs.order_quantity))     AS Profit,
       p.`Index` AS Product_Index, p.Product_Name,
       so.Id AS Region_Id, so.name AS City_Name, so.country AS County, so.state_code,
       sr.state AS State_Name, sr.Region, so.type AS Location_Type,
       so.latitude, so.longitude, so.population, so.households, so.median_income, so.time_zone
FROM regional_sales rs
LEFT JOIN products    p  ON rs.Product_Description_Index = p.`Index`
LEFT JOIN sales_orders so ON rs.Delivery_Region_Index    = so.Id
LEFT JOIN stateregion sr ON so.state_code                = sr.State_code;
```

**Join check:** the view returns **64,104 rows**, the same as the fact table, so the joins do not duplicate rows. No lookup produced a null (0 nulls in every view column).

**Security:** a dedicated `python_user` is granted only `SELECT, SHOW VIEW` on the schema, so the notebook cannot change data.

### Step 4: Business questions (`05_business_insights.sql`)

| # | Question | Status in the SQL file |
|---|---|---|
| 1 | Total revenue, cost, profit | ✅ `$1,235,968,899.00` / `$774,196,574.10` / `$461,772,324.90` |
| 2 | Monthly and quarterly trend | ✅ year / month with orders, revenue, profit |
| 3–4 | Top products by revenue and by profit | ✅ Product 26 leads both |
| 5 | High revenue but low margin | ✅ CTE with above-average-revenue filter |
| 6–7 | Revenue by state and region | ✅ California / West lead |
| 9–10 | Population vs sales; sales per capita | ✅ city-level revenue per capita |
| 11–20 | Product share, customers, top 10 %, AOV, volume, channel, budget, MoM, best combination | ⬜ listed as stubs, **solved below** |

#### SQL for the open questions (tested)

These run on MySQL 8 and were checked by loading the final dataset into a test database and comparing against pandas. They reproduce the same figures quoted in this README.

```sql
-- 11. Revenue contribution of each product
SELECT Product_Name,
       ROUND(SUM(Line_Total),2)                                                   AS revenue,
       ROUND(100*SUM(Line_Total)/SUM(SUM(Line_Total)) OVER (),2)                  AS revenue_share_pct
FROM vw_sales_master GROUP BY Product_Name ORDER BY revenue DESC;          -- Product 26 = 9.49 %

-- 12. Customers by revenue
SELECT Customer_Index, ROUND(SUM(Line_Total),2) AS revenue, ROUND(SUM(Profit),2) AS profit
FROM vw_sales_master GROUP BY Customer_Index ORDER BY revenue DESC;        -- Customer 100 = $12.64 M

-- 13. Top 10 % of customers
WITH c AS (SELECT Customer_Index, SUM(Line_Total) AS revenue FROM vw_sales_master GROUP BY Customer_Index),
     r AS (SELECT *, NTILE(10) OVER (ORDER BY revenue DESC) AS decile FROM c)
SELECT COUNT(*) AS customers, ROUND(SUM(revenue),2) AS revenue,
       ROUND(100*SUM(revenue)/(SELECT SUM(revenue) FROM c),2) AS pct_of_total
FROM r WHERE decile = 1;                                                   -- 18 customers = 15.0 %

-- 14. Average order value (state the unit: per order number or per line)
SELECT ROUND(SUM(Line_Total)/COUNT(DISTINCT OrderNumber),2) AS revenue_per_order_number,   -- 115,684.10
       ROUND(AVG(Line_Total),2)                             AS avg_line_value              --  19,280.68
FROM vw_sales_master;

-- 15. Highest sales volume
SELECT Product_Name, SUM(order_quantity) AS units
FROM vw_sales_master GROUP BY Product_Name ORDER BY units DESC;            -- Product 26: 50,364 units

-- 16. Channel revenue and profit
SELECT Channel, ROUND(SUM(Line_Total),2) AS revenue, ROUND(SUM(Profit),2) AS profit,
       ROUND(100*SUM(Profit)/SUM(Line_Total),2) AS margin_pct
FROM vw_sales_master GROUP BY Channel ORDER BY revenue DESC;

-- 17. 2017 actual vs budget (total)
WITH a AS (SELECT Product_Name, SUM(Line_Total) AS actual
           FROM vw_sales_master WHERE YEAR(OrderDate) = 2017 GROUP BY Product_Name)
SELECT ROUND(SUM(a.actual),2) AS actual, ROUND(SUM(b.budget),2) AS budget,
       ROUND(100*SUM(a.actual)/SUM(b.budget),1) AS achievement_pct
FROM a JOIN Budget2017 b ON b.Product_name = a.Product_Name;               -- see Insight 9 caveat

-- 18. Per-product budget variance
WITH a AS (SELECT Product_Name, SUM(Line_Total) AS actual
           FROM vw_sales_master WHERE YEAR(OrderDate) = 2017 GROUP BY Product_Name)
SELECT a.Product_Name, ROUND(a.actual,2) AS actual, b.budget,
       ROUND(a.actual - b.budget,2) AS variance,
       ROUND(100*a.actual/b.budget,1) AS achievement_pct
FROM a JOIN Budget2017 b ON b.Product_name = a.Product_Name ORDER BY achievement_pct;

-- 19. Month-over-month revenue growth
WITH m AS (SELECT DATE_FORMAT(OrderDate,'%Y-%m') AS ym, SUM(Line_Total) AS revenue
           FROM vw_sales_master GROUP BY ym)
SELECT ym, ROUND(revenue,2) AS revenue,
       ROUND(100*(revenue - LAG(revenue) OVER (ORDER BY ym)) / LAG(revenue) OVER (ORDER BY ym),2) AS mom_pct
FROM m ORDER BY ym;

-- 20. Most profitable region + product + channel combination
SELECT Region, Product_Name, Channel, ROUND(SUM(Profit),2) AS profit
FROM vw_sales_master GROUP BY Region, Product_Name, Channel ORDER BY profit DESC LIMIT 10;
-- West + Product 26 + Wholesale = $7.90 M
```

---

## 6. Python workflow

| Stage | What was done | Output |
|---|---|---|
| **1. Connect** | SQLAlchemy engine (`mysql+pymysql`) using the read-only `python_user` | Connection confirmed |
| **2. Load** | `pd.read_sql("SELECT * FROM vw_sales_master")` | DataFrame, **64,104 × 27** |
| **3. Quality checks** | `isnull().sum()`, `duplicated().sum()`, `dtypes` | 0 nulls, 0 duplicates; `OrderDate` converted to `datetime64` |
| **4. Descriptive stats** | `describe()` on 9 numeric and 6 categorical columns; mean, median, std, skewness | See table below |
| **5. Feature engineering** | `Profit_Margin_Pct`, `Region_Group`, `Is_High_Value_Order`, year / month / quarter | `regional_sales_final_analysis.csv` (34 columns) |
| **6. Aggregations** | Monthly trend, product, region/state and channel summaries | `outputs/2_…` to `5_…csv` |
| **7. Statistical tests** | Kruskal–Wallis, Pearson and Spearman correlations | `outputs/6_statistical_results.csv` |
| **8. Visuals** | Trend, Pareto, scatter, heat-map, channel and region charts | `images/` (rebuilt with `scripts/generate_charts.py`) |

**Why non-parametric tests?** Skewness shows the data is far from normal:

| Variable | Mean | Median | Skewness |
|---|---|---|---|
| Line_Total | $19,281 | $14,023 | 1.23 |
| Profit | $7,203 | $5,091 | **1.74** |
| Unit_Price | $2,284 | $1,856 | 0.84 |
| order_quantity | 8.44 | 8 | 0.03 (symmetric) |
| population | 159,097 | 83,298 | **13.79** |
| households | 57,025 | 29,518 | **14.02** |

Revenue, profit and city size are right-skewed (a few very large values pull the mean up), so **medians, Kruskal–Wallis and Spearman** are the safer choices than means, ANOVA and Pearson alone.

---

## 7. Headline KPIs

| KPI | Value |
|---|---|
| **Revenue** | **$1,235,968,899** |
| **Cost** | $774,196,574 |
| **Profit** | **$461,772,325** |
| **Profit margin** | **37.36 %** |
| Units sold | 541,146 |
| Order lines | 64,104 |
| Average line value / profit per line | $19,281 / $7,203 |
| Customers / products / states / cities | 175 / 30 / 47 / 993 |
| Best product (revenue and profit) | Product 26: $117.3 M revenue, $44.4 M profit |
| Best state | California: $228.8 M (18.5 %) |
| Best channel by size | Wholesale: $668.2 M (54.1 %) |

Revenue, cost and profit tie out exactly across three independent sources: the SQL query, the Python dataset and the sum of the channel summary file.

---

## 8. Business insights, with visuals

### Insight 1: Revenue has been flat for four years

![Monthly trend](images/01_monthly_trend.png)

![Annual revenue](images/02_annual_revenue.png)

| Year | Revenue | vs previous year |
|---|---|---|
| 2014 | $297.5 M | n/a |
| 2015 | $298.4 M | +0.3 % |
| 2016 | $298.1 M | –0.1 % |
| 2017 | $293.8 M | **–1.4 %** |
| 2018 (Jan–Feb only) | $48.1 M | not comparable |

**What it shows.** Monthly revenue stays inside a $21 M to $26 M band for 50 months. Profit tracks revenue at about $9 M a month. There is no growth trend.

**Like-for-like check.** Jan–Feb 2018 ($48.1 M) is **+6.3 %** above Jan–Feb 2017 ($45.3 M), but 2017 was the weakest comparison year. Against Jan–Feb 2014 ($48.9 M) it is still **1.6 % lower**. The early-2018 rebound only gets the business back to its 2014 level.

**Business meaning.** The business is mature or saturated in its current accounts and territories. Any growth plan has to come from *new* demand (new customers, new cities), not from lifting the existing base.

---

### Insight 2: Seasonality is mild; the February "dip" is a calendar effect

![Seasonality](images/10_seasonality_index.png)

Using the four full years (2014–2017), February is the only month clearly below average (index 92). Quarters are close to equal: Q1 24.5 %, Q2 24.8 %, Q3 25.1 %, Q4 25.6 %.

February has 28 days against an average month of about 30.4 (28 ÷ 30.4 = 0.92), so the dip is explained by **fewer trading days**, not weaker demand. The largest month-over-month swing in the data is **+22.98 % in March 2017**, a bounce after the –11.56 % February. Orders arrive on every day of the week, including weekends (each weekday carries 14 % to 15 % of lines), so this is not a business-day pattern.

**Business meaning.** Inventory and staffing do not need a seasonal build-up. Evaluate monthly targets **per day**, otherwise February always looks like a miss.

---

### Insight 3: Revenue is concentrated in a few products, and the big ones are not the most profitable

![Product Pareto](images/03_product_revenue_pareto.png)

| Concentration | Share of revenue |
|---|---|
| Top 2 products (26 and 25) | 18.3 % |
| Top 5 | 36.5 % |
| Top 10 | 59.9 % |
| **Top 17 of 30** | **80 %** |
| Bottom 10 | 13.7 % |

![Revenue vs margin by product](images/04_product_revenue_vs_margin.png)

Margins range only from **34.4 % (Product 12)** to **40.0 % (Product 9)**. The "star" products 26 and 25 sit close to the average (37.9 % and 38.0 %), so they are good because of **volume**, not margin.

**High revenue but below-average margin (the leakage list)**

| Product | Revenue | Margin | Gap to overall 37.36 % | Profit forgone |
|---|---|---|---|---|
| **Product 14** | $75.4 M | **35.72 %** | –1.6 pp | ≈ $1.24 M |
| Product 2 | $57.4 M | 35.83 % | –1.5 pp | ≈ $0.88 M |
| Product 13 | $78.3 M | 36.68 % | –0.7 pp | ≈ $0.54 M |
| Product 15 | $67.3 M | 36.77 % | –0.6 pp | ≈ $0.40 M |
| Product 3 | $51.8 M | 36.75 % | –0.6 pp | ≈ $0.32 M |
| **Total** | | | | **≈ $3.4 M over 50 months (≈ $0.8 M a year)** |

**Business meaning.** Bringing these five products up to the company average margin is worth roughly $0.8 M a year with no extra volume. It is a *price and cost review* task, not a growth task. Product 9, 30 and 28 (38.9 % to 40.0 %) show what a better-margin product looks like, but they are small (1.2 % to 1.7 % of revenue each).

---

### Insight 4: Channels are almost equal on quality; Wholesale wins on size

![Channel performance](images/05_channel_performance.png)

| Channel | Revenue | Share | Profit | Margin | Mean revenue per line |
|---|---|---|---|---|---|
| Wholesale | $668.2 M | 54.1 % | $247.3 M | 37.02 % | $19.3 K |
| Distributor | $387.1 M | 31.3 % | $145.8 M | 37.65 % | $19.4 K |
| Export | $180.6 M | 14.6 % | $68.7 M | **38.01 %** | $18.9 K |

The tests agree that the channel differences are *real but tiny* (Section 9): the margin spread is **0.99 percentage points**. Export earns the best margin on the smallest base. If Wholesale earned Export's margin, profit would rise by about **$6.6 M** (about $1.6 M a year), a ceiling, not a forecast.

**Business meaning.** Do not restructure the channel mix expecting a big profit jump. Use Wholesale as the volume engine and test whether Wholesale discounts can be tightened toward the Distributor margin level.

---

### Insight 5: West and California lead, but every region earns the same margin

![Region and channel](images/06_region_channel.png)

| Region | Revenue | Share | Margin | Cities served | Revenue per city |
|---|---|---|---|---|---|
| West | $372.1 M | 30.1 % | 37.42 % | 302 | $1.23 M |
| South | $335.1 M | 27.1 % | 37.35 % | 268 | $1.25 M |
| Midwest | $320.3 M | 25.9 % | 37.49 % | 258 | $1.24 M |
| Northeast | $208.4 M | 16.9 % | 37.07 % | 165 | $1.26 M |

**Key finding.** Revenue per city is almost the same in every region ($1.23 M to $1.26 M). The Northeast is not a weaker market; it is simply **served in fewer cities** (165 vs 302 in the West). Regional revenue is effectively *number of cities covered × about $1.24 M*. This matches the statistical test: profit does **not** differ significantly across regions (p = 0.104).

**Business meaning.** "Which region performs best?" is the wrong question. The useful one is "where are we not yet selling?". Coverage, not regional strength, drives revenue.

---

### Insight 6: A small group of states carries the business; the long tail is thin

![Top states](images/07_top_states.png)

- **California alone is 18.5 %** ($228.8 M, 186 cities). The top 5 states (CA, IL, FL, TX, NY) are **46.1 %** and the top 10 are **63.9 %** of revenue.
- Smallest states: **Delaware ($1.2 M)**, Maine ($1.6 M), District of Columbia ($1.7 M), South Dakota ($1.7 M), Wyoming ($1.8 M). Each is served in only 1 or 2 cities.
- Lowest margins: Rhode Island 35.04 %, Maine 35.66 %, New Mexico 35.70 %, Mississippi 35.71 %. Highest: Nebraska 39.36 %, Wyoming 38.91 %, Montana 38.78 %. These are all small states, so the swings are partly noise.
- **California is a concentration risk**: one state is nearly one-fifth of sales.

At city level the footprint is wide and shallow: the **top 20 cities are only 3.4 %** of revenue and the **bottom half of cities is 40 %**. The best city, Arlington Heights (IL), contributes roughly 0.2 %.

**Business meaning.** The network is diversified at city level (good for resilience) but concentrated at state level. Growth in the next-largest states (IL, FL, TX, NY) is likelier to move the total than growth in the small states, and it would also dilute the California concentration.

---

### Insight 7: City population and income do not predict sales

![Population vs revenue](images/08_population_vs_revenue.png)

- Population vs city revenue: **Spearman ρ = 0.03**, Pearson r = 0.06. Statistically borderline (p = 0.0498), practically zero.
- **New York City has 8.55 M people and only $1.59 M of revenue**, the lowest revenue per head in the data ($0.19). Small cities such as Brookhaven (GA) reach $43.81 per head.
- Splitting cities into median-income quartiles gives nearly equal revenue ($308 M to $310 M per quartile) and line value ($19.2 K to $19.4 K).

**Business meaning.** Sales are **account-driven**, not market-size-driven. The company sells to a fixed set of customers who happen to be delivered to many cities. Targeting large or wealthy cities would not by itself raise sales, and "per-capita" league tables are misleading here because the denominator has no relationship to the numerator.

---

### Insight 8: Margin is structurally ~37 %, so profit is a volume story

![Correlation heat-map](images/09_correlation_heatmap.png)

- **Revenue vs profit margin: r = 0.0002** (p = 0.97). Bigger lines are *not* more profitable per dollar.
- Margin by unit-price quartile: 37.0 %, 37.7 %, 37.6 %, 37.2 %, essentially flat.
- **Unit price vs revenue: r = 0.91.** Quantity vs revenue is only r = 0.34. Revenue is set mostly by the **price tier of the product** because every line carries a similar 5 to 12 units.
- Revenue vs profit: r = 0.87.
- High-value lines (above about $56.5 K; 2,208 lines, 3.4 %) bring **11.6 % of revenue and 11.8 % of profit**, so they do not earn extra margin either.

**Business meaning.** Pricing looks **cost-plus**: roughly the same markup on everything. That is predictable, but it means there is no "premium" segment to chase. One extra margin point on all sales is worth about **$12.4 M** over the period, so pricing discipline and cost-of-goods negotiation matter as much as selling more.

---

### Insight 9: 2017 budget comparison, and why it should not be presented as a win yet

| Measure | Value |
|---|---|
| Total 2017 budget (30 products) | $62.7 M |
| Total 2017 actual revenue | $293.8 M |
| Apparent achievement | **469 %** |
| Range across products | 339 % (Product 23) to 632 % (Product 29) |

Every one of the 30 products "beat" its budget by 3.4× to 6.3×. Budget allocation follows the same ranking as sales (Products 26, 25, 14 and 5 have the largest budgets), so the *shape* is sensible, but the *scale* is about one-fifth of actual sales.

**Interpretation.** A uniform 3× to 6× overshoot is much more likely a **definition mismatch** than a genuine outperformance. Possible causes: the budget covers a subset of channels or customers, it is a profit or cost budget, it is in different units, or a digit grouping was mis-read. The cleaning step does parse the Indian-style `30,16,489.21` correctly as 3,016,489.21, so the parsing is not the cause.

**Action.** Confirm with Finance what the budget measures before using this comparison. Until then, treat "budget achievement" as *unvalidated*. This is the most important open item in the project.

---

### Insight 10: Customers are a strength; operations are concentrated in one warehouse

- **Customers:** 175 customers. The largest (customer 100, $12.6 M) is only **1.0 %** of revenue. The top 5 customers are 4.7 % and the **top 10 % (18 customers) are 15.0 %**. There is **no key-account dependency**.
- **Warehouses:** `AXW291` ships **47.4 %** of revenue, `GUT930` 23.3 %, `NXH382` 19.1 % and `FLR025` 10.3 %. Margins are similar (37.1 % to 38.0 %; `NXH382` is highest at 37.97 %).
- **Best single combination:** West + Product 26 + Wholesale earns **$7.90 M** profit; the next two (Midwest, South, same product and channel) earn $6.85 M and $6.67 M. Product 26 through Wholesale dominates the top of the list.

**Business meaning.** Customer risk is low; **warehouse and single-state risk are the real concentrations**. A disruption at `AXW291` would affect almost half of sales.

---

## 9. Statistical testing

From `outputs/6_statistical_results.csv` (α = 0.05):

| Analysis | Test | Statistic | p-value | Significant | Plain-English meaning |
|---|---|---|---|---|---|
| Revenue across channels | Kruskal–Wallis | 14.40 | 0.0007 | ✅ | Channels differ, but the mean line values are $18.9 K to $19.4 K, a small effect |
| Profit across regions | Kruskal–Wallis | 6.17 | 0.104 | ❌ | Regions earn statistically the same profit per line |
| Revenue across products | Kruskal–Wallis | 339.57 | 1.1e-54 | ✅ | Products differ strongly; this is the main driver of revenue |
| Profit margin % across channels | Kruskal–Wallis | 36.25 | 1.3e-08 | ✅ | Real but small: 37.0 % to 38.0 % |
| Order quantity vs revenue | Pearson (Spearman 0.32) | r = 0.335 | ≈ 0 | ✅ | Moderate link |
| Unit price vs revenue | Pearson (Spearman 0.93) | r = 0.909 | ≈ 0 | ✅ | **Strongest driver of revenue** |
| Unit cost vs profit | Pearson (Spearman 0.71) | r = 0.584 | ≈ 0 | ✅ | Costlier items yield more profit in dollars |
| Revenue vs profit | Pearson (Spearman 0.91) | r = 0.872 | ≈ 0 | ✅ | Profit follows revenue |
| Revenue vs margin % | Pearson (Spearman 0.00) | r = 0.0002 | 0.966 | ❌ | **Margin is independent of deal size** |
| City population vs regional revenue | Pearson (Spearman 0.03) | r = 0.062 | 0.0498 | ✅ (borderline) | Significant only because n is large; the effect is negligible |

> **Lesson for readers:** with 64,104 rows almost any difference is "statistically significant". The right question is *how large* the effect is, which is why this README reports effect sizes (percentage-point margins, dollar gaps) beside every p-value.

---

## 10. Power BI dashboard

File: `powerbi/regionsales.pbix`. Three report pages (1920 × 1080), built on the same `vw_sales_master` data, with a Fluent 2 base theme, image backgrounds and two custom visuals (ZebraBI Cards, Histogram Pro).

| Page | Purpose | Visuals |
|---|---|---|
| **Page 1: Executive overview** | One-screen health check | KPI cards (Total Revenue, Total Cost, Total Profit, Total Orders, Total Units); **line chart** of monthly revenue and profit; **combo chart** (revenue columns + profit line by month); **donut** of revenue by channel; **bar** of profit by channel; **bar** of revenue by product |
| **Page 2: Regional performance** | Where the money is made | **Map** of cities by revenue (latitude / longitude, region colouring); **bar** of revenue and profit by region; **bar** of revenue and profit by city |
| **Page 3: Product profitability** | What to promote, fix or drop | KPI cards (Profit Margin %, Total Profit, product count, Total Units, Average Profit per Order); **scatter** of revenue vs margin (bubble = profit); **treemap** of profit by product; **ZebraBI card** comparing each product's revenue with the previous year |

**Measures used:** Total Revenue, Total Cost, Total Profit, Total Orders, Total Units, Profit Margin %, Average Profit per Order, Previous Year Revenue.

**How to use it:** read Page 1 to see overall health; use the map on Page 2 to spot cities and states with weak coverage; use the scatter on Page 3 to find products in the "high revenue / low margin" corner (Insight 3).

<!-- Add your dashboard screenshots to /images and uncomment:
![Page 1](images/powerbi_page1_overview.png)
![Page 2](images/powerbi_page2_regional.png)
![Page 3](images/powerbi_page3_products.png)
-->

---

## 11. Recommendations

Ordered by size of impact and ease of action.

| Priority | Recommendation | Evidence | Expected effect |
|---|---|---|---|
| **1** | **Grow by adding coverage, not by pushing existing markets.** Prioritise the Northeast and the thin states (cities served: NE 165 vs West 302). Each new city is worth about $1.24 M over the period. | Insights 1, 5, 7 | The only lever that addresses the flat revenue |
| **2** | **Fix the margin leakage on Products 14, 2, 13, 15 and 3** through a price and cost-of-goods review. | Insight 3 | ≈ $0.8 M profit a year at no extra volume |
| **3** | **Validate the 2017 budget definition** with Finance, then rebuild a budget-vs-actual view in Power BI. | Insight 9 | Removes a misleading "469 %" figure from reporting |
| **4** | **Reduce concentration risk**: set a back-up plan for warehouse `AXW291` (47 % of revenue) and a growth target for IL, FL, TX and NY so California falls below 18 %. | Insights 6, 10 | Resilience |
| **5** | **Protect the Wholesale margin**: audit discounting and bring it towards Distributor (37.65 %) and Export (38.01 %) levels. | Insight 4 | Up to ≈ $6.6 M over the period if Wholesale matched Export |
| **6** | **Keep the winners stocked**: Products 26 and 25 are 18 % of revenue and sell the most units. | Insight 3 | Avoids lost sales on the top lines |
| **7** | **Review the tail**: 13 products give only 20 % of revenue. Keep the high-margin ones (9, 30, 28); consider range reduction for low-margin, low-revenue ones (Product 12: 34.4 %, $24 M). | Insight 3 | Simplifies the range |
| **8** | **Set monthly targets per trading day**, not per month. | Insight 2 | Avoids a false February "miss" |
| **9** | **Stop using population or per-capita tables for territory planning.** Use account and coverage metrics instead. | Insight 7 | Better targeting |

---

## 12. Data-quality notes and known limitations

| # | Issue | Impact | Suggested fix |
|---|---|---|---|
| 1 | `OrderNumber` repeats (each number appears on 6 lines over different dates). | "Total orders" can mean 10,684 (distinct numbers) or 64,104 (lines). Monthly "orders" in the summary file add up to about 60 K, not 10,684. Per-order averages in `5_channel_performance_summary.csv` are per **line**. | Define "order" in the data dictionary; ask the data owner whether a line ID exists. |
| 2 | **2018 has only Jan–Feb.** | A naive year chart shows an –84 % collapse. | Filter to full years or compare like-for-like months. |
| 3 | **Budget scale mismatch** (budget is about 21 % of actual). | Budget achievement is unreliable. | See Insight 9. |
| 4 | 100 lines have `median_income = 0` and 47 lines have `households = 0` (for example Louisville, KY and Milford, CT). | Slightly understates income averages. | Treat 0 as missing in demographic analysis. |
| 5 | `sales_orders` actually holds **delivery cities**, not sales orders. The view exposes `so.country AS County`, but the column holds county names. | Confusing for new readers. | Rename to `dim_city` and `County`. |
| 6 | `03_cleaning.sql` runs the `Budget2017` `UPDATE` (before the table is renamed) and the column rename in the wrong order. | The script fails if run top to bottom on a fresh database. | Move the `RENAME TABLE` and `RENAME COLUMN` statements above the `UPDATE`. |
| 7 | Header rows removed with `DELETE … LIMIT 1`. | Risky: removes any "first" row. | Use `DELETE … WHERE State_code = 'State Code'`. |
| 8 | Database credentials are written in plain text in the SQL script and the notebook. | Security risk if pushed to GitHub. | Use environment variables or a `.env` file (git-ignored), and rotate the password. |
| 9 | `1_cleaned_analysis_dataset.csv` and `regional_sales_final_analysis.csv` are **identical files** (same 64,104 rows and 34 columns). | Duplicate storage. | Keep one. |
| 10 | The notebook file currently contains stages 1–4 (load, audit, descriptive statistics). Feature engineering, summaries, tests and charts exist as exported files but not as notebook cells. | The project cannot be reproduced from the notebook alone. | Add the missing cells, or use `scripts/generate_charts.py` for charts. |
| 11 | The data looks synthetic or heavily normalised (uniform quantities, near-constant margin, equal revenue per city). | Real-world data would show more spread. | Treat the findings as a methodology demonstration. |

---

## 13. Future scope

- **Revenue forecasting.** With flat history, a seasonal-naive or Holt–Winters baseline per product is the right start; evaluate with a rolling-origin back-test. Machine learning will only add value if new drivers (promotions, customer attributes, prices) are available.
- **Customer segmentation** (RFM and clustering) on the 175 customers to separate high-frequency and high-value accounts.
- **Coverage-gap model**: score cities not yet served by similarity to well-performing ones (using the demographic fields).
- **Price-elasticity analysis**, once discount and price-change history are available.
- **Budget vs actual dashboard page** after the budget definition is confirmed.
- **Automated pipeline**: scheduled refresh of the view and a data-quality test suite (row counts, null checks, join checks).

---

## 14. How to reproduce

```bash
# 1. Load data into MySQL 8
mysql -u root -p -e "CREATE DATABASE regionalsales;"
# import the 5 raw CSVs (Workbench Table Data Import Wizard or LOAD DATA INFILE)

# 2. Run the SQL scripts in order
mysql -u root -p regionalsales < sql/02_auditing.sql
mysql -u root -p regionalsales < sql/03_cleaning.sql
mysql -u root -p regionalsales < sql/04_joins_and_view.sql

# 3. Python environment
pip install pandas numpy matplotlib seaborn scipy sqlalchemy pymysql jupyter
export DB_USER=python_user DB_PASSWORD='<your password>'   # never hard-code credentials
jupyter notebook notebooks/USA_regionalsalesanalysis.ipynb

# 4. Rebuild the README charts
python scripts/generate_charts.py data/processed/regional_sales_final_analysis.csv images

# 5. Open powerbi/regionsales.pbix in Power BI Desktop and refresh the data source
```

Python connection pattern (credentials read from the environment):

```python
import os
from sqlalchemy import create_engine, URL

url = URL.create("mysql+pymysql",
                 username=os.environ["DB_USER"], password=os.environ["DB_PASSWORD"],
                 host="localhost", database="regionalsales")
engine = create_engine(url)
df = pd.read_sql("SELECT * FROM vw_sales_master", engine)
```

---

## Author

**Sonam Gupta**: Computer Science student and aspiring Data Analyst (SQL, Python, Power BI, Machine Learning).

*If this project helped you, a ⭐ on the repo is appreciated.*
