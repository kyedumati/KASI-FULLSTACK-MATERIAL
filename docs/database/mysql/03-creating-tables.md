---
lesson: true
category: MySQL
short: Tables
sql_db: ksr_practice
description: SQL command categories, CREATE TABLE, MySQL data types, constraints (PRIMARY KEY, NOT NULL, UNIQUE, DEFAULT, CHECK), ALTER TABLE, TRUNCATE and DROP.
---

# Creating Tables & Data Types

!!! abstract "Learning Objectives"
    By the end of this lesson, you can:

    - Place any SQL command in its category: DDL, DML, DQL, TCL or DCL
    - Create tables with `CREATE TABLE` and inspect them with `DESCRIBE`
    - Choose the right data type for each column (especially money and dates)
    - Protect data with constraints: `PRIMARY KEY`, `AUTO_INCREMENT`, `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`
    - Change tables with `ALTER TABLE` and remove them with `TRUNCATE` and `DROP`

**Prerequisites:** [MySQL Setup & First Database](02-mysql-setup.md)

!!! info "Practice database for this lesson"
    In this lesson you create tables **from scratch**, so work in a separate empty database:

    ```{ .sql .no-run }
    CREATE DATABASE ksr_practice;
    USE ksr_practice;
    ```

    Run `CREATE DATABASE` only once. Every time you come back to this lesson (after closing the terminal or Workbench), run `USE ksr_practice;` again first. If you forget, you'll see `No database selected` or `Table doesn't exist`.

## SQL Command Categories

**SQL** (Structured Query Language) is the language for talking to relational databases. It's **declarative**: you describe **what** you want (*"customers from Pune"*), and the database figures out **how** to get it. You don't write loops as you would in Python or Java.

SQL commands fall into five groups:

| Category | Full form | Purpose | Commands |
|----------|-----------|---------|----------|
| **DDL** | Data Definition Language | Define structure | `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME` |
| **DML** | Data Manipulation Language | Change data | `INSERT`, `UPDATE`, `DELETE` |
| **DQL** | Data Query Language | Read data | `SELECT` |
| **TCL** | Transaction Control Language | Group changes safely | `START TRANSACTION`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |
| **DCL** | Data Control Language | Permissions | `GRANT`, `REVOKE` |

!!! example "Real-life analogy: building a library"
    **DDL** builds the shelves (structure). **DML** puts books on, swaps or removes them (data). **DQL** finds books. **TCL** makes sure a batch of changes happens completely or not at all. **DCL** decides who has a library card.

!!! warning "DDL commits automatically"
    In MySQL, DDL statements (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`) are saved **immediately and permanently**; they can't be undone with `ROLLBACK`. DML changes inside a transaction can be rolled back. You'll see this in the [Transactions](12-transactions-indexes-users.md) lesson.

## Creating a Table

```{ .sql .no-run }
CREATE TABLE table_name (
    column1 datatype constraints,
    column2 datatype constraints,
    ...
);
```

Let's build the `customers` table of an online shop. You have already queried this table in `ksr_mart`; now you create it yourself in `ksr_practice`. It has one extra column, `wallet_balance`, for the money a customer keeps in their shop wallet.

```sql
CREATE TABLE customers (
    id             INT PRIMARY KEY AUTO_INCREMENT,
    name           VARCHAR(100) NOT NULL,
    email          VARCHAR(100) NOT NULL UNIQUE,
    city           VARCHAR(50)  NOT NULL,
    phone          VARCHAR(15),
    wallet_balance DECIMAL(10, 2) NOT NULL DEFAULT 0 CHECK (wallet_balance >= 0),
    joined_on      DATE NOT NULL
);

DESCRIBE customers;
```

