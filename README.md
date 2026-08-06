# Excel & Power BI Dashboard Projects

A portfolio of five end-to-end data analysis projects covering the full workflow: raw data ingestion, cleaning and transformation, exploratory analysis, and interactive dashboard delivery. Each project is self-contained in its own folder with source data, working files, and a detailed write-up.

## Tech Stack

| Tool | Used For |
|---|---|
| **Power BI** | Interactive dashboards, DAX measures, slicers and drill-through |
| **SQL** | Joining, merging and aggregating multi-year transactional tables |
| **Excel** | Data cleaning, Power Query, pivot tables, nested formulas, dashboard assembly |

## Repository Structure

```
.
├── Bike Data Analysis (SQl+Powerbi)/     SQL + Power BI — two-year profitability analysis
├── Excel Data Cleaning and Interactive Dashboard Creation/
│                                          Excel — cleaning workflow and slicer dashboard
├── KPMG Data Analysis using Excel/        Excel — six-task customer analytics engagement
├── Spotify Analysis/                      Power BI — streaming performance dashboard
└── Store Data Analysis/                   Excel — annual sales report
```

---

## 1. Bike Data Analysis — SQL + Power BI

**Objective:** Analyse two years of bike-share sales and profitability data to identify demand patterns and recommend a pricing strategy.

**Data:** `bike_share_yr_0.csv` and `bike_share_yr_1.csv` (hourly ridership by season, weekday, hour and rider type) joined to `cost_table.csv` (per-year price and COGS).

**Approach:**
- Combined both years with `UNION ALL` in a CTE, then `LEFT JOIN`ed the cost table on year.
- Derived `revenue = riders × price` and `profit = revenue − COGS` in SQL rather than in the BI layer, keeping the model thin.
- Exported the result set (`Cleaned_data.csv`) into Power BI and built a dashboard with KPI cards, a revenue/profit combo chart, a seasonal bar chart, a casual-vs-registered donut, and an hour × weekday profitability heatmap.

**Key findings:**
- Revenue concentrates between **10:00 AM and 3:00 PM**, with Wednesday and Friday the strongest days.
- **Season 2** is the highest-earning season, followed by Season 1.
- **Registered riders drive 81.17%** of revenue; casual riders account for 18.83%.
- Totals across the two years: ~3 million riders and ~$15 million revenue.

**Recommendations:** a conservative 10–15% price increase ($4.99 → $5.49–$5.74) to test elasticity, segmented pricing for casual vs. registered riders, and resource planning weighted toward peak hours.

**Files:** `SQL Query.sql` · `Bike Data Analysis.pbix` · `Dashboard.png` · source and cleaned CSVs

---

## 2. Excel Data Cleaning and Interactive Dashboard Creation

**Objective:** Demonstrate a complete Excel-only workflow turning a raw customer dataset into an interactive dashboard.

**Data:** `Bike_buyers_dataset.xlsx` — customer demographic and transactional records.

**Approach:**
- Preserved raw data on a separate sheet, then removed duplicates, standardised numeric formats, and expanded coded values (e.g. `M` → `Married`).
- Built age brackets with nested `IF` statements for cleaner segmentation than raw age allows.
- Summarised with pivot tables, then charted: average income by gender and purchase status (bar), bike purchases by age group (line), and commute distance distribution (pie).
- Assembled the visuals into a single dashboard sheet wired to slicers for live filtering.

**Workbook structure:** `Raw_Data_Sheet` (untouched source) → `Pivot_Tables_Sheet` (aggregations) → `Dashboard_Sheet` (visuals + slicers).

---

## 3. KPMG Data Analysis using Excel

**Objective:** A six-task customer analytics engagement covering data quality, segmentation, transaction behaviour, and customer lifetime value.

**Data:** Four datasets — customer addresses and property valuations, customer demographics, transactions, and a prospective new-customer list.

**Tasks:**

1. **Data Cleaning** — corrected state name formats, standardised gender values, enforced consistent date formats, removed duplicates and incomplete records across all four datasets.
2. **Customer Segmentation** — segmented by wealth tier (count and average tenure), gender (count and average bike-related purchases), and job industry (including wealth distribution within each industry).
3. **Transaction Analysis** — monthly sales trend with seasonal spikes, product performance by brand and product line, top 10 customers by transaction value, and average purchases per customer.
4. **New Customer Insights** — distribution by wealth segment and job industry, geographic spread by state, correlation of property valuation against wealth segment, and estimated revenue potential.
5. **Customer Lifetime Value** — `CLV = (Average Purchase Value × Purchase Frequency) × Customer Lifespan`, segmented by wealth tier and cross-analysed against demographics.
6. **Executive Summary** — a PDF report consolidating insights and recommendations on marketing strategy, expansion, and product focus.

**Files:** `KPMG Project Dataset.xlsx` (source) · `Task 1`–`Task 5` workbooks · `Task 6.pdf` (report)

---

## 4. Spotify Analysis — Power BI

**Objective:** Visualise 2023 streaming data to surface top performers, release patterns, and track characteristics.

**Data:** `spotify-2023.csv` — track name, artist(s), stream count, release date components, and an energy percentage per track.

**Dashboard contents:**
- **KPI cards:** most-streamed track, top artist, average yearly streams, and average energy percentage.
- **Visuals:** top-10-artists pie, streams by track bar chart, and a line chart of track releases over time.
- **Interactivity:** slicers filtering by year, artist, and track.

**Key insights:**
- The top 10 artists account for a disproportionate share of total streams — popularity is heavily concentrated.
- The single most-streamed track outperforms the yearly average by a wide margin, showing how much standout hits drive aggregate engagement.
- Average yearly streams grow consistently year over year, tracking broader streaming adoption.
- Releases cluster into distinct peak periods rather than spreading evenly.
- Higher-energy tracks skew toward greater popularity.

**Files:** `Spotify_Dashboard.pbix` · `spotify-2023.csv` · `Dashboard.png`

---

## 5. Store Data Analysis — Sales Annual Report

**Objective:** Produce an annual sales report covering trends, customer demographics, and regional and channel performance.

**Data:** `Store Data Analysis.xlsx` — store sales transactions.

**Cleaning and processing:**
- Handled null values and standardised gender (`m` → `Men`, `w` → `Women`).
- Converted spelled-out quantities to numerics (`one` → `1`, `two` → `2`).
- Derived an age group column: `=IF(F2>=50, "Senior", IF(F2>=30, "Adult", "Teenager"))`.
- Extracted a month column for time-series aggregation: `=TEXT(G2, "mmm")`.

**Key insights:**
- **March** recorded the highest sales, indicating clear seasonal demand.
- **Women** are the dominant customer segment, with **adult women** the single largest group.
- Delivery success rates are high, suggesting efficient fulfilment.
- The **top 5 states** contribute the bulk of sales, marking them as priority markets.
- Amazon stands out as a significant sales channel, pointing to e-commerce as a growth lever.

**Files:** `Store Data Analysis.xlsx` · `Report.png`

---

## Skills Demonstrated

- **Data cleaning at scale** — deduplication, format standardisation, handling coded and inconsistent categorical values across multi-table datasets.
- **SQL** — CTEs, `UNION ALL`, `LEFT JOIN`, and derived metric calculation pushed into the query layer.
- **Dimensional thinking** — deriving age brackets, wealth tiers, and time dimensions to make raw records analysable.
- **Power BI** — data modelling, DAX measures, and interactive report design with slicers and cross-filtering.
- **Excel** — Power Query, pivot tables, nested conditional logic, and dashboard assembly with slicers.
- **Analytical communication** — translating findings into pricing, marketing, and expansion recommendations.
