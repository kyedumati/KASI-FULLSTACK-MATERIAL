---
lesson: true
category: MySQL
short: CRUD
description: Create, read, update and delete rows with INSERT, SELECT, UPDATE and DELETE; column aliases, safe updates, foreign key protection, DELETE vs TRUNCATE vs DROP, and upserts.
---

# CRUD: Insert, Select, Update, Delete

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Insert one or many rows with `INSERT`
    - Read data with `SELECT`: chosen columns, all columns, aliases and simple filters
    - Change data safely with `UPDATE ... WHERE`
    - Remove data with `DELETE ... WHERE`, and understand how foreign keys protect related rows
    - Explain the difference between `DELETE`, `TRUNCATE` and `DROP`
    - Avoid the most dangerous mistake in SQL: forgetting `WHERE`

**Prerequisites:** [Creating Tables & Data Types](03-creating-tables.md). Make sure the [ksr_shop database](02-mysql-setup.md#loading-the-ksr_shop-database) is loaded and run `USE ksr_shop;`.

!!! info "Start from a fresh copy"
    This lesson **changes** the data in `ksr_shop`, and every output below assumes you started from a fresh copy. If you are repeating the lesson, or your results don't match, [reload `ksr_shop.sql`](02-mysql-setup.md#loading-the-ksr_shop-database) and start again from the top. Reloading takes a few seconds and you can do it as often as you like.

## What is CRUD?

Almost every feature of every application comes down to four operations on data:

| Operation | SQL | Example in an app |
|-----------|-----|-------------------|
| **C**reate | `INSERT` | Sign up, place an order, add a product |
| **R**ead | `SELECT` | View products, see order history, search |
| **U**pdate | `UPDATE` | Edit profile, change order status, restock |
| **D**elete | `DELETE` | Remove an item from the cart, delete an account |

!!! example "Real-life analogy: a contacts app"
    Adding a contact is **Create**, scrolling your contacts is **Read**, editing a number is **Update**, and removing someone is **Delete**. Your phone's contacts app is a CRUD app, and so are Instagram, Swiggy and banking apps, just with more tables.

If you have built or used a REST API, the four operations will look familiar: `POST` → `INSERT`, `GET` → `SELECT`, `PUT/PATCH` → `UPDATE`, `DELETE` → `DELETE`. If you haven't, skip this line; you'll meet it in the backend module.

## Create: INSERT

```{ .sql .no-run }
INSERT INTO table_name (column1, column2, ...)
VALUES (value1, value2, ...);
```

Add a new customer:

```sql
INSERT INTO customers (name, email, city, phone, joined_on)
VALUES ('Neha Gupta', 'neha@example.com', 'Jaipur', '9876500011', '2025-10-20');

SELECT * FROM customers WHERE email = 'neha@example.com';
```

```{ .text .output }
+----+------------+------------------+--------+------------+------------+
| id | name       | email            | city   | phone      | joined_on  |
+----+------------+------------------+--------+------------+------------+
| 11 | Neha Gupta | neha@example.com | Jaipur | 9876500011 | 2025-10-20 |
+----+------------+------------------+--------+------------+------------+
```

We didn't give an `id`. `AUTO_INCREMENT` assigned the next number. To see the id that was just generated (your backend needs this, for example to redirect to the new order's page):

```sql
INSERT INTO categories (name) VALUES ('Beauty');
SELECT LAST_INSERT_ID();
```

```{ .text .output }
+------------------+
| LAST_INSERT_ID() |
+------------------+
|                7 |
+------------------+
```

### Inserting several rows at once

```sql
INSERT INTO products (name, category_id, brand, price, stock, rating, added_on)
VALUES
    ('Lipstick',      7, 'Lakme',   599.00, 120, 4.1, '2025-10-21'),
    ('Face Wash',     7, 'Himalaya', 199.00, 300, 4.3, '2025-10-21'),
    ('Steel Bottle',  4, 'Milton',  749.00,  90, 4.5, '2025-10-22');

SELECT id, name, brand, price FROM products WHERE id > 15;
```

