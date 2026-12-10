汇丰面试题库：

# question1: 计算留存客户数

You are given a transactions table containing customer_id, transaction_id, transaction_date, and amount.

Write a SQL query to calculate the monthly customer retention rate.

A retained customer is someone who made at least one transaction in both the previous month and the current month.

给你一张 `transactions` 表，包含以下字段：

- `customer_id`：客户 ID
- `transaction_id`：交易 ID
- `transaction_date`：交易日期
- `amount`：交易金额

请写一条 SQL，计算**每月客户留存率（monthly customer retention rate）**。

**留存客户（retained customer）的定义是： 某个客户在上个月**至少有一笔交易，并且在**这个月**也至少有一笔交易。

```sql
WITH monthly_customers AS (
    -- 先去重：每个客户每个月只保留一条记录
    SELECT DISTINCT
        customer_id,
        DATE_TRUNC('month', transaction_date) AS txn_month
    FROM transactions
)
# 从 transactions 查询每个月的用户id。
```

大致的数据如下：

原始表：

| customer_id | transaction_id | transaction_date | amount |
| ----------- | -------------- | ---------------- | ------ |
| A           | 1              | 2024-01-10       | 100    |
| A           | 2              | 2024-02-15       | 200    |
| A           | 3              | 2024-02-20       | 50     |
| B           | 4              | 2024-01-05       | 80     |
| B           | 5              | 2024-03-10       | 120    |
| C           | 6              | 2024-02-01       | 60     |
| C           | 7              | 2024-03-03       | 90     |
| D           | 8              | 2024-02-08       | 70     |
| D           | 9              | 2024-03-15       | 110    |
| E           | 10             | 2024-03-20       | 130    |

DATE_TRUNC 是把日期统一到月份，比如。

| customer_id | transaction_date |
| ----------- | ---------------- |
| A           | 2024-02-03       |
| A           | 2024-02-15       |
| A           | 2024-02-20       |

通过上面的代码变为：

| customer_id | txn_month  |
| ----------- | ---------- |
| A           | 2024-02-01 |
| A           | 2024-02-01 |
| A           | 2024-02-01 |

通过distict变为

| customer_id | txn_month  |
| ----------- | ---------- |
| A           | 2024-02-01 |





```sql
-- 第一步：先找出“连续两个月都活跃”的客户明细
retained_detail AS (
    SELECT
        curr.customer_id,
        prev.txn_month AS prev_month,
        curr.txn_month AS curr_month
    FROM monthly_customers curr
    JOIN monthly_customers prev
        ON curr.customer_id = prev.customer_id
       AND curr.txn_month = prev.txn_month + INTERVAL '1 month'
)
# retained_detail 代表一个中间表或者临时表的名字

```

 curr 表为：

| curr.customer_id | curr.txn_month |
| ---------------- | -------------- |
| A                | 2024-01-01     |
| A                | 2024-02-01     |
| B                | 2024-01-01     |
| B                | 2024-03-01     |
| C                | 2024-02-01     |
| C                | 2024-03-01     |
| D                | 2024-02-01     |
| D                | 2024-03-01     |
| E                | 2024-03-01     |

prev 表为:

| prev.customer_id | prev.txn_month |
| ---------------- | -------------- |
| A                | 2024-01-01     |
| A                | 2024-02-01     |
| B                | 2024-01-01     |
| B                | 2024-03-01     |
| C                | 2024-02-01     |
| C                | 2024-03-01     |
| D                | 2024-02-01     |
| D                | 2024-03-01     |
| E                | 2024-03-01     |

通过查询得到

retained_detail

| customer_id | prev_month | curr_month |
| ----------- | ---------- | ---------- |
| A           | 2024-01-01 | 2024-02-01 |
| C           | 2024-02-01 | 2024-03-01 |
| D           | 2024-02-01 | 2024-03-01 |

通过第一步我们能得到哪些人是留存客户。

```sql
-- 第二步：再按当前月统计留存客户数
retained_customers AS (
    SELECT
        curr_month AS month,
        COUNT(DISTINCT customer_id) AS retained_customers
    FROM retained_detail
    GROUP BY curr_month
)
```

那么统计后变为：

retained_customers表

| month      | retained_customers |
| ---------- | ------------------ |
| 2024-02-01 | 1                  |
| 2024-03-01 | 2                  |

**Follow-up Questions:**

· What happens if a customer makes multiple purchases in one month?

· How would you optimize the query for millions of transactions?

· How is retention different from repeat purchase rate?



1、**如果一个客户在同一个月里买了很多次，会怎么样？**

if  a customer makes multiple purchases in one month ,they still count as an active customer for that month.

why,for retention,we only care whether the customer was active in the month, not how many times they purchased.



2、**如果这张表有几百万条甚至更多交易数据，你会怎么优化这条 SQL？**

优化方法 1：建立月活跃中间表

```sql
CREATE TABLE customer_monthly_activity AS
SELECT DISTINCT
    customer_id,
    DATE_TRUNC('month', transaction_date) AS txn_month
FROM transactions;
```

好处
减少数据量
避免每次都重复 DATE_TRUNC + DISTINCT
后续 JOIN 更快