# Baraka Manufacturing: Financial Performance Dashboard (Power BI)
 
An interactive Power BI report that shows a CFO where a Kenyan manufacturer makes and loses profit across segments, markets, products, discount bands and months, compared with last year and with the sales plan.
 
> **Note:** Baraka Manufacturing is fictional. The data is synthetic, generated to follow the layout of Microsoft's Financial Sample workbook, re-set in Kenya. All money is in Kenyan shillings (KES).


## Business problem
 
Each month the CFO receives a spreadsheet of sales and profit that takes days to compile and cannot be filtered. Finance cannot quickly say:
 
- which segments, products and markets drive profit,
- how much revenue is given away in discounts,
- whether the business is ahead of last year and of plan.
 
Next year's budget depends on a reliable, self-service view of performance.
 
**Role:** Financial Analyst, FP&A team.

## Data
 
Four CSV files from the finance system (January 2023 to December 2025):
 
| File | Rows | Description |
|---|---|---|
| `baraka-sales.csv` | 6,264 | Fact table. One row = one product sold to one segment in one market in one month at one discount band |
| `baraka-products.csv` | 6 | Product, category, pack size, standard cost, list price, launch year |
| `baraka-markets.csv` | 7 | Market city, country, region, Domestic or Export |
| `baraka-targets.csv` | 180 | Monthly sales plan by segment (5 segments × 36 months) |
 
**Validation (done in Power Query and cross-checked in Python):**
- Row counts match: 6,264 and 180.
- On every row: units × price = gross sales, gross sales − discounts = sales, sales − COGS = profit.
- No nulls and no duplicate keys.
- Data types set: `month` as date, money and units as whole numbers, names as text.

  ## Data model
 
A star schema with two shared dimension tables created in the model.
 
```
            Date (DAX CALENDAR 2023-2025)
              |                      |
              v 1:*                  v 1:*
       baraka_targets  <--1:*-- Segment --1:*--> baraka_sales <--*:1-- baraka_products
                                                       ^
                                                       | *:1
                                                 baraka_markets
```
 
- `Date` is built in DAX and marked as the date table.
- `Segment` has one row per customer segment (`DISTINCT(baraka_sales[segment])`).
- Every relationship is one-to-many, single direction, from the dimension to the fact table.
- **Why shared dimensions:** targets are planned by segment and month, while sales are recorded at a finer level (segment, month, market, product, band). Neither table has unique values for these keys, so they cannot be related directly. The shared `Date` and `Segment` tables let one slicer filter both facts.
- **Hidden from report view:** `month` and `segment` in both fact tables (so users filter from the dimensions), `sale_id`, `sale_price_kes` (per-unit, not additive), and the raw money columns once their measures exist.

## Measure library (DAX)
 
Measure and column names follow the Power BI file (`total_slaes`, `total_profit`, `total_cogs`, `total_units`, `profit_magirn`, `sales_last_year`, `Variance to Target`, `Variance to Target %`, `Sales Share %`).
 
### Date and helper columns
```dax
Date =
ADDCOLUMNS(
    CALENDAR(DATE(2023,1,1), DATE(2025,12,31)),
    "year", YEAR([Date]),
    "month_no", MONTH([Date]),
    "month", FORMAT([Date], "mmm"),
    "year-month", FORMAT([Date], "yyyy-mm")
)
 
Segment = DISTINCT(baraka_sales[segment])
 
band_order =   -- calculated column on baraka_sales, sorts discount_band None > Low > Medium > High
SWITCH(baraka_sales[discount_band], "None", 1, "Low", 2, "Medium", 3, "High", 4)
```
`month` is sorted by `month_no`, and `discount_band` is sorted by `band_order`.
 
### Core measures
```dax
total_slaes     = SUM(baraka_sales[sales_kes])
gross_sales     = SUM(baraka_sales[gross_sales_kes])
total_discounts = SUM(baraka_sales[discounts_kes])
total_cogs      = SUM(baraka_sales[cogs_kes])
total_profit    = SUM(baraka_sales[profit_kes])
total_units     = SUM(baraka_sales[units_sold])
 
discount_pct  = DIVIDE([total_discounts], [gross_sales])
profit_magirn = DIVIDE([total_profit], [total_slaes])   -- margin on sales after discounts
```
 
### Time intelligence
```dax
sales_last_year  = CALCULATE([total_slaes], SAMEPERIODLASTYEAR('Date'[Date]))
sales_growth_pct = DIVIDE([total_slaes] - [sales_last_year], [sales_last_year])
sales_ytd        = TOTALYTD([total_slaes], 'Date'[Date])
```
 
### Plan comparison
The plan exists only by segment and month, so the target is blanked when a visual is split by anything the plan does not have.
 