```{ .text .output }
+----+--------------+----------+--------+
| id | name         | brand    | price  |
+----+--------------+----------+--------+
| 16 | Lipstick     | Lakme    | 599.00 |
| 17 | Face Wash    | Himalaya | 199.00 |
| 18 | Steel Bottle | Milton   | 749.00 |
+----+--------------+----------+--------+
```

One multi-row `INSERT` is much faster than many single inserts, which matters when importing thousands of rows. After a multi-row insert, `LAST_INSERT_ID()` returns the id of the **first** new row (16 here), not the last.

### Leaving a column out

You don't have to give a value for every column. Sameer hasn't shared a phone number, so leave `phone` out of both lists:

```sql
INSERT INTO customers (name, email, city, joined_on)
VALUES ('Sameer Khan', 'sameer@example.com', 'Lucknow', '2025-10-21');

SELECT id, name, city, phone FROM customers WHERE email = 'sameer@example.com';
```

```{ .text .output }
+----+-------------+---------+-------+
| id | name        | city    | phone |
+----+-------------+---------+-------+
| 12 | Sameer Khan | Lucknow | NULL  |
+----+-------------+---------+-------+
```

A column you leave out gets its `DEFAULT` value, or `NULL` if it has no default. That only works when the column allows it: leave out `city`, which is `NOT NULL` with no default, and MySQL rejects the row.

!!! tip "Always list the columns"
    `INSERT INTO customers VALUES (...)` without a column list also works, but it depends on the exact column **order** and count, so it breaks the moment someone adds a column. Always name the columns.

!!! mistake "Common Mistake: double quotes and value count"
    - Strings and dates use **single quotes**: `'Pune'`, `'2025-10-20'`. (MySQL often accepts double quotes too, but standard SQL and other databases treat `"..."` as a column name.)
    - The number of values must match the number of columns:

    ```sql
    INSERT INTO categories (name) VALUES ('Garden', 'Pets');
    ```

    ```{ .text .output }
    ERROR 1136 (21S01): Column count doesn't match value count at row 1
    ```

## Read: SELECT

`SELECT` reads data without changing it. It's by far the most-used SQL command.

### Specific columns

```sql
SELECT name, city FROM customers;
```

```{ .text .output }
+--------------+-----------+
| name         | city      |
+--------------+-----------+
| Asha Reddy   | Hyderabad |
| Ravi Kumar   | Bangalore |
| Kiran Rao    | Hyderabad |
| Meena Iyer   | Chennai   |
| Arjun Singh  | Delhi     |
| Divya Nair   | Kochi     |
| Rahul Verma  | Pune      |
| Sneha Patil  | Pune      |
| Vikram Joshi | Mumbai    |
| Priya Sharma | Bangalore |
| Neha Gupta   | Jaipur    |
| Sameer Khan  | Lucknow   |
+--------------+-----------+
```

### All columns

```{ .sql .no-run }
SELECT * FROM customers;
```

`*` means "every column". It's handy for exploring, but in application code always list the columns you need: it's faster, uses less network, and doesn't break when columns are added.

### Column aliases and calculated columns

`AS` gives a column a friendlier name. You can also calculate new columns on the fly:

```sql
SELECT
    name                 AS product,
    price,
    stock,
    price * stock        AS stock_value,
    price * 0.18         AS gst_amount
FROM products
WHERE category_id = 1;
```

```{ .text .output }
+--------------------+----------+-------+-------------+------------+
| product            | price    | stock | stock_value | gst_amount |
+--------------------+----------+-------+-------------+------------+
| iPhone 15          | 79999.00 |    25 |  1999975.00 | 14399.8200 |
| Galaxy S24         | 74999.00 |    30 |  2249970.00 | 13499.8200 |
| Airdopes 141       |  1299.00 |   200 |   259800.00 |   233.8200 |
| Inspiron 15 Laptop | 58999.00 |    12 |   707988.00 | 10619.8200 |
| USB-C Cable        |   299.00 |   500 |   149500.00 |    53.8200 |
+--------------------+----------+-------+-------------+------------+
```

The table isn't changed; `stock_value` and `gst_amount` exist only in the result.

