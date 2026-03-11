Customer Purchase Behavior & Segmentation Analysis

Overview:
  This project analyzes over 1 million retail transactions to identify customer purchasing patterns and segment customers by value using RFM (Recency, Frequency, and Monetary) analysis. The goal was to determine which customers drive the most revenue and provide actionable retention recommendations.

Key Finding:
  The top 20% of customers drive 77.2% of total revenue.

Tools & Technologies:
  Python (Pandas)
  SQL (data extraction and querying)
  Excel (supplementary analysis)

Dataset:
  Source: [Online Retail II UCI Dataset](https://www.kaggle.com/datasets/mashlyn/online-retail-ii-uci?resource=download) via Kaggle
  Size: 1,067,371 transaction records
  Features: Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country

Process
1. Data Cleaning:
  Removed 243,007 rows with missing Customer IDs.
  Filtered out cancelled orders (invoices starting with "C").
  Removed duplicate records and invalid entries (negative quantity/price).
  Engineered a TotalPrice column by multiplying Quantity × Price.
  Final cleaned dataset: 779,425 rows across 5,878 unique customers.

2. RFM Analysis:
  Built a customer-level RFM table calculating three metrics per customer:
   Recency: Days since last purchase | Frequency: Number of unique orders | Monetary: Total spend.
  Each metric was scored 1–5 using quantile-based binning and combined into an overall RFM score.
3. Customer Segmentation:
  Customers were segmented into 5 groups based on their RFM score (Segment/ Score Range/ Count):
  Champions / 13–15 / 1,295 | Loyal Customers / 10–12 / 1,357 | At Risk / 7–9 / 1,453 | Needs Attention / 4–6 / 1,456 | Lost / 3 / 317

Results & Recommendations:
  The top 20% of customers (Champions + Loyal) drive 77.2% of all revenue.
  Recommended targeted retention campaigns for the 1,453 At Risk customers.
  Identified 317 Lost customers as candidates for re-engagement campaigns.
  Segmentation output exported to rfm_results.csv for stakeholder use and Tableau visualization.

Files:
  customer_analysis.py / Full Python analysis script.
  rfm_results.csvFinal / RFM output with customer segments.
Author:
  Ore Ajibade
  Junior, Georgia State University — B.B.A. Computer Information Systems, Data Analytics Concentration.

[LinkedIn](https://www.linkedin.com/in/ore-ajibade-326b25283/)
