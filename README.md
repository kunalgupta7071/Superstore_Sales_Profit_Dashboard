# Superstore Sales & Profit Dashboard (Excel)

An interactive Excel dashboard built on the Sample Superstore dataset. The project covers the full workflow: cleaning the raw data, creating helper columns, building pivot tables, and presenting the results in a dashboard with slicers.

![Dashboard Preview](images/Dashboard1.png)

## Project Overview

The goal is to understand where the business makes money, where it loses it, and how discounting affects profit. The dashboard lets users filter everything by **Year, Month, Category and Region**.

## Dataset

- **Source:** Sample Superstore (Orders sheet)
- **Size:** 9,994 rows, 21 columns
- **Period:** 2014 to 2017
- **Key fields:** Order Date, Ship Date, Segment, Region, State, Category, Sub-Category, Sales, Quantity, Discount, Profit

## Data Cleaning

| Issue found | Fix |
|---|---|
| Order Date and Ship Date were a mix of real dates and text | Converted text to proper dates using Text to Columns |
| Text dates had day and month swapped (1,708 rows showed Ship Date before Order Date) | Corrected and validated that Shipping Days is between 0 and 7 |
| Postal codes lost leading zeros (449 rows had 4 digits) | Converted to text and padded to 5 digits with `TEXT(x,"00000")` |
| 32 Product IDs had more than one Product Name | Standardized to one name per Product ID |
| Nulls and duplicate rows | Checked, none found |

Negative profit rows (1,871) are real losses and were kept.

## Helper Columns

Order Year, Month No, Month, Quarter, Shipping Days, Profit Margin %, Profit/Loss flag, Discount Band, New Order (unique order count).

## Dashboard Features

- **KPI cards:** Total Sales, Total Profit, Profit Margin %, Total Orders
- **Monthly Sales Trend** (line chart, year-wise)
- **Top 5 States by Profit**
- **Profit by Sub-Category** (losses highlighted in red)
- **Category-wise Sales**
- **Region-wise Sales**
- **Slicers:** Year, Month, Category, Region, connected to the pivots

## Key Insights

| Metric | Value |
|---|---|
| Total Sales | $2,297,201 |
| Total Profit | $286,397 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Customers | 793 |

- **Discounting hurts profit.** Orders with no discount earned about $321K profit and 1-20% discount about $101K, while the 21-40% band lost about $36K and discounts above 40% lost about $100K.
- **Furniture is the weak category.** Its margin is only 2.49%, compared with 17.04% for Office Supplies and 17.40% for Technology.
- **Loss-making sub-categories:** Tables (about -$17.7K), Bookcases (about -$3.5K) and Supplies (about -$1.2K). Copiers is the most profitable at about $55.6K.
- **Regions:** West leads in both sales ($725K) and profit ($108K). Central has the lowest profit ($40K).
- **Top states by profit:** California ($76K) and New York ($74K).
- **Seasonality:** Sales peak every November and December. The highest month is November 2017 at about $118K.

## Recommendations

1. Cap discounts at around 20%, since profit turns negative beyond that.
2. Review pricing and costs for Tables, Bookcases and Supplies.
3. Improve Furniture margins through supplier negotiation or pricing changes.
4. Plan inventory and marketing around the November-December peak.

## Tools Used

Microsoft Excel: Text to Columns, formulas, Tables, Pivot Tables, Pivot Charts, Slicers.

## Repository Structure

```
├── Superstore_Dashboard.xlsx   # Final workbook (Clean Data, Pivot Tables, Dashboard)
├── Sample - Superstore.xlsx    # Original raw dataset
├── images/
│   └── dashboard.png           # Dashboard screenshot
└── README.md
```

## How to Use

1. Download `Superstore_Dashboard.xlsx`.
2. Open the **Dashboard** sheet.
3. Use the slicers to filter by Year, Month, Category and Region.

## Author

**Kunal Modanwal**
GitHub: [@kunalgupta7071](https://github.com/kunalgupta7071)
