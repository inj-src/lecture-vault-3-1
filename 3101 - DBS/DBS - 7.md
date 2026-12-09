---
course: "CSE 3101: Database Systems (DBS)"
class: "DBS - 7"
duration: "36:38"
---
# DBS - 7: SQL DML, DDL (`DROP`/`ALTER`), and Basic `SELECT` Queries

## Overview
Subject check: DBS (high; covers SQL data manipulation and definition commands including `INSERT`, `UPDATE`, `DELETE`, `DROP`, `ALTER TABLE`, and `SELECT` queries with Cartesian product joins on `movie` and `director` tables).

Continuity: Recaps `CREATE DATABASE`/`CREATE SCHEMA`, `CREATE TABLE`, and table constraints (`PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`) from the previous class and yesterday's lab; announces continuing further into joining tables in the next class.

This lecture transitions from creating database tables to manipulating data and modifying existing schemas in SQL. The teacher introduces row-level operations (`INSERT INTO`, `UPDATE`, `DELETE FROM`), contrasts row deletion with `DROP TABLE`, classifies commands into DDL and DML, demonstrates `ALTER TABLE` for schema changes, and introduces `SELECT` queries with `WHERE` filtering and multi-table Cartesian joins.

## Topic Map
- Recap of Previous Class & Lab
  - `CREATE DATABASE` vs. `CREATE SCHEMA` across platforms
  - `CREATE TABLE` with `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, `UNIQUE`
- Inserting Data (`INSERT INTO`)
  - Specifying selected attributes vs. inserting into all attributes
  - `NULL` values for omitted attributes
- Updating Data (`UPDATE`)
  - `UPDATE ... SET ... WHERE ...`
  - Identifying rows by primary key vs. non-unique attributes
  - Omitting `WHERE` (bulk updates)
- Deleting Data vs. Dropping Tables (`DELETE FROM` vs. `DROP TABLE`)
  - Tuple deletion with `WHERE` (by ID or by condition)
  - `DELETE FROM` without `WHERE` (empty table remains)
  - `DROP TABLE` (table, constraints, and schema removed)
- DDL vs. DML Classification
  - Definitions and frequency of change
  - Mapping covered commands to DDL or DML
- Altering Existing Tables (`ALTER TABLE`)
  - Adding and dropping columns (`DECIMAL(10, 2)`)
  - Adding, dropping, and replacing `PRIMARY KEY`
- Querying Data (`SELECT`)
  - Motivation: large multi-table databases and access control
  - Attribute projection (`SELECT cols` vs. `SELECT *`)
  - Filtering rows (`WHERE`, `AND`, `OR`, case-insensitivity and quotes)
  - Multi-table queries via Cartesian product (`FROM t1, t2`) and join condition (`WHERE`)

## Detailed Notes

### 1. Recap of Previous Class & Lab
- **`CREATE DATABASE` / `CREATE SCHEMA`**: In the previous lab, switching platforms/tools showed that a database is also referred to as a schema (`CREATE SCHEMA` in place of `CREATE DATABASE`).
- **`CREATE TABLE` and Constraints**: Tables can be created with constraints inline, such as `PRIMARY KEY`, `FOREIGN KEY`, `NOT NULL`, and `UNIQUE` (foreign key creation was confirmed as already covered in class).

### 2. Inserting Data (`INSERT INTO`)
- **Inserting into selected attributes**: List the target column names in parentheses after the table name; the `VALUES` list must follow the exact same order.
  ```sql
  INSERT INTO movie (movie_id, movie_name, release_year)
  VALUES (1, 'Pather Panchali', 1955);
  ```
  - Unlisted attributes automatically receive `NULL` (assuming no `NOT NULL` constraint or default value).
  - (Aside: the teacher noted Satyajit Ray took three years, 1952 to 1955, to complete *Pather Panchali*, filming only when funds were available.)
- **Inserting into all attributes**: Omit the column list (`INSERT INTO movie VALUES (...);`). SQL then requires values for every attribute in the exact order defined in the table schema.

### 3. Updating Data (`UPDATE`)
- Used when a row already exists and one or more column values need to be added or modified (e.g., adding the `genre` after watching *Pather Panchali*).
- **Syntax and worked example**:
  ```sql
  UPDATE movie
  SET genre = 'Drama'
  WHERE movie_id = 1;
  ```
- **Why match by primary key (`movie_id`) instead of `movie_name`**: Multiple distinct movies can have the same title (for example, a modern remake of *Pather Panchali* with a different release year, director, and cast). Primary key matching ensures only the intended row is updated.
- **Omitting `WHERE`**: Leaving out `WHERE` behaves like `WHERE 1` (true for every row), updating every row in the table.
  - *Bulk update example*: Giving every student in a specific section (e.g., `23` series, Section A) a CT mark of `10` (or `0`) all at once.

### 4. Deleting Rows vs. Dropping Tables (`DELETE FROM` vs. `DROP TABLE`)
- **Classroom analogy**:
  - `DELETE FROM`: A student feeling suffocated steps out of the classroom for fresh air (tuples leave, the room stays).
  - `DROP TABLE`: Demolishing the entire classroom along with all chairs and tables (data, structure, and constraints are completely gone).
- **Deleting specific rows (`DELETE FROM`)**:
  ```sql
  DELETE FROM movie
  WHERE movie_id = 420;
  ```
- **Deleting multiple rows by condition**:
  ```sql
  DELETE FROM movie
  WHERE genre = 'Thriller';
  ```
  - Removes every row whose `genre` is `'Thriller'` (the teacher joked about avoiding thriller movies and seeking thrills via bungee jumping or skydiving instead).
- **`DELETE FROM` without `WHERE`**: `DELETE FROM movie;` removes all tuples (everyone leaves the room), leaving an empty table whose columns and constraints remain intact.
- **Dropping the entire table (`DROP TABLE`)**:
  ```sql
  DROP TABLE movie;
  ```
  - Permanently removes the table, its attributes, its constraints (`PRIMARY KEY`, `FOREIGN KEY`), and all its rows.

### 5. DDL vs. DML Categorization
SQL commands are grouped by whether they alter the database structure or manipulate the stored data:
- **DDL (Data Definition Language)**: Changes the schema/structure or definition of where data is stored. Schema changes are relatively infrequent.
  - *Campus analogy*: Constructing a new 10-story ECE building changes the university map/structure.
- **DML (Data Manipulation Language)**: Manipulates rows/values inside existing tables without changing table structure. Data changes constantly.
  - *Classroom analogy*: A new batch of students entering or leaving an existing classroom.
- **Classification of commands taught**:
  - **DDL**: `CREATE TABLE`, `DROP TABLE`, `ALTER TABLE`
  - **DML**: `INSERT INTO`, `UPDATE`, `DELETE FROM`

### 6. Altering Existing Tables (`ALTER TABLE`)
Used when a table already exists and its schema must be modified (for example, adding a `box_office_collection` column that wasn't tracked years ago, or fixing a wrong primary key).
- **Add a column**:
  ```sql
  ALTER TABLE movie
  ADD box_office_collection DECIMAL(10, 2);
  ```
  - `DECIMAL(10, 2)` (or `NUMERIC(10, 2)`): allows up to 10 total digits, with 2 digits after the decimal point and 8 digits before it.
  - The teacher noted that the `COLUMN` keyword (`ADD COLUMN`) may not be required in MySQL (and encouraged testing it).
- **Drop a column**:
  ```sql
  ALTER TABLE movie
  DROP box_office_collection;
  ```
  *(note: in MySQL and standard SQL, `DROP COLUMN box_office_collection` is typically required.)*
- **Add a primary key**:
  ```sql
  ALTER TABLE movie
  ADD PRIMARY KEY (movie_id);
  ```
  - Multiple comma-separated columns can be listed inside `(...)` for a composite primary key.
- **Replace an existing primary key in one command**:
  ```sql
  ALTER TABLE movie
  DROP PRIMARY KEY,
  ADD PRIMARY KEY (movie_id);
  ```
  - **Clarification on `DROP PRIMARY KEY`**: Answering a student's question, the teacher clarified that `DROP PRIMARY KEY` does **not** delete the column itself; it only removes the primary key constraint (the "golden key" marker in MySQL Workbench) so it can be assigned to another column.

### 7. Querying Data (`SELECT`) & Multi-Table Cartesian Join
- **Motivation**: Real-world systems store massive volumes across hundreds of tables (the teacher mentioned a government project with colleagues that had 483 tables). Good database design avoids duplicating data across offices (e.g., CSE department vs. DSW office) by storing it once and letting authorized users query only what they need.
- **Basic `SELECT` (Projection)**:
  ```sql
  SELECT movie_name, genre, imdb_rating
  FROM movie;
  ```
  - Produces a read-only result table showing only the chosen columns; it does not alter the database.
  - Internal IDs (like `movie_id`, similar to book ISBNs or Digital Object Identifiers / DOIs) are kept for system uniqueness and omitted when not needed by end users.
- **Filtering rows with `WHERE` and logical operators (`AND`, `OR`)**:
  ```sql
  SELECT movie_name, genre, imdb_rating
  FROM movie
  WHERE genre = 'Horror' AND imdb_rating >= 8;
  ```
  - Both single and double quotes work for string literals in MySQL; SQL keywords and unquoted identifiers are case-insensitive.
  - Identifiers with spaces or exact casing must be quoted.
  - `AND` requires all conditions to hold; `OR` requires at least one condition to hold.
- **Selecting all attributes**:
  ```sql
  SELECT *
  FROM movie
  WHERE genre = 'Horror' AND imdb_rating >= 8;
  ```
- **Querying multiple tables (Cartesian product & join condition)**:
  - Suppose we want movie details (from `movie`) together with the director's name (from `director`).
  - Listing comma-separated tables in `FROM` computes their **Cartesian product**:
    ```sql
    SELECT *
    FROM movie, director;
    ```
  - **Result dimensions**:
    - Columns: sum of attributes from both tables. If `movie` has $6$ attributes and `director` has $5$ attributes, the result has $6 + 5 = 11$ attributes.
    - Rows: product of row counts. If `movie` has $10$ rows and `director` has $6$ rows, the result has $10 \times 6 = 60$ rows.
  - **Filtering invalid pairings**: Cartesian product pairs every movie with every director (e.g., *Pather Panchali* paired with Zahir Raihan, Satyajit Ray, and Rajkumar Hirani). Using the foreign key (`director_id` in `movie`), filter to matching rows with `WHERE`:
    ```sql
    WHERE movie.director_id = director.director_id
    ```
  - General rule: joining $n$ tables via Cartesian product requires at least $n - 1$ join conditions (e.g., 1 condition for 2 tables, at least 3 conditions for 4 tables).

## Exam / Important Points
- **Do not omit `WHERE` accidentally**: `UPDATE` or `DELETE FROM` without a `WHERE` clause affects **every row** in the table.
- **Use Primary Key in `WHERE`**: When updating or deleting a specific entity (like a movie), filter by `movie_id` rather than `movie_name`, since different entries can share the same name.
- **`DELETE FROM` vs. `DROP TABLE`**: `DELETE FROM table;` empties all rows while keeping the table schema intact; `DROP TABLE table;` destroys the table, its columns, and its constraints completely.
- **DDL vs. DML**: `CREATE`, `DROP`, and `ALTER` are DDL (structure/schema); `INSERT`, `UPDATE`, and `DELETE` are DML (row data).
- **`DROP PRIMARY KEY` does not drop the column**: It only removes the primary key constraint, leaving the column and its data untouched.
- **Cartesian product (`FROM t1, t2`)**: Always pair multi-table comma joins with foreign-key equality conditions in `WHERE` (at least $n - 1$ conditions for $n$ tables) to avoid invalid row combinations.

## Announcements & Logistics
- Next class will continue further into joining tables.
- The teacher mentioned possibly showing a real-world 483-table government project database in a future session.
- No class tests, assignments, or deadlines were announced.

## Open Questions / Unclear Parts
- **35:30 - 36:10**: A student asked a quiet/muffled question regarding "by default left" (likely referring to `LEFT JOIN`); the teacher noted that the comma syntax shown is not a left or right join and deferred join types to upcoming classes.
- **36:15 - 36:38**: End-of-class roll call / section confirmation (partially faint background audio).
