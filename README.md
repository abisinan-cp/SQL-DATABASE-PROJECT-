# Gym Management Database (FIT_LIFE)

A MySQL relational database for managing a gym: membership plans, members, trainers, classes and class bookings.

**Author:** Abisinan.cp

## Database Structure

The `FIT_LIFE` database has 5 tables:

| Table | Purpose |
|---|---|
| `membership_plans` | Plan types, duration and price |
| `members` | Gym members and their chosen plan |
| `trainers` | Trainers and their specialization |
| `classes` | Scheduled classes and the trainer who teaches them |
| `bookings` | Which member booked which class, and whether they attended |

## Table Relationships

```
membership_plans ──(plan_id)──► members ──(member_id)──┐
trainers ──(trainer_id)──► classes ──(class_id)────────┴──► bookings
```

| Child column | References |
|---|---|
| `members.plan_id` | `membership_plans.plan_id` |
| `classes.trainer_id` | `trainers.trainer_id` |
| `bookings.member_id` | `members.member_id` |
| `bookings.class_id` | `classes.class_id` |

`bookings` is a junction table that handles the many-to-many relationship between members and classes.

## Concepts Used

- Primary keys with `AUTO_INCREMENT`
- Foreign keys for referential integrity
- `NOT NULL` and `UNIQUE` constraints
- `JOIN` queries across multiple tables

## How to Run

1. Run the script in MySQL Workbench.
2. Create tables in this order: `membership_plans`, `trainers`, `members`, `classes`, `bookings`. Parent tables must come before child tables.
3. Insert the sample data, then verify with `SHOW TABLES;`.

## Sample Query

Show each booking with the member, class and trainer names:

```sql
SELECT m.full_name, c.class_name, t.trainer_name, b.booking_date, b.attended
FROM bookings b
JOIN members m  ON b.member_id  = m.member_id
JOIN classes c  ON b.class_id   = c.class_id
JOIN trainers t ON c.trainer_id = t.trainer_id;
```

## Tools

MySQL, MySQL Workbench


<img width="533" height="356" alt="Screenshot 2026-11-24 193411" src="https://github.com/user-attachments/assets/4287ba0b-25ad-41e2-9fc9-e70ee96ef619" />

<div align="center">

# 🍕 Pizza Sales Analysis & 🏥 Clinic Database

**Abisinan CP** · Data Analyst student at Route Upskill Academy

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-025E8C?style=for-the-badge)

<img width="800" height="340" alt="sql-pro" src="https://github.com/user-attachments/assets/afd8f656-edda-4809-b3d9-d777af77daab" />

</div>

## 🍕 Pizza Place: Business Insights
📁 `Business_insights.sql`

15 business questions answered on the `pizza_place` database.

| Area | Questions |
|---|---|
| Headline numbers | Revenue, orders, pizzas sold, average order value, date range |
| Menu and pricing | Pizza types, price by size, price tiers |
| Sales performance | Top 5 pizzas, biggest orders, category and size revenue |
| Time trends | Month, weekday, hour, weekend vs weekday |
| Advanced | Order size groups, moving average over 7 trading days |

**SQL skills:** joins, aggregates, `GROUP BY`, `CASE`, subqueries, CTEs, window functions and date functions.

## 🏥 Clinic Database
📁 `doctor_and_patient_database_creation.sql`

| Table | Columns |
|---|---|
| doctors | doctor_id, doctor_name, specialty |
| patients | patient_id, patient_name, age |

**SQL skills:** creating a database and tables, primary keys, constraints and inserting data.

## 🚀 How to run
- **Clinic:** run the file in MySQL Workbench.
- **Pizza Place:** load the `pizza_place` database first, then run the queries (MySQL 8.0 or later).

## 📬 Connect
 · [LinkedIn](https://www.linkedin.com/in/abisinan-cp)· [Email](mailto:abisinan.cp@gmail.com)

