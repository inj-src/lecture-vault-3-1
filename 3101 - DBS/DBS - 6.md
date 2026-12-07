---
course: "CSE 3101: Database Systems (DBS)"
class: "DBS - 6"
duration: "25:53"
---
# DBS - 6: SQL Basics (Database/Table Creation, Data Types, and Constraints)

## Overview
Subject check: DBS (confidence: high; the lecture recaps primary/foreign keys and referential integrity, discusses XAMPP/MySQL Workbench labs, and teaches SQL `CREATE DATABASE`, `CREATE TABLE`, data types, and table constraints).

Continuity: Recaps primary keys, foreign keys (bringing a primary key into another table while maintaining integrity), natural vs. surrogate IDs, and primary key properties (unique, non-null) from the previous class; mentions practicing key identification on a sample schema/table (deferred to after SQL command basics) and announces tomorrow's/day-after-tomorrow's lab in DG Lab and OS Lab to test MySQL Workbench/XAMPP interfaces and try basic commands (noting Section B's lab machines had difficulty supporting the software).

This lecture bridges relational database theory (keys and schema design) to practical implementation using SQL in MySQL. The teacher covers SQL standards and DBMS differences, creating databases and tables, choosing appropriate numeric, string, and date data types, and enforcing data integrity with table constraints (`PRIMARY KEY`, `NOT NULL`, `UNIQUE`, and a preview of `FOREIGN KEY` and composite primary keys).

## Topic Map
- Recap & Lab Logistics
  - Foreign key and referential integrity recap
  - Plan to practice identifying primary, candidate, and foreign keys
  - Lab setup (DG Lab & OS Lab; XAMPP / MySQL Workbench; optional personal laptops)
- Introduction to SQL
  - Purpose beyond querying (DDL, DML, access control, application backends)
  - SQL standards and vendor differences (MySQL, Oracle, SQL Server)
- Creating Databases and Tables
  - `CREATE DATABASE`
  - `CREATE TABLE` (direct selection vs. `db_name.table_name` dot notation)
  - Sample `movie` table attributes (`movie_id`, `movie_name`, `genre`, `imdb_rating`, `release_year`)
  - Design preview: splitting attributes across tables and multi-valued attributes (e.g., multiple genres)
- SQL Data Types
  - Whole numbers: `INT` (mentioning `TINYINT`, `SMALLINT`, `BIGINT`)
  - Decimals: `DECIMAL(t, d)` / `NUMERIC(t, d)` (worked examples: `balance DECIMAL(5, 2)`, `imdb_rating DECIMAL(3, 1)`)
  - Strings: fixed-length `CHAR(n)` vs. variable-length `VARCHAR(n)`
  - Date/Time types: `DATE` (`YYYY-MM-DD`), `YEAR`, `TIME`, `TIMESTAMP`
- Table Constraints
  - `PRIMARY KEY` (uniqueness, no `NULL`, one per table, composite key preview)
  - `NOT NULL` (mandatory fields vs. unknown/`NULL` values)
  - `UNIQUE` (preventing duplicates on non-PK columns; real-world pitfalls)
  - `FOREIGN KEY` (referencing another table, e.g., `director`)

## Detailed Notes

### 1. Recap of Keys and Lab Setup Logistics
- **Foreign key recap:** When the primary key of one table needs to be brought into another table, a **foreign key** is used so that referential integrity is not violated.
- **Key identification preview:** The teacher notes that they will check with a concrete example whether students can identify primary keys, candidate keys, and foreign keys from a given table or attribute set, after first introducing how commands work for the lab.
- **Lab preparation:** Labs will take place tomorrow and the day after in the DG Lab and OS Lab. Students should verify that XAMPP, MySQL Workbench, or both are installed and running (bringing a personal laptop is optional for the first lab until lab machine capability is confirmed).

### 2. Introduction to SQL and Database Standards
- **What SQL is:** **SQL** (Structured Query Language) is the standard language for interacting with relational databases (not a general-purpose programming language).
- **Scope beyond querying:** Although "Query" is in the name, SQL handles:
  - Creating databases and tables.
  - Inserting, updating, and deleting data.
  - Querying to retrieve only needed rows/columns and restricting access so users only see what they are permitted to see.
- **Why learn commands instead of GUI buttons:** Even though tools like MySQL Workbench provide buttons to create tables, real-world applications capture user input from UI text fields and checkboxes into variables and execute SQL commands behind the scenes.
- **SQL standards and vendor differences:**
  - SQL has evolved through standards starting around 1988-1989 (note: ANSI SQL-86 was standardized in 1986, followed by SQL-89), with updates every 2 to 3 years.
  - Different DBMS engines (MySQL, Oracle, SQL Server) and versions implement slightly different syntax or deprecate older features (sometimes with warnings). A command from a textbook or W3Schools may work on one machine and fail on another depending on the SQL standard/DBMS used.
  - This course uses **MySQL** for now.

### 3. Creating Databases and Tables (`CREATE DATABASE` & `CREATE TABLE`)
- **Creating a database:**
  ```sql
  CREATE DATABASE movie_db;
  ```
- **Creating a table inside a database:**
  - Either select the database first and run `CREATE TABLE <table_name>`, or use dot notation (`<database_name>.<table_name>`) to target a specific database explicitly:
  ```sql
  CREATE TABLE movie_db.movie (
      ...
  );
  ```
- **Sample `movie` table attributes:**
  - `movie_id`
  - `movie_name`
  - `genre`
  - `imdb_rating`
  - `release_year`
- **Design preview:** In real-world systems, the number of attributes can be huge, raising design questions about whether attributes belong in one table or split across multiple tables. Also, if a movie belongs to multiple independent genres (e.g., action, thrill, twist) rather than a single combined label (like "horror comedy" or "rom-com"), storing multiple genres in one row/cell creates a structural problem that will be addressed in later lectures.

### 4. SQL Data Types
The teacher focuses on essential data types rather than every specialized variant (e.g., `TINYINT`, `SMALLINT`, `BIGINT`).

- **Integer (`INT`):**
  - Used for whole numbers (e.g., surrogate integer `movie_id`).
  - Note on IDs: Recalling the previous class's discussion of natural vs. surrogate keys, if an ID is naturally alphanumeric, it should use a string type (`VARCHAR` or `CHAR`) instead of `INT`.

- **Decimal / Numeric (`DECIMAL(t, d)` / `NUMERIC(t, d)`):**
  - Used for decimal numbers. `NUMERIC(t, d)` behaves similarly where `DECIMAL` is not supported or differs.
  - Parameters:
    - $t$: **total** number of digits allowed (both before and after the decimal point).
    - $d$: number of digits allowed **after** the decimal point.
    - Maximum digits before the decimal point $= t - d$.
  - **Worked Example 1 (`balance`):** `DECIMAL(5, 2)` allows 5 digits total, with 2 after the decimal point and up to 3 before the decimal point. Extra digits beyond the limit are truncated/lost.
  - **Worked Example 2 (`imdb_rating`):**
    - `DECIMAL(2, 1)` allows 2 digits total and 1 after the decimal point (e.g., `9.2`).
    - However, if a newly released movie receives a perfect `10.0` rating from its first voter, `DECIMAL(2, 1)` fails because it only permits 1 digit before the decimal point (max `9.9`), truncating or rejecting the value.
    - `DECIMAL(3, 2)` only allows 1 digit before the decimal point as well (`3 - 2 = 1`).
    - Therefore, `DECIMAL(3, 1)` is the proper choice to cover the full `0.0` to `10.0` range.

- **Strings (`CHAR(n)` vs. `VARCHAR(n)`):**
  - Strings are the most common data type in real-life databases (names, addresses, emails, and often phone numbers).
  - **`CHAR(n)` (Fixed-length character string):**
    - Always allocates space for $n$ characters.
    - If a shorter string is inserted, the remaining positions are padded with spaces.
    - *Worked examples:*
      - `CHAR(7)` storing `"ABC"` (3 characters) pads 4 spaces.
      - `CHAR(30)` storing a short movie title like `"IT"` or `"PK"` (2 characters) still reserves 30 characters and pads 28 spaces.
    - Strings longer than $n$ are truncated.
    - *When to use:* Only when the length is fixed and known (e.g., an 11-digit Bangladeshi mobile number, or 14 characters with country code).
  - **`VARCHAR(n)` (Variable-length character string):**
    - $n$ defines the **maximum** number of characters allowed.
    - Allocates only the space needed for the actual characters stored (e.g., storing 3 characters in `VARCHAR(7)` uses space for 3 characters without trailing space padding).
    - Most frequently used string type.
    - *Applied to `movie`:* `movie_name VARCHAR(30)` and `genre VARCHAR(20)` (sizes chosen based on expected maximum lengths in the domain).

- **Date and Time Types:**
  - `DATE`: stores dates in `YYYY-MM-DD` format (e.g., for `release_year` if storing full release date, instead of a plain `INT`).
  - Other available types in this category include `YEAR`, `TIME`, and `TIMESTAMP` (to be tested in the lab).

### 5. Table Constraints
Creating a table with only column names and data types is incomplete because constraints are needed to block invalid ("অশুদ্ধ") data.

- **`PRIMARY KEY`:**
  - Prevents duplicate entries and forbids `NULL` values (every value must be unique and non-null).
  - Inline syntax:
    ```sql
    movie_id INT PRIMARY KEY
    ```
  - Inserting a duplicate `movie_id` causes the DBMS to reject the entry.
  - A table **cannot** have two separate `PRIMARY KEY` columns (writing `PRIMARY KEY` on two columns is rejected).
  - *Preview:* A single **composite primary key** can be formed from multiple attributes together (mentioned right before class ended).

- **`NOT NULL`:**
  - Marks an attribute as mandatory (cannot be left unknown/`NULL`).
  - Example:
    ```sql
    movie_name VARCHAR(30) NOT NULL
    ```
  - Note on `NULL`: `NULL` represents an unknown or missing value at the moment.

- **`UNIQUE`:**
  - Ensures all values in a column are distinct (each value can appear at most once), useful for non-primary-key identifiers such as `phone_number` or `email` in a `director` table.
  - **Domain-design caution:** Never add `UNIQUE` or `NOT NULL` blindly.
    - *Worked scenario (online delivery/courier):* If `mobile_number` is set to `UNIQUE`, and a person's spouse places an online order under her own profile using that person's phone number, the person will later be blocked from creating their own account with that same number. Similarly, if an application does not strictly require a mobile number from every user, `mobile_number` should not be `NOT NULL`.

- **`FOREIGN KEY`:**
  - Mentioned as another constraint to add (e.g., if a `director` table exists, `movie` can reference it via a foreign key).

## Exam / Important Points
- **Know the difference between `CHAR(n)` and `VARCHAR(n)`:** `CHAR(n)` is fixed-length and pads unused characters with spaces; `VARCHAR(n)` is variable-length up to $n$ characters. Use `CHAR(n)` only when lengths are known to be fixed (like standard phone number lengths).
- **Watch edge cases in `DECIMAL(t, d)`:** $t$ is total digits (not digits before the decimal point), and $d$ is digits after the decimal point. For a 0.0 to 10.0 rating scale, `DECIMAL(2, 1)` and `DECIMAL(3, 2)` both fail on `10.0`; `DECIMAL(3, 1)` is required.
- **Remember `PRIMARY KEY` rules:** Uniqueness + no `NULL` values; only one `PRIMARY KEY` is allowed per table (though it may span multiple attributes as a composite key).
- **Do not apply `UNIQUE` or `NOT NULL` mechanically:** Always verify against the application's actual business rules (e.g., shared mobile numbers in delivery systems).
- **SQL dialect/standard differences:** Commands and warnings can differ between MySQL, Oracle, SQL Server, and across SQL standard versions.

## Announcements & Logistics
- **Lab (CSE 3102):** Scheduled for tomorrow and the day after in DG Lab and OS Lab.
- **Software requirement:** Ensure MySQL Workbench, XAMPP, or both are installed and working. Students may bring their own laptops for the first lab while lab machine readiness is verified.
- **Reference mentioned:** W3Schools (mentioned as a common reference showing SQL syntax per database).

## Open Questions / Unclear Parts
- **24:25 - 25:53:** After introducing the concept that multiple attributes together can form a primary key ("যেটা আমরা আজকে দেখাবো ভাবছিলাম..."), the teacher stops lecturing and the remaining audio consists of post-class silence and background chatter.
- **Composite primary key syntax & `FOREIGN KEY` syntax:** Mentioned as concepts to show, but full SQL syntax was not written out before the recording ended.