```{ .text .output }
+----------------+---------------+------+-----+---------+----------------+
| Field          | Type          | Null | Key | Default | Extra          |
+----------------+---------------+------+-----+---------+----------------+
| id             | int           | NO   | PRI | NULL    | auto_increment |
| name           | varchar(100)  | NO   |     | NULL    |                |
| email          | varchar(100)  | NO   | UNI | NULL    |                |
| city           | varchar(50)   | NO   |     | NULL    |                |
| phone          | varchar(15)   | YES  |     | NULL    |                |
| wallet_balance | decimal(10,2) | NO   |     | 0.00    |                |
| joined_on      | date          | NO   |     | NULL    |                |
+----------------+---------------+------+-----+---------+----------------+
```

Each line is one column: its **name**, its **data type**, and then any **rules** for it. Read the table one line at a time:

| Column | In plain words |
|--------|----------------|
| `id` | A whole number that identifies the customer. MySQL fills it in: 1, 2, 3 and so on |
| `name` | Text up to 100 characters. Every customer must have one |
| `email` | Required, and no two customers can share the same email |
| `city` | Required text |
| `phone` | Optional. It has no rule, so it can be left empty (`NULL`) |
| `wallet_balance` | Money. It starts at 0 if you don't give a value, and it can never go below 0 |
| `joined_on` | A date, and it is required |

The words after the data type (`PRIMARY KEY`, `NOT NULL`, `UNIQUE`, `DEFAULT`, `CHECK`) are called **constraints**. The next section covers data types, and the section after that shows every constraint in action.

**Naming conventions** used by most teams:

- `snake_case` for table and column names: `order_items`, `joined_on`
- Plural table names (`customers`, `orders`); singular is also common, so pick one and be consistent
- `id` for the primary key; the singular table name plus `_id` for foreign keys (`customer_id` points to `customers`)
- Avoid spaces, hyphens and reserved words (`order`, `group`, `select`)

!!! mistake "Common Mistake: creating a table that already exists"
    ```sql
    CREATE TABLE customers (id INT);
    ```

    ```{ .text .output }
    ERROR 1050 (42S01): Table 'customers' already exists
    ```

    Use `CREATE TABLE IF NOT EXISTS customers (...)` in scripts that may run more than once.

## Choosing Data Types

Every column has a **data type** that decides what values it can store and how much space they take. Choosing well prevents bugs and saves storage.

### Numbers

| Type | Range / precision | Use for |
|------|-------------------|---------|
| `TINYINT` | −128 to 127 | Small numbers: a rating out of 5, number of attempts |
| `SMALLINT` | −32,768 to 32,767 | Small counts |
| `INT` | about ±2.1 billion | IDs, quantities, stock |
| `BIGINT` | about ±9.2 × 10¹⁸ | Very large IDs (social media posts, analytics events) |
| `DECIMAL(p, s)` | Exact: `p` digits total, `s` after the point | **Money**, prices, percentages |
| `FLOAT` / `DOUBLE` | Approximate | Scientific measurements, coordinates |

!!! mistake "Never store money in FLOAT"
    `FLOAT` and `DOUBLE` are approximate, just like Python floats (`0.1 + 0.2 = 0.30000000000000004`). Over thousands of transactions the rounding errors add up. Use `DECIMAL(10, 2)` for prices and balances: up to 99,999,999.99, stored exactly.

### Text

| Type | Max length | Use for |
|------|------------|---------|
| `CHAR(n)` | Exactly `n` characters (padded) | Fixed-length codes: `CHAR(2)` state code, `CHAR(6)` PIN code |
| `VARCHAR(n)` | Up to `n` characters | Names, emails, cities: most text |
| `TEXT` | About 65,000 characters | Descriptions, reviews, blog posts |
| `ENUM('a', 'b')` | One value from a fixed list | Status: `'pending'`, `'shipped'`, `'delivered'` |

!!! tip "Store phone numbers and PIN codes as text"
    They're identifiers, not quantities. You never add two phone numbers. There are three more reasons:

    - **A mobile number doesn't fit in `INT`.** `INT` stops at 2,147,483,647, and `9876500001` is bigger than that.
    - **Leading zeros are lost.** `040…` becomes `40…`.
    - **`+91` can't be stored** in a number column.

    Use `VARCHAR(15)`.

### Dates and times

