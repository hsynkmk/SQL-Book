# Module 17 — Challenges

> 24 questions with a small database of their own. Read the task, look at the expected result, and write the query **before** you open the solution.

You learn SQL by getting stuck and finding the way out. Each challenge gives you the task, the exact result, a hint,
a full solution, and the reason why it works.

## Contents

| # | Level | Challenges | You practise |
|---|-------|---|---------|
| 01 | [Easy](01.Easy.md) | 1–8 | joins, missing rows, NULL, counting, `HAVING` |
| 02 | [Medium](02.Medium.md) | 9–17 | window functions, streaks, "all of them", recursion |
| 03 | [Hard](03.Hard.md) | 18–24 | overlapping periods, cohorts, waiting lists, pro-rata money |

## 🧭 How to work with them

1. Set a timer: 10 minutes for easy, 20 for medium, 40 for hard ones.
2. Compare your result with the expected one, **row by row**. A result that is nearly right is wrong.
3. Stuck? Open the hint, not the solution.
4. Solved? Read the solution anyway. Yours may be better, or may break with a tie or a `NULL`.
5. Do the ones you couldn't solve again after a week.

## 🏋️ The database: a small gym

```mermaid
erDiagram
    members     ||--o{ memberships : "signs up for"
    members     ||--o{ bookings : makes
    members     ||--o{ visits : "comes in"
    members     ||--o{ payments : pays
    members     |o--o{ members : refers
    trainers    ||--o{ classes : teaches
    classes     ||--o{ bookings : has

    members     { int member_id PK  string name  string city  date joined_on  int referred_by FK }
    trainers    { int trainer_id PK  string name }
    classes     { int class_id PK  string title  int trainer_id FK  date held_on  int start_hour  int hours  int capacity }
    bookings    { int booking_id PK  int class_id FK  int member_id FK  date booked_on  string status }
    visits      { int member_id PK  date visit_date PK }
    memberships { int member_id PK  date start_date PK  date end_date  decimal monthly_fee }
    payments    { int payment_id PK  int member_id FK  date paid_on  decimal amount }
```

- `bookings.status` is `attended`, `missed` or `cancelled`. A cancelled booking gives its place back.
- `memberships.end_date` is the **last valid day**.
- For questions about "today", use **31 March 2026**.

The script runs on both engines. Use a new database, or the sample database; no names clash.