### Filtering rows with WHERE

```sql
SELECT id, name, city FROM customers WHERE city = 'Pune';
```

```{ .text .output }
+----+-------------+------+
| id | name        | city |
+----+-------------+------+
|  7 | Rahul Verma | Pune |
|  8 | Sneha Patil | Pune |
+----+-------------+------+
```

```sql
SELECT name, price FROM products WHERE price < 1000;
```

```{ .text .output }
+----------------+--------+
| name           | price  |
+----------------+--------+
| USB-C Cable    | 299.00 |
| Cotton T-Shirt | 799.00 |
| Atomic Habits  | 499.00 |
| Wings of Fire  | 350.00 |
| Yoga Mat       | 999.00 |
| Lipstick       | 599.00 |
| Face Wash      | 199.00 |
| Steel Bottle   | 749.00 |
+----------------+--------+
```

You'll master filtering (`AND`, `OR`, `LIKE`, `IN`, `BETWEEN`, `NULL`) and sorting in the next lesson.

!!! info "SQL keywords are case-insensitive"
    `SELECT`, `select` and `Select` all work. The convention is UPPERCASE keywords and lowercase table and column names, which makes queries easier to read. String comparisons in MySQL are case-insensitive by default too: `WHERE city = 'pune'` matches `'Pune'`.

## Update: UPDATE

```{ .sql .no-run }
UPDATE table_name
SET column1 = value1, column2 = value2
WHERE condition;
```

!!! info "Workbench users: safe update mode"
    MySQL Workbench turns on **safe update mode** by default. It blocks any `UPDATE` or `DELETE` whose `WHERE` doesn't use a key column such as `id`, and shows `Error Code: 1175. You are using safe update mode...`. It exists to stop you changing every row by accident, so keep it on.

    The examples in this lesson filter on key columns, so they run as they are. If a statement of your own is blocked and you are sure it is correct, switch the mode off for that statement and straight back on:

    ```{ .sql .no-run }
    SET SQL_SAFE_UPDATES = 0;
    -- your UPDATE or DELETE here
    SET SQL_SAFE_UPDATES = 1;
    ```

    The `mysql` command line has no safe update mode by default.

Kiran finally added a phone number:

```sql
UPDATE customers
SET phone = '9876500003'
WHERE id = 3;

SELECT id, name, phone FROM customers WHERE id = 3;
```

```{ .text .output }
+----+-----------+------------+
| id | name      | phone      |
+----+-----------+------------+
|  3 | Kiran Rao | 9876500003 |
+----+-----------+------------+
```

### Read the result message

An `UPDATE` doesn't show you rows. It shows a short message, and reading it is how you know the statement did what you meant. Right after the `UPDATE` above, the command line printed:

```{ .text .output }
Query OK, 1 row affected (0.01 sec)
Rows matched: 1  Changed: 1  Warnings: 0
```

`Rows matched` is how many rows the `WHERE` found. `Changed` is how many actually got a new value. The time will differ on your machine, and Workbench shows the same numbers in its **Output** panel at the bottom.

Now watch what a wrong `WHERE` looks like. There is no customer 300:

```{ .sql .no-run }
UPDATE customers
SET phone = '9876500003'
WHERE id = 300;
```

```{ .text .output }
Query OK, 0 rows affected (0.00 sec)
Rows matched: 0  Changed: 0  Warnings: 0
```

**There is no error.** MySQL did exactly what you asked: it updated every row with `id = 300`, and there were none. When an update "doesn't work", `Rows matched: 0` is the first thing to look for.

Update several columns, and use the column's current value in the calculation. Here we restock Wings of Fire (product 10) and raise its price by 10%:

```sql
UPDATE products
SET stock = stock + 50,
    price = price * 1.10
WHERE id = 10;

SELECT name, price, stock FROM products WHERE id = 10;
```

```{ .text .output }
+---------------+--------+-------+
| name          | price  | stock |
+---------------+--------+-------+
| Wings of Fire | 385.00 |    50 |
+---------------+--------+-------+
```

