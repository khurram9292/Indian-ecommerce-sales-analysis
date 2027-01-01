# Indian E-Commerce Sales Analysis

![Dashboard Page 1](dashboard-page1.png)
![Dashboard Page 2](dashboard-page2.png)

## Overview
End-to-end analysis of 250,000 Indian e-commerce orders from 40,000 customers. Python was used for cleaning, merging and KPI calculation; Power BI was used for the two-page interactive dashboard. Every headline KPI was matched between Python and Power BI before publishing.

## Tools
Python (Pandas, Matplotlib, Seaborn) · Power BI (DAX, star-schema relationships)

## Data and method
- Three tables: sales (250,000 rows), customers (40,000 rows), products (2,000 rows)
- Cleaned date and numeric formats, checked missing values and duplicates
- Merged tables on Customer_ID and Product_ID
- Revenue uses Total_Amount, because Total_Amount already includes discount, coupon and shipping adjustments. Validated against quantity × unit price, which differed by about 60 million.
- DAX measures: Total Orders, Total Customers, Delivered Revenue, Platinum Customers, Average Delivery Days

## Key findings
- Total revenue 5.93bn; delivered revenue 4.74bn from 200,139 delivered orders (80.06% of 250,000).
- Electronics is the highest-revenue category at about 4.3bn; Samsung is the top brand by orders (13.3K).
- Average delivery time is 4.50 days; average rating is 4.40.
- Platinum customers are 27K of 40,000 customers — the most loyal segment.
- Customers aged 26–35 place the most orders (88K); gender-wise sales are almost equal.
- Discount vs sales shows no strong relationship: higher discounts do not clearly increase sales.
- 2025 shows the highest yearly sales because it is the only full 12-month year in the data; 2024 and 2026 are partial years.

## Recommendations
- Investigate cancelled and returned orders (about 10% combined) to lift the delivered rate above 80%.
- Protect Electronics stock and Samsung availability, the revenue and order leaders.
- Focus offers on the 26–35 age group and Platinum customers, without relying on deeper discounts.

## Project files
- `Indian_Ecommerce_data.ipynb` — cleaning, merging, KPI analysis and charts
- `dashboard-page1.png` / `dashboard-page2.png` — Power BI dashboard
- `indian-ecommerce-dashboard.pbix` — Power BI file

Dataset source: Kaggle — Indian E-Commerce Sales Analytics Dataset. Raw data not included due to size.