| Type | Format | Use for |
|------|--------|---------|
| `DATE` | `YYYY-MM-DD` | Order dates, joining dates, birthdays |
| `TIME` | `HH:MM:SS` | Shop opening and closing times |
| `DATETIME` | `YYYY-MM-DD HH:MM:SS` | Delivery slots, sale start and end |
| `TIMESTAMP` | Same format, stored in UTC | `created_at` / `updated_at` audit columns |
| `YEAR` | `YYYY` | A product's model year |

`DATETIME` and `TIMESTAMP` look the same but behave differently. `DATETIME` stores exactly what you give it and covers the years 1000 to 9999. `TIMESTAMP` is stored in UTC and converted to the connection's time zone when read, and it only covers 1970 to 2038.

Almost every real table has a column that records **when the row was created**. You don't type that value: the database fills it in.

```{ .sql .no-run }
created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
```

`DEFAULT CURRENT_TIMESTAMP` means "if no value is given, use the date and time right now". You'll use it in exercise 7.

### Others

| Type | Use for |
|------|---------|
| `BOOLEAN` / `BOOL` | True/false (stored as `TINYINT(1)`: 1 or 0) |
| `JSON` | Flexible extra attributes (validated JSON) |
| `BLOB` | Binary data. For images, store files in cloud storage and save only the URL in a `VARCHAR` |

!!! question "Quick check: pick the type"
    Before you read on, choose a data type for each of these columns in an online shop:

    1. The **price** of a product
    2. A customer's **mobile number**
    3. The **status** of an order: pending, shipped, delivered or cancelled

??? success "Answers (click to expand)"

    1. `DECIMAL(10, 2)`: money must be exact.
    2. `VARCHAR(15)`: it's an identifier, and it doesn't fit in `INT`.
    3. `ENUM('pending', 'shipped', 'delivered', 'cancelled')`: one value from a fixed list.

    These are the types `ksr_mart` uses for `products.price`, `customers.phone` and `orders.status`.

## Constraints

**Constraints** are rules the database enforces on every insert and update. They are your last line of defence against bad data, even if the application code has a bug.

| Constraint | Rule |
|------------|------|
| `PRIMARY KEY` | Unique and not NULL; identifies each row (one per table) |
| `AUTO_INCREMENT` | MySQL assigns the next number automatically |
| `NOT NULL` | A value is required |
| `UNIQUE` | No two rows may have the same value (NULLs allowed) |
| `DEFAULT value` | Used when no value is given |
| `CHECK (condition)` | The value must satisfy the condition |
| `FOREIGN KEY` | The value must exist in another table (covered in [Database Design](08-database-design.md)) |

Let's watch the constraints protect the `customers` table. To test a rule you need to add a row, so here are two commands one lesson early: **`INSERT`** adds a row to a table, and **`SELECT * FROM customers`** shows every row in it. You'll learn both properly in the [next lesson](04-crud-operations.md); for now, type them as shown.

A valid row:

```sql
INSERT INTO customers (name, email, city, phone, joined_on)
VALUES ('Asha Reddy', 'asha@example.com', 'Hyderabad', '9876500001', '2024-01-15');

SELECT * FROM customers;
```

```{ .text .output }
+----+------------+------------------+-----------+------------+----------------+------------+
| id | name       | email            | city      | phone      | wallet_balance | joined_on  |
+----+------------+------------------+-----------+------------+----------------+------------+
|  1 | Asha Reddy | asha@example.com | Hyderabad | 9876500001 |           0.00 | 2024-01-15 |
+----+------------+------------------+-----------+------------+----------------+------------+
```

We gave no `id` and no `wallet_balance`. `id` was assigned by `AUTO_INCREMENT`, and `wallet_balance` came from its `DEFAULT`. Now let's break each rule.

**`NOT NULL`**: a name is required.

```sql
INSERT INTO customers (name, email, city, joined_on)
VALUES (NULL, 'ravi@example.com', 'Bangalore', '2024-03-22');
```

```{ .text .output }
ERROR 1048 (23000): Column 'name' cannot be null
```