One `UPDATE` changes **every** row its `WHERE` matches. Here we mark all of Asha's shipped orders as delivered.

!!! question "Predict first: how many rows will change?"
    Asha is customer 1. Before you run the `UPDATE`, run a `SELECT` with the **same** `WHERE`:

    ```{ .sql .no-run }
    SELECT id, status FROM orders WHERE customer_id = 1 AND status = 'shipped';
    ```

    Count the rows it returns. That is how many rows the `UPDATE` will change, and the result message should say the same number.

Now the update:

```sql
UPDATE orders
SET status = 'delivered'
WHERE customer_id = 1 AND status = 'shipped';

SELECT id, customer_id, status FROM orders WHERE customer_id = 1;
```

```{ .text .output }
+----+-------------+-----------+
| id | customer_id | status    |
+----+-------------+-----------+
|  1 |           1 | delivered |
|  3 |           1 | delivered |
| 10 |           1 | delivered |
+----+-------------+-----------+
```

Asha has three orders, but only order 10 was `shipped`, so the message said `Rows matched: 1  Changed: 1`. Orders 1 and 3 were already delivered and were not touched.

!!! danger "Never forget WHERE"
    ```{ .sql .no-run }
    UPDATE products SET price = 99;
    ```

    Without `WHERE`, **every row** in the table is updated: all 18 products now cost ₹99. There is no undo button. Before running an `UPDATE` or `DELETE`, run the same `WHERE` with a `SELECT` first to see exactly which rows will be affected:

    ```{ .sql .no-run }
    SELECT * FROM products WHERE id = 10;   -- check first
    UPDATE products SET price = 385 WHERE id = 10;
    ```

    This is the mistake Workbench's safe update mode blocks. The command line does not protect you.

## Delete: DELETE

```{ .sql .no-run }
DELETE FROM table_name WHERE condition;
```

Let's try to remove the Beauty category we added earlier. First check what we're about to delete:

```sql
SELECT * FROM categories WHERE name = 'Beauty';
```

```{ .text .output }
+----+--------+
| id | name   |
+----+--------+
|  7 | Beauty |
+----+--------+
```

The Beauty category now has products (Lipstick and Face Wash), so deleting it would leave those products pointing at nothing. MySQL refuses:

```sql
DELETE FROM categories WHERE name = 'Beauty';
```

```{ .text .output }
ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails (`ksr_shop`.`products`, CONSTRAINT `products_ibfk_1` FOREIGN KEY (`category_id`) REFERENCES `categories` (`id`))
```

This is a **foreign key** protecting your data. The category is the **parent** row, and the products that point to it through `category_id` are its **child** rows. You can't delete a parent while children still reference it. Delete or reassign the children first:

```sql
DELETE FROM products WHERE category_id = 7;
DELETE FROM categories WHERE name = 'Beauty';

SELECT * FROM categories;
```

```{ .text .output }
+----+----------------+
| id | name           |
+----+----------------+
|  3 | Books          |
|  1 | Electronics    |
|  2 | Fashion        |
|  4 | Home & Kitchen |
|  5 | Sports         |
|  6 | Toys           |
+----+----------------+
```

!!! info "Why is this list in alphabetical order, not by id?"
    Without `ORDER BY`, **MySQL doesn't guarantee any order**. Here it happened to read the rows through the `UNIQUE` index on `name`, so they came back alphabetically. Never rely on the "natural" order of rows. When order matters, always say so with `ORDER BY`, as you'll learn in the next lesson.

