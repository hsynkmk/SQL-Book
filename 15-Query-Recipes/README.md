# Module 15 — Query Recipes

> Short, tested answers to the questions that come back in every project. Look one up, copy it, adapt it.

Modules 01 and 02 teach the tools: joins, window functions, CTEs. This module uses them. Each recipe
says **what you want**, shows a query that works, and explains the one idea behind it. All queries run on
the [sample database](../SAMPLE-DATABASE.md), including its extra tables.

## Contents

| # | Topic | Recipes |
|---|-------|---------|
| 01 | [Top-N, Latest and Duplicates](01.Top-N-Latest-and-Duplicates.md) | best per group, latest row, find and delete duplicates |
| 02 | [Gaps and Islands](02.Gaps-and-Islands.md) | missing dates, streaks, sessions, overlapping periods |
| 03 | [Totals, Shares and Comparisons](03.Totals-Shares-and-Comparisons.md) | running total, moving average, share of total, versus last period, median |
| 04 | [Dates and Calendars](04.Dates-and-Calendars.md) | month ends, group by month, age, business days, time zones |
| 05 | [Text and Patterns](05.Text-and-Patterns.md) | split, join, count, clean, regular expressions |
| 06 | [Reports and Buckets](06.Reports-and-Buckets.md) | rows to columns, subtotals, histograms, one query for many counts |
| 07 | [Comparing and Syncing Tables](07.Comparing-and-Syncing-Tables.md) | differences, missing rows, bulk updates, random rows |
| 08 | [Asking the Database about Itself](08.Asking-the-Database-about-Itself.md) | columns, keys, unindexed foreign keys, generating SQL |

## After this module you can

- Recognize the pattern behind a reporting question and pick the matching recipe.
- Write it for SQL Server and for PostgreSQL.
- Check the edge cases: ties, NULLs, missing days, empty groups.

---
◀ Prev: [14 — Schema Design Traps](../14-Schema-Design-Traps/README.md) · ▲ [Course home](../README.md) · ▶ Next: [16 — Performance in Practice](../16-Performance-in-Practice/README.md)