**`UNIQUE`**: the email is already used.

```sql
INSERT INTO customers (name, email, city, joined_on)
VALUES ('Another Asha', 'asha@example.com', 'Chennai', '2024-03-22');
```

```{ .text .output }
ERROR 1062 (23000): Duplicate entry 'asha@example.com' for key 'customers.email'
```

**`CHECK`**: a wallet can't hold a negative amount.

```sql
INSERT INTO customers (name, email, city, wallet_balance, joined_on)
VALUES ('Ravi Kumar', 'ravi@example.com', 'Bangalore', -500, '2024-03-22');
```

```{ .text .output }
ERROR 3819 (HY000): Check constraint 'customers_chk_1' is violated.
```

**Data type**: not a valid date.

```sql
INSERT INTO customers (name, email, city, joined_on)
VALUES ('Ravi Kumar', 'ravi@example.com', 'Bangalore', '22-03-2024');
```

```{ .text .output }
ERROR 1292 (22007): Incorrect date value: '22-03-2024' for column 'joined_on' at row 1
```

MySQL dates are always written `'YYYY-MM-DD'`. Every rejected insert left the table unchanged. Only valid data gets in.

!!! tip "Why did my id skip a number?"
    A rejected insert can still use up an `AUTO_INCREMENT` number. So after the failures above, the next customer you add may not get `id` 2. That is normal. An id only has to be **unique**; it doesn't have to be continuous. Never write code that assumes there are no gaps.

!!! realworld "In Real Projects"
    When a user signs up with an email that already exists, the backend's insert fails with **ERROR 1062 Duplicate entry**. FastAPI, Django and Spring Boot catch this error and return a friendly *"This email is already registered"* message. The database's `UNIQUE` constraint is what guarantees no duplicate accounts, even when two sign-up requests arrive at the same millisecond.

## Changing Tables with ALTER TABLE

Requirements change. `ALTER TABLE` modifies an existing table without losing its data.

**Add a column.** The shop now wants each customer's PIN code, to check whether it can deliver to them:

```sql
ALTER TABLE customers ADD COLUMN pincode CHAR(6) AFTER city;

DESCRIBE customers;
```

```{ .text .output }
+----------------+---------------+------+-----+---------+----------------+
| Field          | Type          | Null | Key | Default | Extra          |
+----------------+---------------+------+-----+---------+----------------+
| id             | int           | NO   | PRI | NULL    | auto_increment |
| name           | varchar(100)  | NO   |     | NULL    |                |
| email          | varchar(100)  | NO   | UNI | NULL    |                |
| city           | varchar(50)   | NO   |     | NULL    |                |
| pincode        | char(6)       | YES  |     | NULL    |                |
| phone          | varchar(15)   | YES  |     | NULL    |                |
| wallet_balance | decimal(10,2) | NO   |     | 0.00    |                |
| joined_on      | date          | NO   |     | NULL    |                |
+----------------+---------------+------+-----+---------+----------------+
```

`pincode` appears right after `city`, and Asha's existing row has `NULL` in it. Without `AFTER city`, the new column goes to the end.

**Change, rename and remove.** Run these one at a time, and run `DESCRIBE customers;` after each to see what changed:

```sql
-- change a column's type or constraints
ALTER TABLE customers MODIFY COLUMN phone VARCHAR(20);

-- rename a column
ALTER TABLE customers RENAME COLUMN joined_on TO registered_on;

-- remove a column (its data is deleted!)
ALTER TABLE customers DROP COLUMN pincode;

-- add a constraint later
ALTER TABLE customers ADD CONSTRAINT chk_name CHECK (name <> '');

DESCRIBE customers;
```

