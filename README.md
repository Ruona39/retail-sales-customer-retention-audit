# Retail Sales and Customer Retention Audit

Which products and customers drive revenue at a UK online gift retailer, and why does revenue swing from month to month? I used PostgreSQL and Python to audit two years of transactions (1,067,371 rows).

**Tools:** PostgreSQL, SQL (views, CTEs, window functions), Python, pandas, SQLAlchemy, Matplotlib, Seaborn

## Key findings

| Finding | Evidence | What it suggests |
|---|---|---|
| Revenue is seasonal | Climbs from September and peaks in November in both years (£1.46M in 2010, £1.50M in 2011) | Weight promotion budget to September to November |
| A few products carry sales | Top 10% of products bring in 62.15% of product revenue | Protect stock and visibility of the top sellers |
| Loyal buyers matter most | Customers with 6+ orders are 31% of customers and 80.75% of customer revenue | Put retention before broad discounts |
| Many repeat buyers have gone quiet | 2,089 of 4,254 repeat customers had not ordered for more than 60 days | Target them with a retention offer |
| Trading is weekday and midday | Thursday is the busiest day; orders peak at 12:00 and drop sharply after 16:00 | Time campaigns for weekday daytime |

## Charts

![Monthly revenue](images/monthly_revenue.png)

![Revenue by buyer segment](images/revenue_by_segment.png)

![Top 10 products](images/top_products.png)

## Data problems I found and fixed

- **Double counting:** 1 to 9 December 2010 appears twice in the source. Before cleaning, December 2010 showed 1.26 million instead of 0.82 million.
- **Fake best seller:** one order of 80,995 units was cancelled 12 minutes later but still counted as a sale, which put it third in the product list.
- **Bad debt entries and fees** were mixed in with product sales.

All cleaning is done through PostgreSQL views, so the raw data is never changed:

| Step | Revenue after step |
|---|---|
| Remove cancellations and negative quantities | £20,813,918 |
| Remove exact duplicate rows | £20,317,584 |
| Remove two large orders cancelled within minutes | £20,071,931 |
| Remove zero prices and bad debt adjustments (final) | **£20,219,545** |

22.8% of rows have no Customer ID, so the customer analysis covers about 85% of revenue.

## Limitations

- Smaller returns were not matched to their original orders, so revenue is slightly overstated.
- There is no cost or promotion data, so profit and promotion results cannot be measured.
- Two years of data show the seasonal pattern; more years would confirm it.

## Next steps

- Match every cancellation to its original order.
- Build an RFM (recency, frequency, monetary) segmentation to target the quiet repeat customers.

## Files

- `Retail_Sales_and_Customer_Retention_Audit.ipynb`: the full analysis
- `images/`: charts
- `requirements.txt`: Python packages

## How to run

1. Download [Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii). It comes as an Excel file with two sheets. Combine them into one CSV called `online_retail_ii.csv`, with the columns `Invoice, StockCode, Description, Quantity, InvoiceDate, Price, Customer ID, Country`, and put it in this folder.
2. Create a PostgreSQL database called `retail`.
3. Run `pip install -r requirements.txt`.
4. Open the notebook, put your own database password in the `create_engine` line, and run all cells. Do not commit your password.

## Data source

Chen, D. (2012). *Online Retail II* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5CG6D. Licensed under CC BY 4.0.

**Author:** Oghenemudiakevwe Susuluwa
