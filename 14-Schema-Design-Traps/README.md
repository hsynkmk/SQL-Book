# Module 14 — Schema Design Traps

> The table designs that look clever on day one and hurt for years, and what to build instead.

[Normalization](../00-Foundations/03.ER-Design-and-Normalization.md) tells you what a good schema looks
like. This module goes the other way: it starts from designs people really build, shows the exact query
that breaks, and then repairs the table. If you have ever thought "I'll just put them all in one
column", start here.

## Contents

| # | Topic | One-liner |
|---|-------|-----------|
| 01 | [Lists in a Column](01.Lists-in-a-Column.md) | `'1,5,7'` and `tag1, tag2, tag3` → a junction table |
| 02 | [Storing Trees](02.Storing-Trees.md) | Parent id, path, nested sets, closure table: which one when |
| 03 | [Flexible Attributes](03.Flexible-Attributes.md) | Entity–attribute–value tables and better ways to vary columns |
| 04 | [One Column, Many Parents](04.One-Column-Many-Parents.md) | Polymorphic associations and how to keep the foreign key |
| 05 | [Keys and Missing Rules](05.Keys-and-Missing-Rules.md) | Useless ids, missing foreign keys, gaps, UUIDs |
| 06 | [Money, Status Lists and Files](06.Money-Status-Lists-and-Files.md) | Floats, hard-coded value lists, files next to the database |
| 07 | [Cloned Tables and Columns](07.Cloned-Tables-and-Columns.md) | `sales_2024`, `sales_2025`… → partitioning |

## After this module you can

- Recognize seven common design traps from the queries they force you to write.
- Repair each one with a design that lets the database guard the data.
- Say when the "bad" design is acceptable, because sometimes it is.

---
◀ Prev: [13 — Best Practices & Interview](../13-Best-Practices-and-Interview/README.md) · ▲ [Course home](../README.md) · ▶ Next: [15 — Query Recipes](../15-Query-Recipes/README.md)