```{ .text .output }
+----------------+---------------+------+-----+---------+----------------+
| Field          | Type          | Null | Key | Default | Extra          |
+----------------+---------------+------+-----+---------+----------------+
| id             | int           | NO   | PRI | NULL    | auto_increment |
| name           | varchar(100)  | NO   |     | NULL    |                |
| email          | varchar(100)  | NO   | UNI | NULL    |                |
| city           | varchar(50)   | NO   |     | NULL    |                |
| phone          | varchar(20)   | YES  |     | NULL    |                |
| wallet_balance | decimal(10,2) | NO   |     | 0.00    |                |
| registered_on  | date          | NO   |     | NULL    |                |
+----------------+---------------+------+-----+---------+----------------+
```

`phone` is now `varchar(20)`, `joined_on` has become `registered_on`, and `pincode` is gone again. The new `chk_name` rule doesn't show in `DESCRIBE`, but it is active: a customer with an empty name `''` is now rejected.

| Task | Syntax |
|------|--------|
| Add a column | `ALTER TABLE t ADD COLUMN col TYPE [AFTER other];` |
| Change type or constraints | `ALTER TABLE t MODIFY COLUMN col NEW_TYPE;` |
| Rename a column | `ALTER TABLE t RENAME COLUMN old TO new;` |
| Remove a column | `ALTER TABLE t DROP COLUMN col;` |
| Rename a table | `RENAME TABLE old TO new;` |
| Add a constraint | `ALTER TABLE t ADD CONSTRAINT name CHECK (...);` |

!!! warning "ALTER on big tables"
    On a table with millions of rows, some `ALTER` operations rebuild the whole table and can lock it for minutes. In production, schema changes are planned, tested on a copy, and released through **migration** tools (Django migrations, Alembic for FastAPI, Flyway or Liquibase for Spring Boot).

## Removing Data and Tables: TRUNCATE and DROP

Two DDL commands remove things, and they are very different:

| Command | Removes | Table still exists? | AUTO_INCREMENT |
|---------|---------|---------------------|----------------|
| `TRUNCATE TABLE t` | **All** rows | ✅ Yes, but empty | Restarts at 1 |
| `DROP TABLE t` | The whole table: rows and structure | ❌ No | Gone |

First `TRUNCATE`: add a second customer, empty the table, then add a new one.

```sql
INSERT INTO customers (name, email, city, registered_on)
VALUES ('Ravi Kumar', 'ravi@example.com', 'Bangalore', '2024-03-22');

TRUNCATE TABLE customers;           -- all rows gone, table still exists

INSERT INTO customers (name, email, city, registered_on)
VALUES ('Kiran Rao', 'kiran@example.com', 'Hyderabad', '2024-05-10');

SELECT id, name FROM customers;     -- id restarted at 1
```

```{ .text .output }
+----+-----------+
| id | name      |
+----+-----------+
|  1 | Kiran Rao |
+----+-----------+
```

Now `DROP`: the table itself is removed.

```sql
DROP TABLE customers;
SELECT * FROM customers;
```

```{ .text .output }
ERROR 1146 (42S02): Table 'ksr_practice.customers' doesn't exist
```

Your real `customers` table in `ksr_mart` is untouched. This one lived in `ksr_practice`, a different database.

!!! danger "There is no undo"
    `DROP TABLE` and `TRUNCATE` are permanent. In production, databases are backed up regularly, and dangerous commands are run only after double-checking which server you're connected to. Many real outages started with `DROP TABLE` on the wrong database.

To remove only **some** rows, you use `DELETE`, which you'll learn in the next lesson. That lesson also compares all three commands side by side: [DELETE vs TRUNCATE vs DROP](04-crud-operations.md#delete-vs-truncate-vs-drop).

## Common Mistakes

| Mistake | Error | Fix |
|---------|-------|-----|
| Creating a table that exists | `ERROR 1050 (42S01): Table '...' already exists` | `CREATE TABLE IF NOT EXISTS` |
| Missing a required value | `ERROR 1048 (23000): Column '...' cannot be null` | Provide it, or add a `DEFAULT` |
| Duplicate value in a `UNIQUE` column | `ERROR 1062 (23000): Duplicate entry '...' for key ...` | Use a different value, or update the existing row |
| Breaking a `CHECK` | `ERROR 3819 (HY000): Check constraint '...' is violated.` | Send a valid value |
| Wrong date format | `ERROR 1292 (22007): Incorrect date value` | `'YYYY-MM-DD'` |
| Text longer than `VARCHAR(n)` | `ERROR 1406 (22001): Data too long for column` | Shorten the value or widen the column |
| Reserved word as a name (`order`, `desc`) | `ERROR 1064 (42000): You have an error in your SQL syntax` | Rename it (`orders`), or wrap it in backticks `` `order` `` |
| `FLOAT` for money | Rounding errors | `DECIMAL(10, 2)` |
| Missing comma between column definitions | `ERROR 1064` | Check every line except the last ends with `,` |

