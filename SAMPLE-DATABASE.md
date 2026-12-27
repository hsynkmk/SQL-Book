# The Sample Database

> **Every example in this course runs against this schema.** Set it up once in SQL Server and/or
> PostgreSQL, and you can copy-run every query you read.

## 🧠 What it models

A tiny **sales company**: customers place orders, orders contain line items for products, products
belong to categories, and employees handle orders. It's small enough to reason about, but rich
enough to demonstrate joins, aggregation, windows, indexing, and everything else.

```mermaid
erDiagram
    categories ||--o{ products : contains
    customers  ||--o{ orders : places
    employees  ||--o{ orders : handles
    orders     ||--o{ order_items : has
    products   ||--o{ order_items : "appears in"

    categories { int category_id PK  string name }
    products   { int product_id PK  string name  int category_id FK  decimal unit_price  int units_in_stock }
    customers  { int customer_id PK  string name  string city  string country  date created_at }
    employees  { int employee_id PK  string name  int manager_id FK  date hire_date  decimal salary }
    orders     { int order_id PK  int customer_id FK  int employee_id FK  date order_date  string status }
    order_items{ int order_id FK  int product_id FK  int quantity  decimal unit_price }
```

> Note `employees.manager_id` is a **self-reference** (an employee's manager is another employee)
> — handy for recursive queries and self-joins later.

## 🟦 SQL Server setup

```sql
CREATE DATABASE SalesDemo;
GO
USE SalesDemo;
GO

CREATE TABLE categories (
    category_id INT IDENTITY PRIMARY KEY,
    name        NVARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE products (
    product_id     INT IDENTITY PRIMARY KEY,
    name           NVARCHAR(100) NOT NULL,
    category_id    INT NOT NULL REFERENCES categories(category_id),
    unit_price     DECIMAL(10,2) NOT NULL CHECK (unit_price >= 0),
    units_in_stock INT NOT NULL DEFAULT 0
);

CREATE TABLE customers (
    customer_id INT IDENTITY PRIMARY KEY,
    name        NVARCHAR(100) NOT NULL,
    city        NVARCHAR(50),
    country     NVARCHAR(50),
    created_at  DATE NOT NULL DEFAULT CAST(GETDATE() AS DATE)
);

CREATE TABLE employees (
    employee_id INT IDENTITY PRIMARY KEY,
    name        NVARCHAR(100) NOT NULL,
    manager_id  INT NULL REFERENCES employees(employee_id),
    hire_date   DATE NOT NULL,
    salary      DECIMAL(10,2) NOT NULL
);

CREATE TABLE orders (
    order_id    INT IDENTITY PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    employee_id INT NULL REFERENCES employees(employee_id),
    order_date  DATE NOT NULL,
    status      NVARCHAR(20) NOT NULL DEFAULT 'Pending'
);

CREATE TABLE order_items (
    order_id   INT NOT NULL REFERENCES orders(order_id),
    product_id INT NOT NULL REFERENCES products(product_id),
    quantity   INT NOT NULL CHECK (quantity > 0),
    unit_price DECIMAL(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);
```

## 🐘 PostgreSQL setup

```sql
CREATE DATABASE salesdemo;
\c salesdemo

CREATE TABLE categories (
    category_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(50) NOT NULL UNIQUE
);

CREATE TABLE products (
    product_id     INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name           VARCHAR(100) NOT NULL,
    category_id    INT NOT NULL REFERENCES categories(category_id),
    unit_price     NUMERIC(10,2) NOT NULL CHECK (unit_price >= 0),
    units_in_stock INT NOT NULL DEFAULT 0
);

CREATE TABLE customers (
    customer_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    city        VARCHAR(50),
    country     VARCHAR(50),
    created_at  DATE NOT NULL DEFAULT CURRENT_DATE
);

CREATE TABLE employees (
    employee_id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name        VARCHAR(100) NOT NULL,
    manager_id  INT REFERENCES employees(employee_id),
    hire_date   DATE NOT NULL,
    salary      NUMERIC(10,2) NOT NULL
);

CREATE TABLE orders (
    order_id    INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id INT NOT NULL REFERENCES customers(customer_id),
    employee_id INT REFERENCES employees(employee_id),
    order_date  DATE NOT NULL,
    status      VARCHAR(20) NOT NULL DEFAULT 'Pending'
);

CREATE TABLE order_items (
    order_id   INT NOT NULL REFERENCES orders(order_id),
    product_id INT NOT NULL REFERENCES products(product_id),
    quantity   INT NOT NULL CHECK (quantity > 0),
    unit_price NUMERIC(10,2) NOT NULL,
    PRIMARY KEY (order_id, product_id)
);
```

> Already a tour of dialect differences: **`INT IDENTITY`** (🟦) vs **`INT GENERATED ALWAYS AS
> IDENTITY`** (🐘); **`NVARCHAR`** (🟦) vs **`VARCHAR`/`text`** (🐘); **`DECIMAL`** vs **`NUMERIC`**
> (synonyms, but PG prefers `NUMERIC`); **`GETDATE()`** vs **`CURRENT_DATE`**. All covered in
> [Data Types](00-Foundations/04.Data-Types.md).

## 🌱 Seed data (works on both engines)

```sql
INSERT INTO categories (name) VALUES ('Beverages'), ('Snacks'), ('Electronics');

INSERT INTO products (name, category_id, unit_price, units_in_stock) VALUES
    ('Coffee',        1, 7.50,  120),
    ('Green Tea',     1, 5.00,  80),
    ('Potato Chips',  2, 2.25,  300),
    ('Chocolate Bar', 2, 1.75,  500),
    ('USB Cable',     3, 9.99,  60),
    ('Wireless Mouse',3, 19.99, 40);

INSERT INTO customers (name, city, country, created_at) VALUES
    ('Acme Corp',     'Berlin',  'Germany', '2025-01-10'),
    ('Globex',        'London',  'UK',      '2025-02-15'),
    ('Initech',       'Austin',  'USA',     '2025-03-01'),
    ('Umbrella Ltd',  'Berlin',  'Germany', '2025-03-20');

INSERT INTO employees (name, manager_id, hire_date, salary) VALUES
    ('Dana Director', NULL, '2020-01-05', 9000),
    ('Mike Manager',  1,    '2021-06-01', 6500),
    ('Sara Seller',   2,    '2022-09-12', 4200),
    ('Tom Trader',    2,    '2023-02-20', 4000);

INSERT INTO orders (customer_id, employee_id, order_date, status) VALUES
    (1, 3, '2025-04-01', 'Shipped'),
    (1, 4, '2025-04-15', 'Pending'),
    (2, 3, '2025-04-18', 'Shipped'),
    (3, 4, '2025-05-02', 'Cancelled'),
    (4, 3, '2025-05-10', 'Shipped');

INSERT INTO order_items (order_id, product_id, quantity, unit_price) VALUES
    (1, 1, 10, 7.50), (1, 3, 5, 2.25),
    (2, 5, 2, 9.99),
    (3, 2, 8, 5.00), (3, 4, 20, 1.75),
    (4, 6, 1, 19.99),
    (5, 1, 4, 7.50), (5, 5, 3, 9.99);
```

> If you used `GENERATED ALWAYS AS IDENTITY` on PostgreSQL, the `INSERT`s above work because they
> don't supply identity columns. (If you ever need to insert explicit IDs, use `GENERATED BY
> DEFAULT AS IDENTITY` instead — covered in [Identity & Sequences](03-Modifying-Data-and-DDL/04.Identity-and-Sequences.md).)

## ➕ Extra tables (works on both engines)

Some chapters need something the sales tables don't have: a bank account to transfer money between, a
stock feed to merge, a table of articles to search. Run these two blocks as well, and those examples
work too.

```sql
-- Contact details (test values; a real shop should never store card numbers like this)
ALTER TABLE customers ADD email       VARCHAR(100);
ALTER TABLE customers ADD phone       VARCHAR(20);
ALTER TABLE customers ADD credit_card VARCHAR(19);

CREATE TABLE accounts (                       -- transactions, locking
    id      INT PRIMARY KEY,
    balance DECIMAL(10,2) NOT NULL CHECK (balance >= 0),
    version INT NOT NULL DEFAULT 1
);
CREATE TABLE stock (                          -- upsert, MERGE
    product_id INT PRIMARY KEY,
    quantity   INT NOT NULL CHECK (quantity >= 0)
);
CREATE TABLE stock_feed (                     -- the "new data" side of a MERGE
    product_id INT PRIMARY KEY,
    quantity   INT NOT NULL
);
CREATE TABLE daily_sales (                    -- window functions
    order_date  DATE PRIMARY KEY,
    total       DECIMAL(10,2) NOT NULL,
    order_count INT NOT NULL
);
CREATE TABLE sales (                          -- analytics; no primary key on purpose
    sale_date   DATE NOT NULL,
    region      VARCHAR(20) NOT NULL,
    category_id INT NOT NULL,
    total       DECIMAL(10,2) NOT NULL
);
CREATE TABLE archived_orders (                -- INSERT ... SELECT
    order_id    INT PRIMARY KEY,
    customer_id INT NOT NULL,
    order_date  DATE NOT NULL
);
CREATE TABLE articles (                       -- full-text search
    article_id INT NOT NULL,
    title      VARCHAR(200) NOT NULL,
    body       VARCHAR(4000) NOT NULL,
    CONSTRAINT pk_articles PRIMARY KEY (article_id)
);
```

```sql
UPDATE customers SET email = 'info@acme.example',    phone = '5551234', credit_card = '4111-1111-1111-1111' WHERE customer_id = 1;
UPDATE customers SET email = 'hello@globex.example', phone = '5555678', credit_card = '5500-0000-0000-0004' WHERE customer_id = 2;

INSERT INTO accounts (id, balance) VALUES (1, 500.00), (2, 100.00);
INSERT INTO stock      (product_id, quantity) VALUES (1, 120), (2, 80), (3, 300);
INSERT INTO stock_feed (product_id, quantity) VALUES (1, 90), (2, 80), (4, 500);

INSERT INTO daily_sales (order_date, total, order_count) VALUES
    ('2025-05-01', 120.00, 4), ('2025-05-02',  80.00, 2), ('2025-05-03',   0.00, 0),
    ('2025-05-04', 200.00, 5), ('2025-05-05', 150.00, 3), ('2025-05-06',  90.00, 3),
    ('2025-05-07', 210.00, 6), ('2025-05-08', 170.00, 4);

INSERT INTO sales (sale_date, region, category_id, total) VALUES
    ('2025-04-01', 'EU', 1, 75.00), ('2025-04-15', 'EU', 3, 19.98), ('2025-04-18', 'UK', 1, 40.00),
    ('2025-04-18', 'UK', 2, 35.00), ('2025-05-10', 'EU', 1, 30.00), ('2025-05-10', 'EU', 3, 29.97);

INSERT INTO articles (article_id, title, body) VALUES
    (1, 'Reading a query plan', 'How to read a query plan and find the slow step in a database.'),
    (2, 'Connection errors',    'What to do when an error closes the connection to the database.'),
    (3, 'Database performance', 'Good database performance starts with good indexes.');
```

> A few chapters change these tables on purpose (add a column, drop a constraint, partition a table).
> If an example says that something already exists, drop the database and run this page again. It takes
> a few seconds.

## ✅ Verify it loaded

```sql
SELECT COUNT(*) AS products  FROM products;    -- 6
SELECT COUNT(*) AS orders    FROM orders;      -- 5
SELECT COUNT(*) AS lineitems FROM order_items; -- 8
```

You're ready. Head to [00 — Foundations](00-Foundations/README.md).

---
▲ [Course home](README.md)
