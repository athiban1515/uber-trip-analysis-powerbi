# Flipkart Big Billion Days – Festive Season Sale Dashboard (Excel)

An interactive Excel dashboard that turns 10,000 transaction rows from a (synthetic) Flipkart Big Billion Days sale into KPI cards, nine charts and State/Zone slicers. Built with Excel Tables, calculated columns, PivotTables, PivotCharts and slicers – no add-ins.

> **Data note:** The dataset is synthetic (`Data_Source = "Synthetic Demo Data"`). Numbers illustrate the analysis; they are not real Flipkart figures.

![Dashboard preview](images/dashboard.png)
<!-- Add a screenshot of the Dashboard sheet at images/dashboard.png -->

## Contents

- [Business questions](#business-questions)
- [Dataset](#dataset)
- [Workbook structure](#workbook-structure)
- [Calculated columns](#calculated-columns)
- [Dashboard components](#dashboard-components)
- [Key results](#key-results)
- [How to use](#how-to-use)
- [Data quality checks](#data-quality-checks)
- [Known limitations and next steps](#known-limitations-and-next-steps)
- [Tools and skills](#tools-and-skills)
- [Credits](#credits)

## Business questions

1. How much GMV did the sale generate, and how much did customers save?
2. How did sales move day by day across the 10-day sale?
3. Which categories, products, cities, zones and merchants drive revenue?
4. How do customers pay, and how reliable are payments?
5. How much of the business comes from Plus/VIP members, and what is the return rate?

## Dataset

| Item | Detail |
|---|---|
| Rows | 10,000 transactions (one row per transaction line) |
| Columns | 98 (90 raw + 8 calculated) |
| Period | 23 Sep 2026 – 2 Oct 2026 (10 days) |
| Campaign | Flipkart Big Billion Days |
| Currency | INR |
| Grain | Transaction (5,899 orders, 5,118 unique customers) |
| Excel Table name | `tblSales` |

Column groups: transaction and order details, customer attributes (tier, age group, gender), product (category, brand), merchant, geography (zone, state, city, city tier), payment (mode, bank, status), discounts (product, coupon, bank, SuperCoins), delivery and returns, and time attributes.

## Workbook structure

| Sheet | Purpose |
|---|---|
| `Master_Data` | Source data as an Excel Table (`tblSales`) plus the 8 calculated columns |
| `Pivot` | 11 PivotTables, one per KPI/chart, all from the same pivot cache |
| `Dashboard` | KPI cards, 9 charts and 2 slicers on a gridline-free canvas |

## Calculated columns

Added to the right of the raw data using structured references:

| Column | Formula | Why |
|---|---|---|
| `Gorss_item_value` | `=[@Quantity]*[@Unit_List_Price]` | Value before any discount |
| `Total_Discount` | `=SUM([@Product_Discount_Amount],[@Coupon_Discount_Amount],[@Bank_Discount_Amount],[@SuperCoins_Value])` | All savings per transaction |
| `Net_sales_Amount` | `=[@Gorss_item_value]-[@Total_Discount]` | Sales after discounts |
| `GMV` | `=[@Quantity]*[@Unit_Selling_Price]` | Merchandise value at selling price |
| `Festival_Savings` | `=IF([@Is_Sale_Period]=1,[@Total_Discount])` | Savings during the sale window |
| `Transaction_Count` | `=1` | Countable unit for pivots |
| `Plus_VIP_Flag` | `=IF(OR([@Customer_Tier]="Plus Member",[@Customer_Tier]="VIP Member"),1,0)` | Premium-member indicator |
| `month number` | `=MONTH([@Transaction_Date])` | Chronological month sorting |

## Dashboard components

**KPI cards** (text boxes linked to `Pivot!B11:B15`, so they react to slicers): Total GMV, Festival Savings, Plus/VIP, Total Customers, Return.

**Charts** (all PivotCharts):

| # | Chart | Type | Measure |
|---|---|---|---|
| 1 | Daily Revenue Trend | Line | Net sales by order date |
| 2 | Category Wise Sales | 100% stacked column | Net sales by category × customer tier |
| 3 | Transactions by Payment | Bar | Successful transactions by payment mode |
| 4 | Top 5 Transaction Banks | Bar | Transaction count by bank |
| 5 | Top 5 Merchants by Amount | Column | Merchant transaction amount |
| 6 | Cashback by Region | Pie | GMV by zone |
| 7 | Top 5 Cities by GMV | Stacked bar | GMV, Top 5 value filter |
| 8 | Customer Segmentation Share | Doughnut | GMV by customer gender |
| 9 | Top 5 Products by Sales | Area | GMV, Top 5 value filter |

**Slicers:** `State` and `Zone`, both connected to all 11 PivotTables.

## Key results

Full sale period, no slicer filters applied:

| Metric | Value |
|---|---|
| Total GMV | ₹225.2M |
| Net sales (after discounts) | ₹218.5M |
| Festival savings (total discounts) | ₹41.2M |
| Plus/VIP transactions | 4,123 (41.2% of rows) |
| Returned transactions | 280 (2.8%) |
| Successful payments | 9,137 of 10,000 (91.4%) |

Highlights:

- **Smartphones are the engine**: about ₹126M of ₹225M GMV (56%).
- **South is the largest zone** at ₹61.3M (27% of GMV), followed by West (₹43.4M) and North (₹39.8M).
- **Top cities by GMV**: Indore (₹16.7M), Mumbai (₹15.6M), Raipur (₹15.1M), Ahmedabad (₹14.0M), Panaji (₹13.8M).
- **Flipkart itself is the largest merchant** (about half of GMV).
- **UPI is the most used payment mode** (4,216 transactions), ahead of Cash on Delivery (2,138).
- **Daily net sales were stable**, between ₹20.2M and ₹23.4M, with the peak on 29 Sep.
- **Regular customers contribute about 58%** of net sales; Plus and VIP members the rest.

## How to use

1. Open `Flipkart_Festive_Season_Sale_Dashboard.xlsx` in desktop Excel (slicers and PivotCharts need Excel 2013 or later; Excel for the web has limited support).
2. Go to the `Dashboard` sheet.
3. Click `Zone` or `State` in the slicers (Ctrl+click for multiple). All KPIs and charts update.
4. To refresh after changing data: **Data → Refresh All**.

## Data quality checks

- Pivot grand totals tie to the source: GMV `225,228,363` and 10,000 rows in both the KPI pivot and the state pivot.
- `Transaction_ID` has no duplicates.
- Missing values appear only where expected (`Return_Date` blank for non-returns, `Actual_Delivery_Date` blank for undelivered or cancelled, `Membership_Start_Date` blank for regular customers).
- Each city maps to one state.

## Known limitations and next steps

Things I would fix in a next version:

- **Total Customers shows 10,000, which is the transaction count.** There are 5,118 unique customers. Fix: Distinct Count via the Data Model, or a unique-customer helper column.
- **"Plus/VIP Share" and "Return" show counts (4,123 and 280)**, not percentages (41.2% and 2.8%). Fix: divide by the transaction count.
- **`Is_Sale_Period` is 1 for every row**, so `Festival_Savings` equals `Total_Discount` and the sale-period filter has no effect. A pre-sale baseline in the data would make the comparison meaningful.
- **"Cashback by Region" plots GMV by zone**, not cashback. Rename the chart or switch the measure to `Bank_Discount_Amount` + `SuperCoins_Value`.
- **"Top 5 Transaction Banks" includes "Not Applicable" and "Other"** (COD and non-card payments). Exclude them to rank real banks.
- `Festival_Savings` has no `else` branch, so non-sale rows return `FALSE` instead of 0. Harmless here, but `IF(...,...,0)` is safer.
- Header typo: `Gorss_item_value` should be `Gross_item_value`.
- Net sales (list price − discounts, ₹218.5M) and GMV (selling price × quantity, ₹225.2M) differ by design. Document which one each chart uses.
- Synthetic data quirks: a city can appear with several city tiers and pincodes.
- VBA macros (refresh button, full-screen toggle) are not in this `.xlsx`. Add them by saving as `.xlsm`.
- Add a Power Query step for repeatable cleaning, and a pre-sale vs sale comparison.

## Tools and skills

Excel Tables and structured references · calculated columns (`IF`, `OR`, `SUM`, `MONTH`) · PivotTables and PivotCharts · Top-N value filters · slicers connected to multiple pivots · linked KPI cards · dashboard layout and design · data validation and reconciliation.
