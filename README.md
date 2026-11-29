# Retail-Customer-Data-What-the-Numbers-Really-Tell-Us
Global Retail Customer Analytics & Revenue Audit
Checking, cleaning and understanding 811,893 retail sales records from 41 countries (December 2009 to December 2011).
Tools: Excel, Power BI, Power Query, DAX, Python (Pandas, NumPy), Git and GitHub

A company kept its sales numbers in one big Excel file. The summary page in that file looked official, but many of its numbers were typed in by hand and did not match the real data.

This project checks every important number again from the raw sales records. It then fixes the mistakes, rebuilds the numbers correctly, and turns the results into a Power BI dashboard and clear business advice.

In short: we did not trust the old summary. I re-counted everything.

Duplicate rows removed ($357,743 inflated)	5,864

Key results at a glance : $16,046,355

Real net revenue (after cleaning) : $920,835

Lost to cancellations and returns	:26,294

Active buyers placing 36,463 orders

##  Tools Used and Why

| Job | Tool | What it did here |
|-----|------|------------------|
| **Look inside the file** | Microsoft Excel | Inspected the 3 tabs, found hard-typed numbers, and double-checked totals. |
| **Clean the data** | Power Query (M) | Loaded all rows safely, removed 26,294 duplicates, and rebuilt the Season column from the invoice date. |
| **Build the dashboard** | Power BI Desktop | Charts for monthly sales, cancellations, busy weekdays, country returns and top products. |
| **Calculate KPIs** | DAX | Live formulas for net revenue, cancellations, orders, buyers and average order value. |
| **Check large files** | Python (Pandas, NumPy) | Quickly audited the 65 MB workbook and exported a clean CSV. |
| **Share the work** | Git and GitHub | Version control and this README. |


##  What Was Wrong with the Original File?

The old KPI tab had no live formulas, a broken Season column (18,322 errors), and mixed currency labels. Here is how the main numbers changed after the audit:

| Measure | Old number | Correct number | Why it changed |
|---------|-----------|----------------|----------------|
| **Gross sales** | $17,324,932 | $16,956,901 | 26,294 duplicate rows were counted twice. |
| **Cancellation loss** | -$483,656 | -$920,835 | The old figure was almost half of the real loss. |
| **Net revenue** | $15,593,250 | $16,046,355 | Hard-typed value replaced by a calculation on clean data. |
| **Orders** | 44,278 | 36,463 | 7,815 cancelled invoices are no longer counted as orders. |
| **Active customers** | 5,925 | 5,864 | 61 customers had only cancelled orders. |
| **Average order value** | $352.17 | $440.07 | Cancelled invoices removed from the count. |
| **Return rate** | 2.28% | 5.3% | Now measured in dollars, not in row counts. |
| **Product descriptions** | 4,645 codes | 5,297 names | Same product written in different ways (652 extra names). |


##  Top 5 Findings

### 1: Autumn is the real peak
The old file said Spring was the best season. The real dates show September to November is the busiest time in both years. November made about $1.13 million each year, which is 2.7 times more than April 2011 ($426,048).

> **Note:** December 2011 has only 4 days of data, so leave it out of full-month trend charts.

### Finding 2: Too much depends on the UK
The UK brings in **82.8%** of sales ($14.3 million). Nearby countries such as the Netherlands (0.9% returns), Ireland and France (2.8% each) are safe, strong markets. Far-away countries have very high returns:

| Country | Return rate |
|---------|-------------|
| USA | 22.9% |
| Czech Republic | 16.7% |
| Korea | 15.9% |
| Japan | 15.5% |

### 3: Cancellations and duplicates hid the truth
- Cancellations cost **$920,835**, which is 5.3% of gross sales.
- Duplicate rows inflated sales by **$357,743**.
- January 2011 had a huge cancellation spike of **-$94,371**, mostly fragile items. The Medium Ceramic Top Storage Jar had **95.8%** of its sales returned.
- Postage, manual entries and discounts were mixed in with real products. Postage even looked like the #4 product.

### 4: This is a wholesale (B2B) business
Orders peak mid-week: Thursday is the biggest day ($3.35 million, 21.5% of sales). Saturday is almost empty ($9,803). The top customers place hundreds of orders, like shop owners restocking. Customer 14911 (Ireland) placed **503 orders**.

### 5: Finding for data storing - Best-selling is not equal to biggest earner when the data is improper 
World War 2 Gliders sold the most units (108,100) but earned only $23,253. The Regency Cakestand 3 Tier earned the most ($223,946) from just 24,569 units. Also, one product, Pack of 72 Cake Cases, was split into two names because of a single space, hiding **91,077** total units sold.

## Recommended Business Actions

| Problem | Recommended action |
|---------|--------------------|
| **Autumn rush** | Order stock for the top 50 products by August 1. Book extra warehouse space for September to November. |
| **UK dependence and high returns abroad** | Focus growth on the Netherlands, Ireland and France. Investigate shipping damage to the USA, Japan, Korea and Czech Republic. Use better packaging and minimum order sizes. |
| **Cancellations and duplicates** | Confirm big orders by phone or email, especially for fragile goods. Use unique invoice-line IDs. Keep postage and fees in a separate table. |
| **Weekly pattern** | Send marketing Monday to Wednesday. Create a VIP program for top buyers. Move Saturday staff to Tuesday to Thursday. |
| **Messy product names** | Give each product code one standard name. Protect stock of high-earning products first. |
<img width="1205" height="677" alt="image" src="https://github.com/user-attachments/assets/934eae9a-bce5-48d8-a697-ef14c561b559" />



## Business Context & Dataset Origin

This project analyzes historical transaction logs from **Rex International Ltd**, a UK-based giftware wholesaler and online retailer headquartered in West London (known online as **Dotcomgiftshop** from 2005 to 2018 and rebranded as **Rex London** in 2018). Founded in 1981, the company supplies design-led gifts and homeware primarily to independent retail stores across the UK and internationally.

Understanding this **B2B wholesale model** is essential to interpreting the data accurately
> **Data Source & Disclaimer:** Built on a modified version of the public **Online Retail II** dataset from the [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/502/online+retail+ii) (Chen, D., 2012; Dec 2009 – Dec 2011). This is an independent analytics portfolio project and is not affiliated with or endorsed by Rex London.
