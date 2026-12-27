# Module 16 — Performance in Practice

> Module 06 explains what an index and a plan are. This module shows how to **find** the slow query, **understand** why it is slow, and **prove** that the fix works.

Small tables are always fast, so this module works with a table of 300,000 rows. Every number of pages
in these chapters was measured on it, on SQL Server 2025 and PostgreSQL 19. Your numbers will differ a
little; the proportions won't.

## Contents

| # | Topic | The question it answers |
|---|-------|---------|
| 01 | [Indexes on Several Columns](01.Indexes-on-Several-Columns.md) | Which column goes first? |
| 02 | [Indexes for Sorting and Paging](02.Indexes-for-Sorting-and-Paging.md) | Why is page 5,000 slow? |
| 03 | [Join Algorithms](03.Join-Algorithms.md) | Nested loops, hash or merge? |
| 04 | [One Plan, Many Values](04.One-Plan-Many-Values.md) | Why is it only slow for one customer? |
| 05 | [What Is It Waiting For?](05.What-Is-It-Waiting-For.md) | The CPU is idle, so why is it slow? |
| 06 | [Finding the Queries That Matter](06.Finding-the-Queries-That-Matter.md) | Where should I start? |
| 07 | [Memory and Spills](07.Memory-and-Spills.md) | Why does the sort write to disk? |
| 08 | [Settings Worth Checking](08.Settings-Worth-Checking.md) | Which defaults should I change? |
| 09 | [Which Indexes to Keep](09.Which-Indexes-to-Keep.md) | When is an index too much? |
| 10 | [A Troubleshooting Routine](10.A-Troubleshooting-Routine.md) | It is slow *now*. What do I do first? |

## 🧪 The test table

One support-ticket table. The data is uneven on purpose: customer 1 has about 100,000 tickets, every
other customer has 20 or 30. One ticket in a hundred is open. Create it once, in the sample database.

### 🟦 SQL Server

```sql
CREATE TABLE tickets (
    ticket_id   INT           NOT NULL PRIMARY KEY,
    customer_id INT           NOT NULL,
    status      VARCHAR(10)   NOT NULL,
    created_on  DATE          NOT NULL,
    amount      DECIMAL(10,2) NOT NULL,
    note        VARCHAR(100)  NOT NULL
);
GO
INSERT INTO tickets
SELECT value,
       CASE WHEN value % 3 = 0 THEN 1 ELSE value % 10000 + 1 END,
       CASE WHEN value % 100 = 0 THEN 'open' ELSE 'closed' END,
       DATEADD(day, value / 411, '2024-01-01'),
       value % 500 + 0.99,
       REPLICATE('x', 80)
FROM GENERATE_SERIES(1, 300000);
GO
```

### 🐘 PostgreSQL

```sql
CREATE TABLE tickets (
    ticket_id   INT           NOT NULL PRIMARY KEY,
    customer_id INT           NOT NULL,
    status      VARCHAR(10)   NOT NULL,
    created_on  DATE          NOT NULL,
    amount      DECIMAL(10,2) NOT NULL,
    note        VARCHAR(100)  NOT NULL
);

INSERT INTO tickets
SELECT n,
       CASE WHEN n % 3 = 0 THEN 1 ELSE n % 10000 + 1 END,
       CASE WHEN n % 100 = 0 THEN 'open' ELSE 'closed' END,
       DATE '2024-01-01' + n / 411,
       n % 500 + 0.99,
       repeat('x', 80)
FROM generate_series(1, 300000) AS g(n);

VACUUM ANALYZE tickets;
```

## 📏 How to measure

```sql
-- 🟦 SQL Server: read "logical reads" in the Messages tab (1 read = one 8 KB page)
SET STATISTICS IO, TIME ON;

-- 🐘 PostgreSQL: read "Buffers: shared hit=… read=…" (also 8 KB pages)
EXPLAIN (ANALYZE, BUFFERS) SELECT COUNT(*) FROM orders;
```

**Compare pages, not milliseconds.** Time depends on the cache, on other users and on your laptop. The
number of pages is nearly the same on every run, so it shows clearly whether a change helped.

## After this module you can

- Choose the column order of an index and explain it.
- Find the most expensive queries of a server instead of guessing.
- Read wait types and memory spills, and know what each of them points to.
- Follow a fixed routine when something is slow in production.

---
◀ Prev: [15 — Query Recipes](../15-Query-Recipes/README.md) · ▲ [Course home](../README.md) · ▶ Next: [17 — Challenges](../17-Challenges/README.md)
