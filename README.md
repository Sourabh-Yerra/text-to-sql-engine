# E-commerce Data Warehouse

End-to-end data warehouse modelling a retail e-commerce business — star schema design, analytical SQL, and business insights across $896K in revenue, 863 orders, and 15 marketing campaigns.

---

## Schema

```
customers ──┐
            ├──► orders ──► order_items ◄── products ◄── suppliers
campaigns ──┘
```

| Table | Rows | Description |
|---|---|---|
| `customers` | 200 | Customer profiles with country, signup date, premium flag |
| `orders` | 863 | Order headers with status and total amount |
| `order_items` | 2,602 | Line items linking orders to products |
| `products` | 50 | Product catalog with category, price, stock |
| `suppliers` | 10 | Supplier dimension |
| `campaigns` | 15 | Marketing campaigns with budget and attributed revenue |

---

## Key findings

**Revenue**
- $896K total revenue across 647 completed orders (216 cancelled)
- Average order value: $1,385
- October peak: $99K — 55% above the weakest month (March: $64K)

**Category performance**
- Books: $261K (29% of revenue)
- Clothing: $201K
- Home & Garden: $180K
- Electronics: $174K
- Sports: $93K

**Campaign ROI**
- Paid channel: 8.7× return on $90K spend — strongest by far
- Email: 4.3× on $134K spend
- Social: 4.2× on $100K spend

**Segment insight**
- Premium customers (51) averaged $1,333/order vs standard (149) at $1,399 — premium tier is not driving higher AOV

**Risk signal**
- 25% cancellation rate representing $302K in lost revenue — a fulfillment or data quality issue worth investigating

**Geography**
- France ($183K) and Germany ($167K) lead revenue, outperforming USA ($141K) despite similar customer counts

---

## Analytical queries

### Monthly revenue trend
```sql
SELECT
    strftime('%Y-%m', order_date) AS month,
    ROUND(SUM(total_amount), 2)   AS revenue,
    COUNT(*)                       AS orders
FROM orders
WHERE status != 'cancelled'
GROUP BY month
ORDER BY month;
```

### Campaign ROI by channel
```sql
SELECT
    channel,
    COUNT(*)                                    AS campaigns,
    ROUND(SUM(budget), 2)                       AS total_budget,
    ROUND(SUM(revenue_attr), 2)                 AS total_revenue,
    ROUND(SUM(revenue_attr) / SUM(budget), 2)   AS roi_multiplier
FROM campaigns
GROUP BY channel
ORDER BY roi_multiplier DESC;
```

### Premium vs standard customer AOV
```sql
SELECT
    c.is_premium,
    COUNT(DISTINCT c.customer_id)   AS customers,
    COUNT(o.order_id)               AS orders,
    ROUND(AVG(o.total_amount), 2)   AS avg_order_value
FROM customers c
LEFT JOIN orders o
    ON c.customer_id = o.customer_id
    AND o.status != 'cancelled'
GROUP BY c.is_premium;
```

### Cancellation rate and revenue at risk
```sql
SELECT
    status,
    COUNT(*)                        AS orders,
    ROUND(SUM(total_amount), 2)     AS revenue,
    ROUND(COUNT(*) * 100.0 /
        SUM(COUNT(*)) OVER (), 1)   AS pct_of_total
FROM orders
GROUP BY status
ORDER BY orders DESC;
```

### Top products by revenue
```sql
SELECT
    p.name,
    p.category,
    SUM(oi.quantity)                        AS units_sold,
    ROUND(SUM(oi.quantity * oi.unit_price), 2) AS revenue
FROM order_items oi
JOIN products p ON oi.product_id = p.product_id
JOIN orders o   ON oi.order_id   = o.order_id
WHERE o.status != 'cancelled'
GROUP BY p.product_id
ORDER BY revenue DESC
LIMIT 10;
```

---

## Stack

- Python 3 · sqlite3 (standard library)
- SQLite — portable, no infrastructure required
- Star schema design — fact table (`order_items`) + dimensions (`customers`, `products`, `campaigns`, `suppliers`)
- Analytical SQL — window functions, aggregations, joins across 6 tables

---

## Setup

```bash
git clone https://github.com/Sourabh-Yerra/ecommerce-data-warehouse
cd ecommerce-data-warehouse
python3 analysis.py
```

No dependencies beyond Python 3 standard library.

---

## About

Built as a data engineering portfolio project demonstrating warehouse schema design, multi-table analytical querying, and business insight extraction from raw transactional data.

Connect on [LinkedIn](https://www.linkedin.com/in/souraby)
