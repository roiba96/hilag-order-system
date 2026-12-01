# Hanukkah 2026 Sales Dashboard

An Excel dashboard built on the order export from the HILAG system: the bakery's first Hanukkah
season, with data updated to 1 December 2026.

![Dashboard](dashboard.png)

## What it shows

- **KPIs:** total revenue, number of orders, average order value and gross profit
- **Revenue by day:** which days were the busiest
- **Units and profit by flavor**
- **Delivery vs. pickup:** each one's share of revenue
- **Box size and mix:** boxes of 4 or 6, chosen flavor by flavor or "one of each"

## How it was built

1. **Power Query** loads the CSV export from the system and cleans it: it removes customer names,
   phone numbers and addresses, keeps only the city, and fixes types and dates.
2. It then splits each order's box text (for example `מארז 4 · ריבה קלאסית ×2, קינדר ×1, הרשיז ×1`)
   into one row per box, and then one row per flavor with its quantity.
3. A price and unit cost per flavor are joined in, to calculate revenue and gross profit per row.
4. **PivotTables** and **SUMIFS/COUNTIFS** formulas calculate the KPIs and feed the charts.
5. A **reconciliation check** makes sure the flavor-level revenue adds up exactly to the box revenue
   in the system's order totals (the difference must be 0).

Cancelled orders are left out of every KPI. Total revenue includes delivery fees; gross profit is
calculated on the boxes only.

## Files

| File | What it is |
|---|---|
| `hilag_dashboard.xlsx` | The workbook: dashboard, queries, PivotTables and calculations |
| `dashboard.png` | A screenshot of the dashboard |

## Privacy

The workbook holds no customer names, phone numbers or addresses. Power Query removes them before
anything is loaded. For this public copy, the pickup town was replaced with a demo name and house
numbers were removed from two city values. The raw export (`orders.csv`) is not included, so
refreshing the queries will not work.
