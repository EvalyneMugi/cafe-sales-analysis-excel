# Café Sales Analysis in Excel

The biggest drop in monthly sales was from January to February, so I wanted to know whether the café was actually having a slower month. Once I accounted for February having three fewer days, I found that the café earned **1.4% more revenue per day**, even though monthly sales fell by **608.50**.

That was one of the questions I explored in this project. I started with 10,000 café transactions, cleaned the data in Excel, and built an interactive dashboard to explore sales by month, product, and weekday.

## Dashboard preview

![2023 Café Sales Dashboard](./cafe-dashboard.png.png)

[Download the Excel dashboard](./cafe-sales-dashboard.xlsx) and open it in Excel to try the filters.

## What I found

- **June** had the highest recorded monthly sales at **7,350**.
- **Coffee** sold the most units (**3,534**), while **Salad** brought in the most revenue (**17,320**). Salad’s higher unit price helped explain the difference.
- **Friday** had the most recorded orders per day on average, assuming the café was open every day.
- Among orders with a recorded order type, **in-store orders** brought in more revenue even though **takeaway** had more transactions. In-store customers spent more per order on average.

## How I worked through the data

I checked for duplicate transaction IDs, then looked at blanks and entries marked `ERROR` or `UNKNOWN`. When a transaction was missing its total but had both a quantity and a unit price, I could calculate the total. When the available figures weren’t enough, I left the missing value blank. I also added a check to flag rows where the sales figures were incomplete or didn’t agree.

I used PivotTables to summarise the cleaned data, then built an Excel dashboard with KPI cards, charts, slicers, and a date timeline.

## What the data could tell me

I included **4,165.50** in overall revenue because the sales amounts were known. I left those transactions out of the monthly chart because their dates were missing. Also, **39.61%** of orders had no recorded order type, so the in-store and takeaway comparison only describes the orders I could classify.

## Data source

[Café Sales — Dirty Data for Cleaning Training on Kaggle](https://www.kaggle.com/datasets/ahmedmohamed2003/cafe-sales-dirty-data-for-cleaning-training)
