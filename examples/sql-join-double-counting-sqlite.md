# Why a SQL JOIN doubles your totals (SQLite)

An order has two line items and two partial payments. The line items add up to $100. The payments add up to $80. Join both tables before summing and the result claims $160 was paid.

Run the sample below in an empty SQLite database. The tables use integer cents so the totals are easy to compare. No account, download or book purchase is required to do the exercise.

```sql
CREATE TABLE order_items (order_id INTEGER, line_cents INTEGER);
CREATE TABLE payments (order_id INTEGER, payment_cents INTEGER);
INSERT INTO order_items VALUES (104, 6000), (104, 4000), (105, 2500);
INSERT INTO payments VALUES (104, 4000), (104, 4000);
```

### Reproduce the wrong answer

```sql
SELECT i.order_id, COUNT(*) AS joined_rows,
       SUM(p.payment_cents) AS reported_paid_cents
FROM order_items AS i
JOIN payments AS p ON p.order_id = i.order_id
GROUP BY i.order_id;
```

Order 104 returns four joined rows and 16,000 cents. Each of the two line items matches both payments, so every payment appears twice. Order 105 disappears because this is an inner join. Can you fix both issues without using `DISTINCT`?

### Keep one row per order before joining

```sql
WITH billed AS (
  SELECT order_id, SUM(line_cents) AS billed_cents
  FROM order_items GROUP BY order_id
), paid AS (
  SELECT order_id, SUM(payment_cents) AS paid_cents
  FROM payments GROUP BY order_id
)
SELECT b.order_id,
       b.billed_cents,
       COALESCE(p.paid_cents, 0) AS paid_cents,
       b.billed_cents - COALESCE(p.paid_cents, 0) AS balance_cents
FROM billed AS b
LEFT JOIN paid AS p ON p.order_id = b.order_id
ORDER BY b.order_id;
```

| Order | Billed | Paid | Balance |
|---|---:|---:|---:|
| 104 | $100 | $80 | $20 |
| 105 | $25 | $0 | $25 |

`SUM(DISTINCT payment_cents)` would return just $40 for order 104 because the two legitimate payments are the same amount. Fix the rows before you fix the math. Before trusting any total after a join, ask: “What does one row represent right now?”

**Try it:** Add a $10 payment for order 105 and rerun only the fixed query. It should keep two rows, with order 105 showing $10 paid and $15 due.

*Optional paid resource from the publisher of this exercise: [SQL for Everyday Operations by Julian R Valen](https://www.amazon.com/dp/B0HVYKPH1N), a beginner SQLite workbook for building and checking business reports.*
