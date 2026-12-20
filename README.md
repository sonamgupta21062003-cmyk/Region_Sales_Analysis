<img width="1643" height="718" alt="image" src="https://github.com/user-attachments/assets/0b93e5af-ed11-4332-b9fa-b6dab780606d" />



**An end-to-end business intelligence project: MySQL → Python → Power BI**

![MySQL](https://img.shields.io/badge/MySQL-Data%20Modelling-4479A1?logo=mysql&logoColor=white)
![Python](https://img.shields.io/badge/Python-Pandas%20%7C%20SciPy%20%7C%20Seaborn-3776AB?logo=python&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-3--page%20dashboard-F2C811?logo=powerbi&logoColor=black)
![Rows](https://img.shields.io/badge/Order%20lines-64%2C104-257de0)
![Period](https://img.shields.io/badge/Period-Jan%202014%20%E2%80%93%20Feb%202018-6a4ce2)

> **One-line summary:** A US business sold **$1.24 B** of goods at a steady **37.4 % margin** across 47 states, 3 channels and 30 products, but revenue has been **flat for four years**. Margin is almost identical everywhere, so profit is driven by *volume and coverage*, not by pricing, channel or city size.

---

## Table of contents

[![1. Business background and problem](https://img.shields.io/badge/1-Business%20background%20and%20problem-257de0?style=for-the-badge)](#1-business-background-and-problem)<br>
[![2. Project structure](https://img.shields.io/badge/2-Project%20structure-257de0?style=for-the-badge)](#2-project-structure)<br>
[![3. Tools and workflow](https://img.shields.io/badge/3-Tools%20and%20workflow-257de0?style=for-the-badge)](#3-tools-and-workflow)<br>
[![4. Data description](https://img.shields.io/badge/4-Data%20description-257de0?style=for-the-badge)](#4-data-description)<br>
[![5. SQL workflow](https://img.shields.io/badge/5-SQL%20workflow-6a4ce2?style=for-the-badge)](#5-sql-workflow)<br>
[![6. Python workflow](https://img.shields.io/badge/6-Python%20workflow-6a4ce2?style=for-the-badge)](#6-python-workflow)<br>
[![7. Headline KPIs](https://img.shields.io/badge/7-Headline%20KPIs-00a383?style=for-the-badge)](#7-headline-kpis)<br>
[![8. Business insights, with visuals](https://img.shields.io/badge/8-Business%20insights%2C%20with%20visuals-00a383?style=for-the-badge)](#8-business-insights-with-visuals)<br>
[![9. Statistical testing](https://img.shields.io/badge/9-Statistical%20testing-00a383?style=for-the-badge)](#9-statistical-testing)<br>
[![10. Power BI dashboard](https://img.shields.io/badge/10-Power%20BI%20dashboard-f47230?style=for-the-badge)](#10-power-bi-dashboard)<br>
[![11. Recommendations](https://img.shields.io/badge/11-Recommendations-f47230?style=for-the-badge)](#11-recommendations)<br>
[![12. Data quality notes and limitations](https://img.shields.io/badge/12-Data%20quality%20notes%20and%20limitations-f47230?style=for-the-badge)](#12-data-quality-notes-and-known-limitations)<br>
[![13. Future scope](https://img.shields.io/badge/13-Future%20scope-6c757d?style=for-the-badge)](#13-future-scope)<br>
[![14. How to reproduce](https://img.shields.io/badge/14-How%20to%20reproduce-6c757d?style=for-the-badge)](#14-how-to-reproduce)<br>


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

## 6. Python Analysis: Business Insights and Visuals

The Python analysis checked that the data can be trusted, explored how sales, cost and profit behave, and tested which factors really make performance differ. This section shows what it found, in business terms.

---

### 6.1 The numbers can be trusted

Revenue, cost and profit were re-calculated independently from the raw price, quantity and cost fields.

| Check | Result |
|---|---|
| Missing values | None in any of the 27 columns |
| Duplicate rows | None |
| Revenue, cost and profit re-calculated | **Match on every one of the 64,104 lines** |
| Loss-making sales | **None**; the smallest profit on any line is $125.60 |

**Business meaning.** Every KPI in this report rests on data that is complete, consistent and arithmetically correct.

---

### 6.2 A typical sale is smaller than the average sale

<img width="918" height="922" alt="image" src="https://github.com/user-attachments/assets/0428de6d-6768-4d1f-bc6f-4b266184a6b5" />


- The **typical** (median) sale is **$14,023**, but the **average** is **$19,281**, because a small number of very large sales pull the average up.
- Profit behaves the same way: typical **$5,091**, average **$7,203**.
- Order quantity is different. Every order is for **5 to 12 units**, spread almost evenly, with no unusually large or small orders.

**Business meaning.** Use the median when setting expectations for a normal sale, and treat large deals as a separate group. Because quantities are so uniform, **revenue swings come from price, not from volume per order**, which keeps inventory planning simple.

---

### 6.3 A small group of large sales carries a big share of profit

| Group | Lines | Share of all lines | Share of the total |
|---|---|---|---|
| Very large revenue lines (above $56,511) | 2,208 | 3.4 % | **11.6 % of revenue** |
| Very high-cost lines | 2,694 | 4.2 % | 14.6 % of cost |
| Very high-profit lines | 3,180 | 5.0 % | **18.6 % of profit** |

These large sales are genuine business orders, not errors, so they were **kept and flagged** instead of removed.

**Business meaning.** About 5 % of sales produce almost one-fifth of profit. Protecting those accounts matters far more than their number suggests.

---

### 6.4 An "order number" is really a standing order

The biggest sales appear again and again in the data. For example, order `SO - 0008500` (Product 8, 12 units, $78,712) recurs on many dates. The reason: every order number appears **six times**, with the same customer, product, quantity and price each time. Only the delivery city and date change.

**Business meaning.** Customers place repeat orders on fixed terms, so revenue is **recurring and predictable**. The flip side is that price and margin are locked in when the order is set up, which is why order set-up is where margin is won or lost (see 6.9).

---

### 6.5 Channels perform alike per sale




| Channel | Share of revenue | Profit margin | Average profit per order |
|---|---|---|---|
| Wholesale | 54.1 % | 37.02 % | $42.9 K |
| Distributor | 31.3 % | 37.65 % | $43.8 K |
| Export | 14.6 % | **38.01 %** | $43.2 K |

- Margins differ by **less than one percentage point**.
- When profit is totalled per order, the three channels are **statistically indistinguishable**.

**Business meaning.** No channel is clearly "better". Wholesale simply sells the most. Shifting volume between channels will not change profit much.

---

### 6.6 Regions earn the same profit per sale

<img width="805" height="565" alt="image" src="https://github.com/user-attachments/assets/d1429988-6402-4ebb-a55b-9f0dd57f30e2" />


<img width="1452" height="591" alt="image" src="https://github.com/user-attachments/assets/62608086-0acc-44b4-aa1a-8f49c001d58e" />


| Region | Profit per sale | Share of total profit |
|---|---|---|
| Northeast | $7,257 (highest) | 16.7 % (lowest) |
| Midwest | $7,240 | 26.0 % |
| South | $7,222 | 27.1 % |
| West | $7,127 | 30.2 % (highest) |

- The differences in profit per sale are **not significant**.
- **Coastal** (West + Northeast) and **Inland** (South + Midwest) earn almost the same revenue per sale: **$19,233 vs $19,323**.
- The Northeast's low share of profit is **not a performance problem**. It earns the *most* per sale. It is served in **165 cities against 302 in the West**.

**Business meaning.** Regions differ in how many sales they make, not in how good each sale is. Growth in the Northeast depends on **coverage**, not on fixing the region.

---

### 6.7 Products: a few sell very often, none are far apart in value

<img width="1265" height="648" alt="image" src="https://github.com/user-attachments/assets/da935826-9220-48a8-a662-bdfe1c2ac930" />


<img width="1246" height="687" alt="image" src="https://github.com/user-attachments/assets/ffa4ea70-6ff9-4ea2-a498-5d9d1d64148e" />



- **17 of 30 products** generate **80 %** of revenue. Products 26 and 25 alone generate **18.3 %**.
- The average revenue per sale is similar across all products (**$15.9 K to $22.2 K**).
- The top products win because they are **ordered far more often**: about 5,900 to 6,000 sales each against a typical product's 1,866.
- Margins sit between **34.4 % and 40.0 %**. Lowest: Product 12 (34.4 %), Product 14 (35.7 %), Product 2 (35.8 %). Highest: Product 9 (40.0 %).
- The large products with below-average margin are **Products 14, 2, 13, 15 and 3**. Bringing them to the company average margin would add about **$0.8 M profit a year**.

**Business meaning.** Product success is about **how often customers reorder**, so availability and service on Products 26 and 25 matter most. The margin gap is small but easy to act on, and it sits in the biggest products.

---

### 6.8 Revenue has been flat, and the seasonal pattern is mild

<img width="847" height="322" alt="image" src="https://github.com/user-attachments/assets/411a50b9-10d5-4a40-9641-1abc6d3a08eb" />


- Monthly revenue stays between **$21 M and $26 M** and profit between **$8 M and $10 M**, with **no growth trend** over four years.
- The deepest low is **February 2017** ($21.2 M). The chart draws each month at its last day, so it looks like a March dip. March 2017 was actually a strong rebound (**+23 %**).
- February looks weak in the monthly totals, but it has only 28 days. **Per day, February is on par with every other month.**
- May and August look like "strong" months, but per day they are only about 1 % above average.

**Business meaning.** There is no seasonal peak to plan around, and no growth to rely on. Set monthly targets **per trading day** so February is not mistaken for a miss.

---

### 6.9 What really drives revenue and margin

<img width="1266" height="825" alt="image" src="https://github.com/user-attachments/assets/4ccf161e-7f6a-4216-9036-c6796e73c834" />


| Relationship | Strength | Reading |
|---|---|---|
| Unit price vs revenue | **Very strong (0.91)** | Revenue follows the price of the order |
| Revenue vs profit | Strong (0.87) | Bigger sales earn more profit in dollars |
| Quantity vs revenue | Weak (0.34) | Quantity barely varies, so it matters little |
| **Revenue vs profit margin** | **None (0.00)** | Bigger sales are not more profitable per dollar |
| City population vs revenue | Negligible (0.06) | Big cities do not buy more |

**What explains margin?** Almost nothing in the data:

- Product, channel, region and warehouse each explain **less than 1 %** of the differences in margin.
- Margin is set **order by order**, from **15 % to 60 %**. The 37 % average hides a very wide spread.
- **One sale in three (33 %) earns under 30 % margin.** Raising those sales to 30 % would be worth up to about **$7.7 M profit a year** (an upper limit that assumes customers accept the change).

**Business meaning.** Changing the mix of products, channels or regions will not lift margin. The real lever is **pricing discipline on individual orders**: set a margin floor, review low-margin orders, and watch high-cost items.

---

### 6.10 Checking the notebook's own recommendations

| Recommendation | Verdict | What the data adds |
|---|---|---|
| Protect Products 26 and 25 | ✅ Supported | 18.3 % of revenue, driven by frequent reordering |
| Improve low-margin Products 12 and 14 | ✅ Supported, widen it | Add Products 2, 13, 15 and 3; they are larger (about $0.8 M a year) |
| Strengthen the Northeast | ⚠️ Refine | It earns the most per sale; the gap is **coverage** (165 vs 302 cities) |
| Protect the West | ✅ Supported | 30.1 % of revenue; California alone is 18.5 % |
| Plan around May and August | ⚠️ Weak | Only about +1 % per day; the February dip is a calendar effect |
| Track profit, not only revenue | ✅ Strongly supported | Margin swings from 15 % to 60 % between orders |

---

### 6.11 Key takeaways

1. **The data is clean and consistent**, so the findings are reliable.
2. **Revenue is flat.** Growth has to come from **new cities and new customers**, not from existing ones.
3. **Segments perform alike per sale.** Channels, regions and products earn nearly the same, so differences in totals come from **how many sales** each has.
4. **Margin is made at order set-up.** One sale in three earns under 30 %, and no segment explains it. A margin floor is the single biggest profit lever.
5. **About 5 % of sales produce nearly 19 % of profit.** Protect those accounts.
6. **Plan by trading day**, not by month, and expect no strong seasonal peak.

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