```dax
target_sales =
IF(
    ISFILTERED(baraka_markets[market])
        || ISFILTERED(baraka_markets[market_type])
        || ISFILTERED(baraka_products[product])
        || ISFILTERED(baraka_products[category])
        || ISFILTERED(baraka_sales[discount_band]),
    BLANK(),
    SUM(baraka_targets[target_sales_kes])
)
 
Variance to Target   = IF(ISBLANK([target_sales]), BLANK(), [total_slaes] - [target_sales])
Variance to Target % = DIVIDE([Variance to Target], [target_sales])
```
 
### Discount mix
```dax
Sales Share % =
DIVIDE([total_slaes], CALCULATE([total_slaes], ALL(baraka_sales[discount_band])))
```
 
### Conditional formatting
In **Variance to Target % by month**, bars use a **Rules** format on the measure: red if the value is below 0, green if it is 0 or above.


## Report pages
 
 
### Page 1: Dashboard (one-page summary)
Title: *Baraka Financial Performance 2023-2025*. KPI cards (total_slaes, total_profit, total_units, profit_magirn), slicers for Market, Year and Segment, and six charts:
- Total Sales, Sales Last Year and Total Profit by month
- Sales Share pct by Segment and Discount Band
- Variance Target by Month
- Total Sales by Market
- Profit Margin by Market Type
- Total Sales and Sales Last Year by Market
 