## Practice Exercises

Work in `ksr_practice`.

**Easy**

1. The shop gives out discount coupons. Create a table `coupons` with `id` (auto-increment primary key), `code` (required, unique), `discount_percent` (number) and `min_order` (money: the smallest order the coupon works on).
2. Run `DESCRIBE coupons;` and identify the primary key and the columns that allow NULL.
3. Insert two coupons, then try inserting a third with the same code. What error do you get?

**Medium**

4. Add a `CHECK` so `discount_percent` must be between 1 and 90, and a `DEFAULT` of `10` for it. (Hint: `ALTER TABLE ... MODIFY COLUMN`.)
5. Add a column `status` that can only be `'active'`, `'paused'` or `'expired'`, with default `'active'`.
6. Choose data types (with reasons) for: Aadhaar number, product weight in kg, wallet balance, product review text, order timestamp, PIN code, is_active flag.

**Challenge**

7. Design and create a `gift_cards` table: card number (exactly 16 characters, primary key), buyer name, card type (`digital` or `physical`), balance (≥ 0, default 0), issued_on date, and a `created_at` timestamp that defaults to the current time. Insert one valid and three invalid rows, and note each error code.

??? success "Solutions (click to expand)"

    ```{ .sql .no-run }
    -- 1
    CREATE TABLE coupons (
        id               INT PRIMARY KEY AUTO_INCREMENT,
        code             VARCHAR(20) NOT NULL UNIQUE,
        discount_percent INT,
        min_order        DECIMAL(10, 2)
    );

    -- 2
    DESCRIBE coupons;   -- id is PRI; discount_percent and min_order allow NULL

    -- 3
    INSERT INTO coupons (code, discount_percent, min_order) VALUES ('WELCOME10', 10, 499);
    INSERT INTO coupons (code, discount_percent, min_order) VALUES ('FESTIVE20', 20, 1999);
    INSERT INTO coupons (code, discount_percent, min_order) VALUES ('WELCOME10', 15, 999);
    -- ERROR 1062 (23000): Duplicate entry 'WELCOME10' for key 'coupons.code'

    -- 4
    ALTER TABLE coupons
        MODIFY COLUMN discount_percent INT DEFAULT 10 CHECK (discount_percent BETWEEN 1 AND 90);

    -- 5
    ALTER TABLE coupons
        ADD COLUMN status ENUM('active', 'paused', 'expired') NOT NULL DEFAULT 'active';

    -- 6
    -- Aadhaar: CHAR(12) (identifier, fixed length; never maths)
    -- weight in kg: DECIMAL(6, 3) (exact, 3 decimals)
    -- wallet balance: DECIMAL(10, 2) (money must be exact)
    -- review text: TEXT (long text)
    -- order timestamp: DATETIME or TIMESTAMP
    -- PIN code: CHAR(6) (keeps leading zeros)
    -- is_active: BOOLEAN

    -- 7
    CREATE TABLE gift_cards (
        card_no    CHAR(16) PRIMARY KEY,
        buyer_name VARCHAR(100) NOT NULL,
        card_type  ENUM('digital', 'physical') NOT NULL,
        balance    DECIMAL(10, 2) NOT NULL DEFAULT 0 CHECK (balance >= 0),
        issued_on  DATE NOT NULL,
        created_at TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
    );
    INSERT INTO gift_cards (card_no, buyer_name, card_type, issued_on)
    VALUES ('1234567890123456', 'Asha Reddy', 'digital', '2026-01-10');        -- OK
    INSERT INTO gift_cards (card_no, buyer_name, card_type, issued_on)
    VALUES ('1234567890123456', 'Ravi', 'digital', '2026-01-11');              -- ERROR 1062
    INSERT INTO gift_cards (card_no, buyer_name, card_type, balance, issued_on)
    VALUES ('9999999999999999', 'Ravi', 'digital', -10, '2026-01-11');         -- ERROR 3819
    INSERT INTO gift_cards (card_no, buyer_name, card_type, issued_on)
    VALUES ('8888888888888888', 'Ravi', 'voucher', '2026-01-11');              -- ERROR 1265 Data truncated
    ```