Some relationships are set up to delete children automatically with `ON DELETE CASCADE`. In ksr_shop, deleting an **order** also deletes its **order_items**. (`COUNT(*)` counts the rows that match; you'll learn it properly in [Aggregations](06-aggregations-group-by.md).)

```sql
SELECT COUNT(*) AS items_before FROM order_items WHERE order_id = 12;
DELETE FROM orders WHERE id = 12;
SELECT COUNT(*) AS items_after FROM order_items WHERE order_id = 12;
```

```{ .text .output }
+--------------+
| items_before |
+--------------+
|            1 |
+--------------+
+-------------+
| items_after |
+-------------+
|           0 |
+-------------+
```

You'll design these rules yourself in [Database Design](08-database-design.md).

!!! realworld "In Real Projects"
    Many companies **never actually delete** important records like customers or orders. Instead they do a **soft delete**: add a column such as `is_deleted BOOLEAN DEFAULT FALSE` or `deleted_at DATETIME`, and "deleting" just sets it with an `UPDATE`. The data stays available for audits, refunds and analytics, and can be restored if a user deletes something by mistake.

### DELETE vs TRUNCATE vs DROP

You have now used all three commands that remove things: `TRUNCATE` and `DROP` in the [previous lesson](03-creating-tables.md#removing-data-and-tables-truncate-and-drop), and `DELETE` here. Interviewers love asking how they differ.

| | `DELETE FROM t WHERE ...` | `TRUNCATE TABLE t` | `DROP TABLE t` |
|---|---|---|---|
| **Category** | DML | DDL | DDL |
| **Removes** | The rows that match | **All** rows | The whole table |
| **`WHERE` allowed?** | ✅ | ❌ | ❌ |
| **Table still exists?** | ✅ | ✅ (empty) | ❌ |
| **AUTO_INCREMENT** | Continues | Restarts at 1 | Gone |
| **Can be rolled back?** | ✅ inside a transaction | ❌ | ❌ |

Don't take the table on trust. See it on a small throwaway table:

```sql
CREATE TABLE demo_notes (
    id   INT PRIMARY KEY AUTO_INCREMENT,
    note VARCHAR(50) NOT NULL
);

INSERT INTO demo_notes (note) VALUES ('first'), ('second'), ('third');
```

**`DELETE`** removes the row you choose, and the id counter carries on:

```sql
DELETE FROM demo_notes WHERE id = 3;
INSERT INTO demo_notes (note) VALUES ('fourth');

SELECT * FROM demo_notes;
```

```{ .text .output }
+----+--------+
| id | note   |
+----+--------+
|  1 | first  |
|  2 | second |
|  4 | fourth |
+----+--------+
```

The new row got `id` 4, not 3. A deleted id is never reused.

**`TRUNCATE`** removes every row, and the counter starts again:

```sql
TRUNCATE TABLE demo_notes;
INSERT INTO demo_notes (note) VALUES ('fresh start');

SELECT * FROM demo_notes;
```

```{ .text .output }
+----+-------------+
| id | note        |
+----+-------------+
|  1 | fresh start |
+----+-------------+
```

**`DROP`** removes the table itself:

```sql
DROP TABLE demo_notes;
SELECT * FROM demo_notes;
```

```{ .text .output }
ERROR 1146 (42S02): Table 'ksr_shop.demo_notes' doesn't exist
```

The last row of the comparison, "Can be rolled back?", needs transactions, so it has to wait. [Transactions, Indexes & Users](12-transactions-indexes-users.md) explains why a `DELETE` can be undone and a `TRUNCATE` cannot.

## Going Further: Upsert (Insert or Update)

*This section is optional. If this is your first time through the lesson, skip to [Common Mistakes](#common-mistakes) and come back later.*

A common need: *"insert this row, but if it already exists, update it instead"*. MySQL does this with `ON DUPLICATE KEY UPDATE`, which kicks in when an insert would break a `PRIMARY KEY` or `UNIQUE` constraint:

```sql
INSERT INTO customers (name, email, city, phone, joined_on)
VALUES ('Ravi Kumar', 'ravi@example.com', 'Hyderabad', '9876500002', '2024-03-22') AS new
ON DUPLICATE KEY UPDATE city = new.city;

SELECT id, name, email, city FROM customers WHERE email = 'ravi@example.com';
```

```{ .text .output }
+----+------------+------------------+-----------+
| id | name       | email            | city      |
+----+------------+------------------+-----------+
|  2 | Ravi Kumar | ravi@example.com | Hyderabad |
+----+------------+------------------+-----------+
```

Ravi's email already existed, so instead of failing with a duplicate error, MySQL updated his city. `AS new` names the row we tried to insert, so `new.city` means "the city from that row". (Older tutorials write `VALUES(city)`, which still works but is deprecated in MySQL 8.)

## Common Mistakes

| Mistake | Error / Result | Fix |
|---------|---------------|-----|
| `UPDATE` / `DELETE` without `WHERE` | Every row changed or deleted | Always write `WHERE`; test it with `SELECT` first |
| Column count ≠ value count | `ERROR 1136 (21S01): Column count doesn't match value count at row 1` | Match the lists |
| Unknown column name | `ERROR 1054 (42S22): Unknown column '...' in 'field list'` | Check spelling with `DESCRIBE` |
| Text without quotes: `WHERE city = Pune` | `ERROR 1054: Unknown column 'Pune'` | `'Pune'` |
| Deleting a parent row that has children | `ERROR 1451 (23000): Cannot delete or update a parent row: a foreign key constraint fails` | Delete or reassign the children first, or use `ON DELETE CASCADE` deliberately |
| Inserting a child with a non-existent parent | `ERROR 1452 (23000): Cannot add or update a child row: a foreign key constraint fails` | Insert the parent first; use a valid id |
| Expecting a `SELECT` alias to be saved | Aliases and calculated columns exist only in the result | Use `ALTER TABLE` + `UPDATE` to store data |
| `= NULL` in WHERE | Matches nothing | Use `IS NULL` (next lesson) |
| An `UPDATE` that "does nothing" | `Rows matched: 0`, no error | The `WHERE` found no rows; check it with a `SELECT` |
| `Error Code: 1175` in Workbench | Safe update mode blocked a `WHERE` without a key column | Filter on a key such as `id`, or switch the mode off for that one statement |

## Practice Exercises

Use `ksr_shop`. Reset it any time by re-running `ksr_shop.sql`.

**Easy**

1. Insert yourself as a customer (use your own name, a made-up email, your city and today's date).
2. Select only the `name`, `brand` and `price` of all products.
3. Select products with fewer than 20 items in stock.

**Medium**

4. Insert three new products in the Books category in a single `INSERT`.
5. Show each product's name, price and a column `discounted_price` with 15% off. Give it a clear alias.
6. Increase the salary of every employee in the Support department by ₹5,000. Run a `SELECT` before and after.

**Challenge**

7. A customer wants to close their account. Write the statements to delete customer **Divya Nair** (id 6) and explain the error you get. Then write a **soft delete** version instead: add a `deleted_at DATETIME` column to `customers`, set it for Divya, and write a query that lists only active customers.

??? success "Solutions (click to expand)"

    ```{ .sql .no-run }
    -- 1
    INSERT INTO customers (name, email, city, phone, joined_on)
    VALUES ('Your Name', 'you@example.com', 'Hyderabad', '9000000000', '2026-10-31');

    -- 2
    SELECT name, brand, price FROM products;

    -- 3
    SELECT name, stock FROM products WHERE stock < 20;

    -- 4
    INSERT INTO products (name, category_id, brand, price, stock, rating, added_on) VALUES
        ('Clean Code',         3, 'Pearson',  899.00, 40, 4.6, '2026-10-31'),
        ('The Alchemist',      3, 'Harper',   299.00, 70, 4.5, '2026-10-31'),
        ('Ikigai',             3, 'Penguin',  350.00, 55, 4.4, '2026-10-31');

    -- 5
    SELECT name, price, price * 0.85 AS discounted_price FROM products;

    -- 6
    SELECT name, salary FROM employees WHERE department = 'Support';
    UPDATE employees SET salary = salary + 5000 WHERE department = 'Support';
    SELECT name, salary FROM employees WHERE department = 'Support';
    -- Workbench: `department` is not a key column, so safe update mode blocks this
    -- with Error 1175. The SELECT showed exactly which rows will change, so run
    -- SET SQL_SAFE_UPDATES = 0; before the UPDATE and SET SQL_SAFE_UPDATES = 1; after.

    -- 7
    DELETE FROM customers WHERE id = 6;
    -- ERROR 1451: Divya has an order (order 8) referencing her, so the FK blocks the delete

    ALTER TABLE customers ADD COLUMN deleted_at DATETIME NULL;
    UPDATE customers SET deleted_at = NOW() WHERE id = 6;
    SELECT id, name FROM customers WHERE deleted_at IS NULL;
    ```

!!! note "Mini Assignment"
    In `ksr_practice`, build a **to-do app** table: `tasks (id, title, priority ENUM('low','medium','high'), is_done BOOLEAN DEFAULT FALSE, due_date DATE, created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP)`. Write the SQL for every feature of the app: add a task, list all tasks, list pending high-priority tasks, mark a task done, rename a task, delete completed tasks, and "undo" a completion. Save all statements in a `todo.sql` file.

## Interview Questions

!!! interview "1. What does CRUD stand for and which SQL commands map to it?"
    Create → `INSERT`, Read → `SELECT`, Update → `UPDATE`, Delete → `DELETE`. In REST APIs these typically correspond to POST, GET, PUT/PATCH and DELETE.

!!! interview "2. What happens if you run UPDATE or DELETE without a WHERE clause?"
    It applies to every row in the table. All rows get updated or deleted, and outside a transaction it can't be undone. That's why you should test the `WHERE` with a `SELECT` first, and why Workbench's safe update mode exists.

!!! interview "3. Why should you avoid `SELECT *` in application code?"
    It fetches unnecessary columns (more I/O and network), can expose sensitive columns, prevents some index-only optimisations, and code that depends on column positions can break when the table changes. Select only the columns you need.

!!! interview "4. How do you get the id of the row you just inserted?"
    `SELECT LAST_INSERT_ID();` returns the last AUTO_INCREMENT value generated in the current connection. Database drivers expose it too: `cursor.lastrowid` in Python, `getGeneratedKeys()` in JDBC.

!!! interview "5. What is a soft delete and why use it?"
    Marking a row as deleted (for example `deleted_at = NOW()` or `is_deleted = 1`) instead of physically removing it. It preserves history for audits and analytics, allows recovery, and avoids breaking foreign key relationships. Queries must then filter out soft-deleted rows.

!!! interview "6. What is the difference between DELETE, TRUNCATE and DROP?"
    `DELETE` (DML) removes selected rows with `WHERE`, can be rolled back inside a transaction, and doesn't reset AUTO_INCREMENT. `TRUNCATE` (DDL) removes all rows quickly, can't be rolled back, and resets AUTO_INCREMENT. `DROP` (DDL) removes the entire table, structure and data.

!!! interview "Scenario: a teammate ran `UPDATE orders SET status = 'cancelled'` in production by mistake. What should happen next, and how do you prevent it?"
    Stop further writes if possible and restore the affected data from the latest backup or binary logs (point-in-time recovery). Prevention: never run ad-hoc DML on production without review; use transactions (`START TRANSACTION`, check, then `COMMIT`); keep safe update mode on; give developers read-only production access; and make changes through tested scripts or migrations.

## Summary

| Operation | Syntax |
|-----------|--------|
| Insert one | `INSERT INTO t (c1, c2) VALUES (v1, v2);` |
| Insert many | `INSERT INTO t (c1, c2) VALUES (...), (...), (...);` |
| New id | `SELECT LAST_INSERT_ID();` |
| Read | `SELECT c1, c2 FROM t WHERE ...;` · `AS` for aliases · calculated columns |
| Update | `UPDATE t SET c1 = v1, c2 = c2 + 1 WHERE ...;` |
| Check the result | Read `Rows matched` and `Changed`; `Rows matched: 0` means the `WHERE` found nothing |
| Delete | `DELETE FROM t WHERE ...;` |
| Remove | `DELETE` chosen rows · `TRUNCATE` all rows · `DROP` the table |
| Upsert | `INSERT ... VALUES (...) AS new ON DUPLICATE KEY UPDATE c = new.c;` |
| Safety | `SELECT` with the same `WHERE` first; foreign keys block orphan rows; consider soft deletes |

**Next lesson:** [Filtering, Sorting & Pagination](05-filtering-sorting.md), finding exactly the rows you need.
