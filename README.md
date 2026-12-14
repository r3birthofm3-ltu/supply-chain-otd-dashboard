## Supply Chain On-Time Delivery (OTD) Dashboard

A Power BI dashboard analysing on-time delivery performance across markets, shipping modes and product categories.

### Business question
- Which factors drive late deliveries, and where should an operations team focus to improve OTD?

### Dataset
- DataCo Smart Supply Chain dataset (Kaggle): ~180K order lines, [~65K] distinct orders, 2015 to early 2018
- Orders flagged "Shipping canceled" are excluded from OTD calculations

### OTD definition
- An order is **on time** when actual shipping days ≤ scheduled shipping days
- **OTD %** = on-time orders ÷ delivered (non-canceled) orders, counted at distinct-order level, not order-line level
- Cross-checked against the dataset's own `Delivery Status` field: 0 mismatches across all non-canceled order lines.

### Data model
- Star schema: `Fact_Orders` with dimensions for Date, Customer, Product, Geography and Shipping Mode
- Custom `Dim_Date` calendar table (DAX) marked as the date table
- Measures kept in a dedicated `_Measures` table: OTD %, Late Orders, Avg Delay Days, Revenue at Risk, YoY change and a rolling 3-month trend
- Sensitive columns (customer email, password, street) removed during cleaning

### Key findings
- Overall OTD is 43%, well below a typical service-level target of 75%
- **Shipping mode is the main driver**: Second Class delivers on time only 19% of the time, Same Day 48%, Standard Class 59% and First Class 0%
- **Market has little effect**: all five markets sit within a few points of the overall rate
- **Product category has little effect**: the ten largest categories range from roughly 35% to 52%
- Faster-promised modes perform worst, which suggests the issue is unrealistic delivery promises as much as carrier performance
- Standard Class should land near 80%, and Second Class near 40%. That makes Second Class the clear problem, and the worst offenders table will reflect it

### Dashboard pages
- **Executive overview:** KPI cards, OTD trend with rolling 3-month average and target line, slicers for year, market and shipping mode
- **Root cause:** OTD by shipping mode, market and category, a region × shipping mode heatmap and a decomposition tree
- **Delay analysis:** how late the late orders are, and whether the delivery promise itself is the problem
  - KPI cards: late orders beyond an adjustable grace period (default 1 day), OTD % with grace, and average delay days for late orders
  - Delay distribution: orders grouped as early, on time, 1 day late, 2 days late and 3+ days late
  - Promise vs reality: average scheduled vs actual shipping days and OTD % by shipping mode
  - Worst offenders: shipping mode × region combinations ranked by OTD % with grace (minimum 100 delivered orders), with revenue at risk beyond the grace period.
- **Customer and revenue impact:** revenue at risk from late deliveries (strict definition) by customer segment, market, shipping mode and country, with a monthly trend

### Tools and skills demonstrated
- Power BI Desktop, Power Query (M), DAX, star-schema modelling
- Git and GitHub: feature branch per page, pull requests, Power BI Project (`.pbip`) format for readable diffs

### How to open the project
- Download the CSV from Kaggle and place it in `data/raw/` (not included in the repo)
- Open `otd_dash.pbip` in Power BI Desktop (enable the Power BI Project preview feature under Options if needed)
- Update the data source path in Power Query if prompted

### Data caveat
- The dataset appears to be synthetic, so findings illustrate the analysis approach rather than a real company's performance

## Dashboard walkthrough

### 1. Executive overview
![Executive overview](docs/screenshots/Page-1-exec.png)
Overall OTD is 43%. KPI cards, a monthly trend with a rolling 3-month line and a target line, and slicers for year, market and shipping mode.

### 2. Root cause
![Root cause](docs/screenshots/Page-2-root-cause.png)
Shipping mode is the main driver of lateness. Market and category barely move OTD.

### 3. Delay analysis
![Delay analysis](docs/screenshots/Page-3-delay-analysis.png)
Standard and Second Class take about the same time (about 4 days), but Second Class is promised 2 days, so its OTD is 19% vs 59%.

### 4. Customer and revenue impact
![Customer impact](docs/screenshots/Page-4-customer-impact.png)
Share of revenue on late orders, by segment, market, shipping mode and country.