```sql
CREATE TABLE members (
    member_id   INT         NOT NULL PRIMARY KEY,
    name        VARCHAR(30) NOT NULL,
    city        VARCHAR(30) NULL,
    joined_on   DATE        NOT NULL,
    referred_by INT         NULL REFERENCES members (member_id)
);
CREATE TABLE trainers (
    trainer_id INT NOT NULL PRIMARY KEY,
    name       VARCHAR(30) NOT NULL
);
CREATE TABLE classes (
    class_id   INT         NOT NULL PRIMARY KEY,
    title      VARCHAR(30) NOT NULL,
    trainer_id INT         NOT NULL REFERENCES trainers (trainer_id),
    held_on    DATE        NOT NULL,
    start_hour INT         NOT NULL,
    hours      INT         NOT NULL,
    capacity   INT         NOT NULL
);
CREATE TABLE bookings (
    booking_id INT         NOT NULL PRIMARY KEY,
    class_id   INT         NOT NULL REFERENCES classes (class_id),
    member_id  INT         NOT NULL REFERENCES members (member_id),
    booked_on  DATE        NOT NULL,
    status     VARCHAR(10) NOT NULL
);
CREATE TABLE visits (
    member_id  INT  NOT NULL REFERENCES members (member_id),
    visit_date DATE NOT NULL,
    PRIMARY KEY (member_id, visit_date)
);
CREATE TABLE memberships (
    member_id   INT          NOT NULL REFERENCES members (member_id),
    start_date  DATE         NOT NULL,
    end_date    DATE         NOT NULL,
    monthly_fee DECIMAL(8,2) NOT NULL,
    PRIMARY KEY (member_id, start_date)
);
CREATE TABLE payments (
    payment_id INT          NOT NULL PRIMARY KEY,
    member_id  INT          NOT NULL REFERENCES members (member_id),
    paid_on    DATE         NOT NULL,
    amount     DECIMAL(8,2) NOT NULL
);

INSERT INTO members (member_id, name, city, joined_on, referred_by) VALUES
    (1, 'Aylin',  'Ankara', '2026-01-02', NULL),
    (2, 'Bruno',  'Ankara', '2026-01-05', 1),
    (3, 'Chloe',  'Izmir',  '2026-01-20', 1),
    (4, 'Deniz',  NULL,     '2026-01-28', 3),
    (5, 'Emeka',  'Izmir',  '2026-02-03', NULL),
    (6, 'Farah',  'Ankara', '2026-02-14', 4),
    (7, 'Goran',  'Bursa',  '2026-02-25', 5),
    (8, 'Hanna',  NULL,     '2026-03-10', NULL);

INSERT INTO trainers (trainer_id, name) VALUES (1, 'Irem'), (2, 'Jonas'), (3, 'Kemal'), (4, 'Lucia');

INSERT INTO classes (class_id, title, trainer_id, held_on, start_hour, hours, capacity) VALUES
    (1, 'Yoga',    1, '2026-02-02', 18, 1, 3),
    (2, 'Boxing',  2, '2026-02-04', 18, 2, 2),
    (3, 'Yoga',    1, '2026-02-16', 18, 1, 3),
    (4, 'Cycling', 3, '2026-02-16', 18, 2, 4),
    (5, 'Boxing',  2, '2026-03-04', 18, 2, 2),
    (6, 'Yoga',    1, '2026-03-09', 18, 1, 3),
    (7, 'Cycling', 3, '2026-03-09', 19, 1, 4),
    (8, 'Pilates', 1, '2026-03-20', 10, 1, 5);

INSERT INTO bookings (booking_id, class_id, member_id, booked_on, status) VALUES
    ( 1, 1, 1, '2026-01-25', 'attended'),
    ( 2, 1, 2, '2026-01-26', 'attended'),
    ( 3, 1, 3, '2026-01-26', 'missed'),
    ( 4, 2, 2, '2026-01-28', 'attended'),
    ( 5, 2, 1, '2026-01-29', 'cancelled'),
    ( 6, 2, 3, '2026-01-30', 'attended'),
    ( 7, 2, 4, '2026-02-01', 'missed'),
    ( 8, 3, 1, '2026-02-05', 'attended'),
    ( 9, 3, 3, '2026-02-06', 'attended'),
    (10, 4, 1, '2026-02-06', 'missed'),
    (11, 4, 5, '2026-02-08', 'attended'),
    (12, 4, 2, '2026-02-10', 'attended'),
    (13, 5, 5, '2026-02-20', 'cancelled'),
    (14, 5, 6, '2026-02-21', 'attended'),
    (15, 5, 2, '2026-02-22', 'attended'),
    (16, 5, 3, '2026-02-23', 'attended'),
    (17, 6, 1, '2026-03-01', 'attended'),
    (18, 6, 3, '2026-03-02', 'attended'),
    (19, 6, 6, '2026-03-03', 'cancelled'),
    (20, 7, 1, '2026-03-02', 'attended'),
    (21, 7, 5, '2026-03-05', 'missed');

INSERT INTO visits (member_id, visit_date) VALUES
    (1, '2026-01-05'), (1, '2026-01-06'), (1, '2026-01-07'), (1, '2026-02-02'), (1, '2026-02-16'),
    (1, '2026-03-09'), (1, '2026-03-10'),
    (2, '2026-01-10'), (2, '2026-02-02'), (2, '2026-02-04'), (2, '2026-02-16'), (2, '2026-03-04'),
    (3, '2026-01-30'), (3, '2026-01-31'), (3, '2026-02-01'), (3, '2026-02-02'), (3, '2026-02-04'),
    (3, '2026-02-16'), (3, '2026-03-04'), (3, '2026-03-09'),
    (4, '2026-01-29'),
    (5, '2026-02-10'), (5, '2026-02-16'), (5, '2026-02-17'),
    (6, '2026-02-15'), (6, '2026-03-04'), (6, '2026-03-28'), (6, '2026-03-29'), (6, '2026-03-30');

INSERT INTO memberships (member_id, start_date, end_date, monthly_fee) VALUES
    (1, '2026-01-01', '2026-01-31', 40.00),
    (1, '2026-02-01', '2026-04-30', 35.00),
    (2, '2026-01-05', '2026-02-28', 40.00),
    (2, '2026-02-20', '2026-03-31', 30.00),
    (3, '2026-01-20', '2026-02-10', 40.00),
    (3, '2026-02-25', '2026-03-31', 40.00),
    (4, '2026-01-28', '2026-02-27', 40.00),
    (5, '2026-02-03', '2026-03-02', 40.00),
    (6, '2026-02-14', '2026-05-13', 35.00);

INSERT INTO payments (payment_id, member_id, paid_on, amount) VALUES
    ( 1, 1, '2026-01-02', 40.00),
    ( 2, 2, '2026-01-05', 40.00),
    ( 3, 3, '2026-01-20', 40.00),
    ( 4, 4, '2026-01-28', 40.00),
    ( 5, 1, '2026-02-01', 35.00),
    ( 6, 5, '2026-02-03', 40.00),
    ( 7, 5, '2026-02-04', 40.00),
    ( 8, 2, '2026-02-05', 40.00),
    ( 9, 6, '2026-02-14', 35.00),
    (10, 3, '2026-02-25', 40.00),
    (11, 1, '2026-03-01', 35.00),
    (12, 2, '2026-03-01', 30.00),
    (13, 6, '2026-03-14', 35.00),
    (14, 6, '2026-03-16', 35.00);
```

---
◀ Prev: [16 — Performance in Practice](../16-Performance-in-Practice/README.md) · ▲ [Course home](../README.md)
