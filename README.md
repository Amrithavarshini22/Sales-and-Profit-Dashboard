Tool

Power BI Desktop

Dataset

Sales_Financial_Dataset.csv: 5,000 orders (2022 to 2025) with order date, ship mode, segment, region, state, city, category, sub-category, sales, quantity, discount and profit.

Dashboard pages
Executive Overview: KPI cards, monthly sales and profit trend, sales by category and segment, profit by sub-category, sales by state, discount vs profit.
Product Analysis: category and sub-category matrix with margin colouring, margin trend, profit by discount level.
Regional Analysis: city bubble map, sales and profit by region, top cities table.
Key KPIs (DAX measures)
Total Sales, Total Profit
Profit Margin % = DIVIDE(SUM(Profit), SUM(Sales))
Total Orders = DISTINCTCOUNT(Order ID)
YoY Growth %
Avg Order Value, Customers, Avg Discount
Interactivity
Slicers: Year, Region, Category, Segment, Ship Mode
Reset button (bookmark) to clear all filters
Page navigation buttons
Consistent colour theme: navy #1F3A5F, teal #00A6A6, orange #F28C28
Key insights
Overall sales are about $3.00M with a 6.4% profit margin, and sales grew 11.4% in 2025 vs 2024.
Technology drives most of the profit; Copiers is the top sub-category.
Furniture sells well but runs at a loss (Tables are the weakest).
Discounts of 30% and 40% lead to losses, so discount limits should be reviewed.