!!! note "Mini Assignment"
    Grow the shop. Design four new tables for it: `sellers`, `warehouses`, `delivery_partners` and `reviews`. For every column, choose a data type and constraints and write one sentence explaining your choice. Create the tables in `ksr_practice`, insert two rows each, and deliberately trigger the `NOT NULL`, `UNIQUE` and `CHECK` errors. (You'll learn how to link tables with foreign keys in the [Database Design](08-database-design.md) lesson.)

## Interview Questions

!!! interview "1. What are DDL, DML, DQL, TCL and DCL? Give examples."
    DDL defines structure (`CREATE`, `ALTER`, `DROP`, `TRUNCATE`); DML changes data (`INSERT`, `UPDATE`, `DELETE`); DQL reads data (`SELECT`); TCL manages transactions (`COMMIT`, `ROLLBACK`, `SAVEPOINT`); DCL manages permissions (`GRANT`, `REVOKE`).

!!! interview "2. What is the difference between CHAR and VARCHAR?"
    `CHAR(n)` is fixed-length: values are padded to exactly n characters, which suits fixed-size codes. `VARCHAR(n)` is variable-length and stores only the characters used plus one or two bytes for the length, which suits most text such as names and emails.

!!! interview "3. Why use DECIMAL instead of FLOAT for money?"
    `DECIMAL` stores exact values, while `FLOAT`/`DOUBLE` store binary approximations that cause rounding errors (0.1 + 0.2 ≠ 0.3). For financial data, exactness is mandatory.

!!! interview "4. What is the difference between TRUNCATE and DROP?"
    Both are DDL and neither can be rolled back. `TRUNCATE` removes all rows but keeps the table, and resets AUTO_INCREMENT to 1. `DROP` removes the table itself, structure and data. (The three-way comparison with `DELETE` is in the next lesson.)

!!! interview "5. What is the difference between PRIMARY KEY and UNIQUE?"
    Both enforce uniqueness. A table has only **one** primary key and it can't be NULL; it identifies the row. A table can have **many** UNIQUE constraints, and UNIQUE columns can contain NULLs (in MySQL, multiple NULLs are allowed).

!!! interview "6. What is the difference between DATETIME and TIMESTAMP?"
    Both store a date and time. `DATETIME` stores the value exactly as given, with no time zone, for the years 1000 to 9999. `TIMESTAMP` is stored in UTC and converted to the connection's time zone, and covers only 1970 to 2038. Use `TIMESTAMP` for `created_at` / `updated_at` audit columns and `DATETIME` for dates a user chooses, such as an appointment.

!!! interview "Scenario: an app stores phone numbers as INT and some customers' numbers show wrong values. What happened and how do you fix it?"
    `INT` stops at 2,147,483,647, so a 10-digit mobile number such as 9876500001 doesn't fit. By default MySQL rejects it with an *Out of range* error; on a server with strict mode turned off, it silently stores 2147483647 for every such number, which is the classic symptom. `INT` also drops leading zeros and can't store `+`. Phone numbers are identifiers, not quantities: change the column to `VARCHAR(15)` with `ALTER TABLE ... MODIFY COLUMN`, then repair the affected data from a reliable source.

**Next lesson:** [CRUD: Insert, Select, Update, Delete](04-crud-operations.md), working with the data inside tables.
