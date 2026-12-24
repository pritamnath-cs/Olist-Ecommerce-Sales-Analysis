# Olist Brazilian E-Commerce Sales Analysis

An end-to-end business analysis of the Olist Brazilian E-Commerce marketplace dataset (2016–2018) using **SQL (SQLite), Python (Pandas), Power BI and DAX**.

This project explores sales performance, customer behaviour, product categories, payment patterns, delivery performance and customer satisfaction through 30+ SQL queries and interactive Power BI dashboards.

## Key Results

| Metric | Value |
|---|---:|
| Total Revenue | 16.01M BRL |
| Total Orders | 99,441 |
| Unique Customers | 96,096 |
| Average Order Value | 160.99 BRL |
| Historical Customer Lifetime Value | 166.59 BRL |
| Repeat Customer Rate | ~3% |
| Average Review Score | 4.09 / 5 |
| Average Delivery Time | ~12.5 days |
| Delayed Deliveries | 7.93% |

## Key Business Insights

1. **Order Fulfilment:** 96,478 orders were delivered, while 625 (0.63%) were cancelled.
2. **Peak Month:** November 2017 recorded the highest number of orders (7,544), with revenue increasing 52.10% month over month.
3. **Regional Sales:** São Paulo led state-wise revenue with approximately 6.0M BRL.
4. **Top Revenue Category:** Health & Beauty generated approximately 1.26M BRL.
5. **Top Volume Category:** Bed, Bath & Table recorded 11,115 items sold.
6. **Customer Retention:** Only around 3% of customers made repeat purchases.
7. **Payments:** Credit cards were the preferred payment method.
8. **Delivery and Satisfaction:** On-time orders averaged 4.21 stars, compared with 2.57 stars for delayed orders.
9. **Customer Reviews:** 77.1% of reviews were positive (4–5 stars), while 14.7% were negative (1–2 stars).
10. **Seller Performance:** Revenue was concentrated among a few top sellers.

## Business Recommendations

- Introduce loyalty programmes and personalised campaigns to improve customer retention.
- Improve delivery performance to increase customer satisfaction.
- Plan inventory and logistics ahead of high-demand periods.
- Use product bundling and cross-selling to increase average order value.
- Support mid-tier sellers to reduce dependence on a small number of top sellers.

## Dataset

The project uses the [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), covering 2016–2018.

Tables used include customers, orders, order items, products, category translation, payments, reviews and sellers.

## Project Workflow

CSV Files → Python (Pandas) Data Preparation → SQLite Database → SQL Analysis → Exploratory Data Analysis → Power BI Data Model and DAX → Interactive Dashboards

## Power BI Dashboards

The Power BI report contains three pages with interactive slicers for year, month, state, category, order status and payment method.

### Executive Summary

![Executive Dashboard](results/executive_dashboard.png)

### Customers and Products

![Customer and Product Dashboard](results/customer_products_dashboard.png)

### Operations and Customer Satisfaction

![Operations Dashboard](results/operations_dashboard.png)


## Repository Structure

```text
Olist-Ecommerce-Sales-Analysis/
│
├── README.md
├── data/
│   └── README.md
├── notebooks/
│   ├── README.md
│   └── Ecommerce.ipynb
└── results/
  
    ├── executive_dashboard.png
    ├── customer_product_dashboard.png
    └── operations_dashboard.png
```

## Limitations

- The analysis uses historical data from 2016–2018.
- Profit margins, marketing expenditure and customer acquisition costs are not available.
- Customer lifetime value is based on historical transactions, not future predictions.
- The dataset does not contain complete calendar years for all comparisons.

## Author

**Pritam Nath**  
MSc Computer Science