![Alt image]([screenshots/page1_dashboard.png](https://github.com/young-odhiambo/Baraka-Financial-Performance-Dashboard/blob/4259117eb98879668ce0dd3ebc0b20c4d1e0c443/screenshots/Screenshot%202026-12-16%20145134.png))
 
### Page 2: KPI cards
total_slaes, total_profit, total_units, total_cogs, profit_magirn, Variance to Target and Variance to Target %.
 
![Alt image]([screenshots/page2_kpi_cards.png](https://github.com/young-odhiambo/Baraka-Financial-Performance-Dashboard/blob/426a86b1e5029fdc264ffd5138d9cdcb84e2f746/screenshots/Screenshot%202026-12-16%20145156.png))
 
### Page 3: Trends and slicers
total_profit by year-month, and total_slaes, sales_last_year and total_profit by month, with slicers for year, segment and market.
 
![Alt image]([screenshots/page3_trends.png](https://github.com/young-odhiambo/Baraka-Financial-Performance-Dashboard/blob/26462837c7029079e13d2f09b05ae8f90b0943ac/screenshots/Screenshot%202026-12-16%20145216.png))
 
### Page 4: Profit drivers
total_profit by segment, profit_magirn by segment, by product and by discount_band (column chart and treemap), and Sales Share % by segment and discount_band.
 
![Alt image]([screenshots/page4_profit_drivers.png](https://github.com/young-odhiambo/Baraka-Financial-Performance-Dashboard/blob/ccdf3e8789cb3aaa358ba7b259168566e067ea0f/screenshots/Screenshot%202026-12-16%20145239.png))
 
### Page 5: Markets and plan
total_slaes by market, total_slaes and profit_magirn by market_type, total_profit by segment, and Variance to Target % by month.
 
![Alt image]([screenshots/page5_markets_and_plan.png](https://github.com/young-odhiambo/Baraka-Financial-Performance-Dashboard/blob/c8f2be08f42407938b2c62695cf838d4bb91b468/screenshots/Screenshot%202026-12-16%20145302.png))
 
## Answers to the project questions


 ## Answers to the project questions
 
### 1. Load the files
- **One row of `baraka_sales`** is one product sold to one segment in one market in one month at one discount band.
- **How the money columns relate:** gross sales (units × price) − discounts = sales; sales − COGS = profit. This holds on every row.
 
### 3. Measures
- **Most profit:** Supermarkets (KES 35.6M). **Lowest margin:** Distributors (17.0%).
 
| Segment | total_slaes (KES M) | total_profit (KES M) | profit_magirn |
|---|---|---|---|
| Supermarkets | 127.1 | 35.6 | 28.0% |
| Small shops | 52.5 | 16.9 | 32.3% |
| Distributors | 78.6 | 13.4 | 17.0% |
| Hotels and restaurants | 24.1 | 7.1 | 29.6% |
| Government | 18.8 | 4.7 | 24.9% |
 
- **profit_magirn by discount_band, overall:** None 31.0% → Low 28.0% → Medium 23.3% → High 13.8%.
- **Within each segment** the same fall appears, and High costs 12 to 13 points versus None:
 
| Segment | None | Low | Medium | High |
|---|---|---|---|---|
| Distributors | 24.1% | 22.9% | 18.4% | 11.2% |
| Government | 28.8% | 26.2% | 22.8% | 14.3% |
| Hotels and restaurants | 31.8% | 30.2% | 26.1% | 20.3% |
| Small shops | 34.5% | 32.6% | 29.2% | 22.5% |
| Supermarkets | 30.4% | 28.3% | 25.5% | 18.2% |
 
- **Fastest-growing product:** Baraka Mango Juice 1L, from KES 5.9M (2023) to KES 14.1M (2025), +140%. Other products grew 3% to 9%. It also has the highest profit_magirn (35.3%).
 
### 4. Report
- **Which markets are behind target, and since when?** The plan has no market level, so this cannot be answered by market. At company level, sales were behind plan in all 12 months of 2024 and in 8 of 12 months of 2025 (Mar, Sep, Nov and Dec 2025 were ahead). By segment, all five were behind in 2024. In 2025, Government (+1.0%) and Small shops (+0.4%) were ahead, and Distributors were still behind (-0.9%). For markets, the report uses total_slaes against sales_last_year: **Kigali is the only market shrinking** (-10.4% in 2024, -7.5% in 2025); the other six grew 5% to 9% a year.
- **Strongest and weakest months:** the same pattern every year. **December is strongest** (KES 10.4M, 10.8M, 11.8M), then November and October. **January, February and March are weakest.**
- **Where discounting costs the most margin:** Distributors. They received KES 7.8M of the KES 15.7M total discounts (about half). 40% of their sales are at the High band (Sales Share %), versus 5% to 8% for other segments, and their High-band profit_magirn is 11.2%. All 18 loss-making rows in the data are Distributors at the High band (Maize Flour and Tissue, export markets).
- **Domestic vs export:** domestic profit_magirn is 27.2% and export is 20.0%, and both are falling about 1 point a year. Export cost per unit is about 8% higher.
 
### 5. Recommend
- **Which segment should get more budget?** Supermarkets and Small shops. Supermarkets are the largest profit pool (KES 35.6M, 46% of profit) with 28% margin and only 3.4% discounting. Small shops have the highest margin (32.3%) and the fastest growth (+16% from 2023 to 2025).
- **What to change in the discount policy:** see recommendation 2 below.

### Three findings
1. **Sales are growing, but margin is shrinking.** Sales rose 5.8% in 2024 and 7.7% in 2025, but profit_magirn fell from 26.9% to 25.0%. The average selling price is flat (about KES 268) while cost per unit is rising about 2% a year. *(Page 1: Total Sales, Sales Last Year and Total Profit chart; KPI cards)*
2. **Distributors are the profit leak.** They make 26% of sales but only 17% of profit. They have the lowest margin in every discount band, 40% of their volume is at the 15% discount, and they take half of all discounts given. *(Page 4: profit_magirn by segment; Sales Share % by segment and discount_band)*
3. **Export is the weaker business, and Kigali is shrinking.** Export margin is 20% vs 27% domestic, and Kigali sales fell in both 2024 and 2025 while every other market grew. *(Page 1 and 5: Total Sales and Sales Last Year by Market; profit_magirn by market_type)*
 
### Three recommendations
1. **Give next year's extra budget to Supermarkets and Small shops.** They deliver the most profit and the best margins with the lightest discounting. *(Page 4: total_profit and profit_magirn by segment)*
2. **Tighten the discount policy.** Set a minimum margin on any deal (for example 15%) and require approval for High-band discounts. Stop High-band deals for Distributors on Maize Flour and Tissue, where margin is about 7% or negative. *(Page 4: profit_magirn by discount_band; Sales Share % chart)*
3. **Review export pricing and costs, and back what works.** Review Kigali pricing and logistics costs, and put more distribution behind Mango Juice, which grows fastest at the highest margin (35%). *(Page 5: total_slaes by market and market_type; Page 4: profit_magirn by product)*
 
## Limitations and notes
 
- **No market-level plan.** Targets are by segment and month only, so Variance to Target is blank for market, product and discount-band views. This is intentional, to avoid comparing a market with the whole company's plan.
- **Margin definition.** `profit_magirn` is profit divided by **sales after discounts** (`total_slaes`). Dividing by gross sales gives lower figures (about 24.6% overall).
- **Months combine years.** Charts by month without a Year selection add up all three years, so the variance by month is a three-year view. Use the Year slicer for a single year.
- **Cost trend is indicative.** The "cost per unit up about 2% a year" figure is a simple average across rows, not a mix-adjusted measure.
- **Synthetic data.** Findings describe a fictional company.
 
## Repository structure
 
```
.
├── README.md
├── data/
│   ├── baraka-sales.csv
│   ├── baraka-products.csv
│   ├── baraka-markets.csv
│   └── baraka-targets.csv
├── report/
│   └── Baraka_Financial_Performance.pbix
├── screenshots/
│   ├── page1_dashboard.png
│   ├── page2_kpi_cards.png
│   ├── page3_trends.png
│   ├── page4_profit_drivers.png
│   └── page5_markets_and_plan.png
└── docs/
    └── Baraka.pdf
```








