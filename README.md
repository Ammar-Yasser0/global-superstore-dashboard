# Global Superstore Dashboard (Power BI)

**A 4-page report that shows a global retailer where it makes money, where it loses it, and how fast it ships.**

![Overview](images/overview.png)

## The Data
**51,290 order lines** (25,728 orders) from a global retailer, **2012 to 2015**, across 5 markets and 165 countries: sales, profit, discount, shipping cost, ship mode, order priority, customer segment and product category.

## Report Pages
| Page | What it answers |
|---|---|
| **Overview** | Total sales ($12.64M), profit ($1.47M), profit margin (11.6%), year-over-year growth, sales by region and category |
| **Sales Performance** | Orders, average order value ($491), top sub-categories and products, average discount by month |
| **Customer Analysis** | Customers, revenue per customer, orders per customer, customer growth, top customers, profit by segment |
| **Operations & Shipping** | Average shipping days (4), on-time rate, shipping cost per order by market, processing time by ship mode and priority |

**Filters on every page:** year, market, segment, category, ship mode.

![Sales Performance](images/sales.png)

![Customer Analysis](images/customers.png)

![Operations & Shipping](images/shipping.png)

## Key Findings
| Finding | Number |
|---|---|
| Discounts above 20% lose money on every sale | margin **-17%** at 21–40% discount, **-74%** above 40% (vs. +25% with no discount) |
| Tables is the only sub-category that loses money overall | **-$64K** profit |
| Asia Pacific sells the most but Europe is the most profitable | margin **10.0%** vs. **13.7%** |
| Sales grow every year | about **+26%** a year (2014 → 2015) |
| The last months of the year are the busiest | November and December are the top sales months |
| Order priority works as intended | Critical orders ship in about 2 days, Low in about 6.5 |

**What a manager could do:** cap discounts at 20%, review pricing or suppliers for Tables, and plan stock and staff for Q4.

## DAX Measures (examples)
Total Sales, Total Profit, Profit Margin %, YoY Growth %, Average Order Value, Revenue per Customer, Orders per Customer, Customer Growth %, Average Shipping Days, On-time Rate.

**Two details that keep the numbers honest:**
- **Year-over-year with no year selected.** `SAMEPERIODLASTYEAR` compares the whole 2012–2015 range with itself shifted one year back, which inflates growth when the year filter is on "All". The last-year measures find the latest year in the current filter and compare it with the year before, so the cards show the real 2014 → 2015 numbers: sales growth **26.25%**, customer growth **24.72%** (6,113 → 7,624 customers).
- **Sales by ship date.** The model has an active relationship on Order Date and an inactive one on Ship Date. A measure turns on the Ship Date relationship with `USERELATIONSHIP`, so the report can show what was shipped in a period, not only what was ordered.

## Files
- `Global Store.pbix`: the Power BI report
- `images/`: screenshots of the 4 pages
- `global_superstore.xlsx`: the source data

## Tools
Power BI · Power Query · DAX

> Training project from a Power BI course at London Innovation Academy, built on the public Global Superstore dataset.

---
**Ammar Yasser**, Data Analyst · Excel & Power BI
