# Mobile Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyses mobile phone sales by brand, model, city, payment method and time. It also tracks month-to-date sales and compares sales with the same period last year.

> Add dashboard screenshots here, for example: `![Dashboard](screenshots/dashboard.png)`

## Dashboard pages

**1. Dashboard (overview)**
- KPI cards: Total Sales, Total Quantity, Transactions, Average Price
- Sales by brand (bar chart)
- Units sold by mobile model (column chart)
- Transactions by payment method (pie chart)
- Sales by day of the week (area chart)
- Sales by city (treemap)
- Slicers for brand, model, payment method, year and month
- ![Mobile Sales Dashboard](dashboard.png)

**2. MTD Report**
- Month-to-date sales trend across year, quarter, month and day
- Same KPI cards and slicers

**3. Same Period Last Year**
- Total sales compared with the same period last year, by year, quarter and month
- Table and column charts for side-by-side comparison

## Data

One table, `Sales_Data`, with these columns:

Transaction ID, Date, Brand, Mobile Model, Units Sold, Price Per Unit, Customer Name, Customer Age, City, Payment Method, Customer Ratings, Rating Status

A separate `Custom_Calendar` date table is used for time analysis.

Data source: *add the source of your dataset here.*

## DAX measures

The measures are saved in [`dax/measures.dax`](dax/measures.dax):

| Measure | What it gives |
|---------|---------------|
| Total_Sales | Units sold x price per unit |
| Total_Quantity | Total units sold |
| Transactions | Number of sales records |
| Average_Price | Average price per unit |
| MTD | Month-to-date sales (time intelligence) |
| Same Period Last Year | Sales for the same period in the previous year |

I also ran DAX queries to check the data quality (row counts, blanks, min, max, mean, median, standard deviation and percentiles of the columns).

## Skills shown

Power BI, DAX, data modelling (fact table and date table), time intelligence, data profiling, dashboard design, interactive slicers and filters

## How to open

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows only)
2. Download `Mobile_Sales_Dashboard.pbix` from this repo
3. Open it in Power BI Desktop

## Key findings

*Add 3 findings from your own analysis here, for example which brand sells the most, which city leads, and which payment method is most used.*

## Contact

**Rohit Kailas Lande**
MCA student, Deogiri College, Chhatrapati Sambhajinagar
Email: rohhitlandefx@gmail.com
GitHub: [Rohhitfx](https://github.com/Rohhitfx)
