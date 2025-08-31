# Sales Dashboard – Hyper Store
## Project Description

This project delivers an interactive Power BI sales dashboard built from the Hyper Store dataset.
It provides a comprehensive, actionable view of commercial performance to support decision-making.

Highlights displayed:

**KPIs**: total revenue, net profit, units sold, total cost

**Products**: Top 5 best-selling and Top 5 worst-performing products

- **Revenue by customer segment**: Consumer, Corporate, Home Office
- **Revenue by category**: Office Supplies, Furniture, Technology

**Monthly trends**: revenue, profit, and units sold

**Interactive filters**: by region and year for dynamic analysis

# How It Works

**KPI cards** show total revenue, net profit, units sold, and total cost.

**Product bars** list the Top 5 best and worst performers.

**Structure of revenue**:

- **by segment**: Consumer, Corporate, Home Office

- **by category**: Office Supplies, Furniture, Technology

**Time-series visuals** display monthly trends for revenue, profit, and units sold.

**Slicers** for **region** and **year** enable cross-filtering across all visuals (multi-select with Ctrl).

# Data Cleaning / Preparation (Power Query)

- **Dates** (Shipping Date, Delivery Date): Change Type → Using Locale

  - US format **MM/DD/YYYY** → **English (United States)**

- **Numeric fields** to Decimal Number / Whole Number

  - decimals use a dot (.); choose Decimal Number (or replace .→, depending on locale)

  - affected fields: Unit Price, Unit Cost, Units Sold, Net Cost, Revenue, Net Profit

- **Split** SegmentCategory by ; into Segment and Category

- **Cleanup**: remove technical index columns and empty rows if any

# Dataset Used

- **Main file**: HyperStoreDataSet.csv

- **Size**: ~ 1,013 rows, 13 columns

### Fields:

Product Id — product identifier

Product Name — product label

SegmentCategory — split into Segment (Consumer/Corporate/Home Office) and Category (Office Supplies/Furniture/Technology)

Sub-Category — subcategory

Region Country — region/country (e.g., North America, South America)

Shipping Date, Delivery Date — shipment/delivery dates (US format)

Unit Price, Unit Cost — unit price / unit cost

Units Sold — quantity sold

Net Cost — total cost

Revenue — sales revenue

Net Profit — net profit
