---
course: "CSE 3101: Database Systems (DBS)"
class: "DBS - 8"
duration: "39:43"
---
# DBS - 8: SQL Joins, Ordering, IN Operator, and Aggregate Functions

## Overview
Subject check: DBS (high; the lecture teaches SQL multi-table joins, table and column aliases, `ORDER BY`, `IN`, and aggregate functions using a movie/director/actor database schema).

Continuity: At the start, the teacher recaps the previous class's closing topic (basic table join / Cartesian product with `WHERE` filtering, `SELECT` projection, and `FROM` table selection, noting that `NATURAL JOIN` had not been covered yet) and states that aggregate functions have only just begun, leaving the problem of selecting non-aggregated columns alongside `MAX(...)` for the next class (with deeper coverage of joins in the next chapter).

This lecture continues SQL querying across multiple tables, progressing from Cartesian products and explicit `JOIN` conditions to `USING` and `NATURAL JOIN`, along with the schema-design pitfalls of `NATURAL JOIN`. It then covers sorting query results with `ORDER BY`, filtering multiple discrete values with `IN`, and introduces aggregate (group) functions (`MAX`, `MIN`, `SUM`, `AVG`, `COUNT`).

## Topic Map
- Recap of Basic SQL Query Structure
  - `SELECT` (projection), `FROM` (tables / Cartesian product / join), `WHERE` (filtering)
- Multi-Table Queries and Aliases
  - Cartesian product (`FROM movie, director`) and mandatory `WHERE` filtering
  - Qualifying ambiguous column names with dot notation (`movie.person_id`)
  - Table aliases (`AS`, optional keyword) and column display aliases
  - Explicit `JOIN` (`ON` / `WHERE`)
- Shorthand Join Forms: `USING` and `NATURAL JOIN`
  - Motivation: scaling to large schemas (teacher cites a 586-table database)
  - `JOIN ... USING (attr)` for identically named join columns
  - `NATURAL JOIN` for automatic matching on all common attribute names
  - Comparison of output attribute counts (`JOIN ... ON` vs. `NATURAL JOIN`)
  - Pitfalls of `NATURAL JOIN`: unintended name collisions (`name`, `actor` vs. `director` example) and schema naming rules
- Sorting Query Results (`ORDER BY`)
  - `ASC` (default) vs. `DESC`
  - Multi-column tie-breaker sorting (`release_year DESC, imdb_rating DESC, name ASC`)
- Filtering with `WHERE` and `IN`
  - Clause order: `WHERE` before `ORDER BY`
  - `OR` vs. `AND` for single-valued attributes; `IN (...)` shorthand
- Aggregate (Group) Functions
  - Concept: mapping a set of row values to a single summary value
  - Core functions: `MAX`, `MIN`, `SUM`, `AVG`, `COUNT`
  - Worked example: maximum box office collection in 2026
  - Open problem for next class: displaying other columns (e.g., movie `name`) alongside `MAX(...)`

## Detailed Notes

### 1. Recap: Multi-Table Queries, Ambiguity, and Aliases
The teacher begins by reviewing the core clauses covered so far: `SELECT` chooses attributes (projection), `FROM` specifies one or more tables (combined via Cartesian product or `JOIN`), and `WHERE` filters tuples.

When querying attributes from two tables (for example, movie names, genres, and release years from `movie`, alongside director names and award counts from `director`), we must combine the tables:
- **Cartesian product:** `FROM movie, director` forms all pairs of tuples from both tables (analogous to set product $A \times B$). Because most combinations are invalid, a `WHERE` clause is required to keep only matching records.
- **Resolving ambiguous attribute names:** If both `movie` and `director` contain `person_id`, writing `WHERE person_id = person_id` is ambiguous. You must qualify each column using dot notation: `movie.person_id = director.person_id`.
- **Table aliases:** Long table names can be shortened for the scope of a query using `AS` (or simply a space):
  ```sql
  SELECT m.name, d.director_name AS "Director Name"
  FROM movie AS m, director AS d
  WHERE m.person_id = d.person_id;
  ```
  - `FROM movie m, director d` (without `AS`) works identically.
  - Table aliases are temporary for that query and are not displayed in the output.
- **Column aliases:** To present stored names such as `director_name` cleanly without underscores, `AS "Director Name"` (single or double quotes for a string/header with spaces) renames the column in the query output.
- **Explicit `JOIN`:** The same query can use `FROM movie m JOIN director d` with a matching condition (`ON` or `WHERE`; if omitted, all pairs are combined).

### 2. Shorthand Joins: `USING` and `NATURAL JOIN`
In real-world systems, schemas can be huge (the teacher notes working with a government database containing 586 tables). Joining $n$ tables with explicit `WHERE` or `ON` equality conditions requires at least $n - 1$ join conditions (for example, 4 tables need at least 3 join conditions), plus any extra filter conditions.

- **`JOIN ... USING`:** When both tables share a join column with the exact same name (`person_id`), `USING` avoids repeating `m.person_id = d.person_id`:
  ```sql
  SELECT *
  FROM movie JOIN director USING (person_id);
  ```
  SQL matches rows where the `person_id` values are equal across both tables.

- **`NATURAL JOIN`:** Requires no `ON`, `USING`, or `WHERE` join condition at all (described by the teacher as a "buy one, get one free" offer):
  ```sql
  SELECT *
  FROM movie NATURAL JOIN director;
  ```
  SQL automatically finds all attributes that have the same name in both tables and joins rows where all of those common attributes have equal values.

#### Attribute Count Difference
Suppose `movie` has 6 attributes (`movie_id`, `name`, `genre`, `imdb_rating`, `release_year`, `person_id`) and `director` has 5 attributes (including `person_id`):
- **Regular `JOIN` (`ON` / `WHERE`) vs. `NATURAL JOIN`:** Under `SELECT *`, the teacher remarks that a regular join shows 9 attributes *(note: $6 + 5 = 11$ attributes for an explicit `ON`/`WHERE` join or Cartesian product, or $10$ if `JOIN ... USING` deduplicates the shared column)*, whereas `NATURAL JOIN` definitely merges the common `person_id` column and returns **10 attributes** (all 6 from `movie` plus the 4 remaining attributes from `director`).

#### Pitfalls of `NATURAL JOIN` and Schema Design Rules
Because `NATURAL JOIN` matches on *every* attribute name that appears in both tables, coincidental name collisions cause bugs:
1. **Different meanings with the same name:** If both `movie` and `director` happen to name their respective title/person column `name`, `NATURAL JOIN` assumes they represent the same concept and requires `movie.name = director.name`, even though their domains are different.
2. **Actor vs. Director example:** Suppose `actor` and `director` each have 5 attributes:
   - 4 identically named attributes: `person_id`, `birth_year`, `num_of_films`, `num_of_awards`
   - 1 differently named attribute each: `actor_name` (in `actor`) and `director_name` (in `director`)
   - Running `actor NATURAL JOIN director` produces 6 columns in the header (`person_id`, `birth_year`, `num_of_films`, `num_of_awards`, `actor_name`, `director_name`), but requires **all 4** common columns to match simultaneously. A person would only appear if they acted in and directed the *exact same* number of films and won the *exact same* number of awards in both roles. Because that is practically impossible, SQL returns an empty (blank) table with 0 tuples.

**Design takeaway:** In a well-designed database, attributes with the same meaning/domain across tables should share the exact same name, while attributes with different meanings/domains must be given distinct names. (The teacher adds that `JOIN` will be covered in much greater depth in the next chapter.)

### 3. Sorting Results with `ORDER BY`
By default, query results appear in insertion order or primary-key order. To sort output rows by specific attributes, use `ORDER BY`:

- **Single-column ordering:**
  ```sql
  SELECT *
  FROM movie
  ORDER BY release_year DESC;
  ```
  - `ASC` sorts in ascending order (smallest/oldest first, e.g., 1980 before 2026) and is the **default** when no direction keyword is given.
  - `DESC` sorts in descending order (largest/newest first).

- **Multi-column (tie-breaker) ordering:** If multiple movies share the same `release_year` (e.g., many movies in 2026), we can break ties by `imdb_rating` (highest first) and then alphabetically by `name`:
  ```sql
  SELECT *
  FROM movie
  ORDER BY release_year DESC, imdb_rating DESC, name ASC;
  ```
  SQL sorts first by `release_year DESC`; only rows with equal `release_year` are ordered by `imdb_rating DESC`; and only rows tied on both are ordered by `name ASC` (omitting `ASC` after `name` behaves identically).

### 4. Filtering Multiple Values with `WHERE` and `IN`
When filtering rows before sorting, `WHERE` must appear **before** `ORDER BY` (filter the tuples first, then sort the surviving tuples).

To select movies whose `genre` is either `'Action'` or `'Thriller'`:
- Using `genre = 'Action' AND genre = 'Thriller'` would look for a single movie having both values simultaneously in one `genre` field.
- Using `OR` (`genre = 'Action' OR genre = 'Thriller'`) matches either genre.
- **Using `IN`:** When matching against a list of values, `IN` is cleaner and more compact:
  ```sql
  SELECT *
  FROM movie
  WHERE genre IN ('Action', 'Thriller')
  ORDER BY release_year DESC, imdb_rating DESC, name ASC;
  ```
  Additional genres (e.g., `'Fiction'`, `'Rom-com'`, `'Dark-com'`) can simply be added inside the `IN (...)` list.

### 5. Aggregate (Group) Functions
Aggregate functions (also called **group functions**) take a set of values across multiple tuples and compute a single summary value.

The five aggregate functions introduced are:
- `MAX(col)`: maximum value
- `MIN(col)`: minimum value
- `SUM(col)`: sum of values
- `AVG(col)`: average value
- `COUNT(col)`: number of entries in the column

#### Worked Example: Highest Box Office Collection in 2026
To find the highest `box_office_collection` among movies released in 2026:
```sql
SELECT MAX(box_office_collection)
FROM movie
WHERE release_year = 2026;
```
1. `WHERE release_year = 2026` filters the table to 2026 releases.
2. `MAX(box_office_collection)` aggregates all remaining `box_office_collection` values into a single result table containing **1 attribute** and **1 row**.

#### Open Problem (Deferred to Next Class)
A student asks how to display *which* movie earned that maximum collection (for instance, selecting `name` alongside `MAX(box_office_collection)`). The teacher notes that simply writing `SELECT name, MAX(box_office_collection)` causes an issue and does not work directly; explaining why and how to solve it will be covered in the next class.

## Exam / Important Points
- Always qualify shared column names (e.g., `m.person_id = d.person_id`) in multi-table `WHERE`/`ON` conditions to avoid ambiguity errors.
- Remember the difference between explicit joins and `NATURAL JOIN`: `NATURAL JOIN` eliminates duplicate common columns in `SELECT *` and joins on **all** identically named columns, which can silently produce wrong results or an empty table if unrelated columns share a name (such as `name`, `num_of_films`, or `num_of_awards`).
- Good database design rule: use identical names for attributes with the same meaning/domain across tables, and distinct names for attributes with different meanings/domains.
- `ORDER BY` defaults to `ASC` when neither `ASC` nor `DESC` is written.
- `WHERE` filtering happens before `ORDER BY` sorting.
- For matching multiple values in a single column, `IN (...)` is equivalent to chaining `OR` conditions (do not mistakenly use `AND`).
- Aggregate functions return a single value per group/set; you cannot naively mix non-aggregated columns like `name` with `MAX(...)` in the `SELECT` list.

## Announcements & Logistics
- **Lab class & holiday:** Students asked about the upcoming lab class ("tomorrow"). The teacher acknowledged lab resource constraints (labs have not started properly yet) and noted that next Wednesday's lab falls on the Shab-e-Miraj holiday, joking that he would look into it and reassuring students not to stress because the first lab will be light.
- **Campus WiFi test:** Near the start of class (00:48 to 01:18), the teacher mentioned a new WiFi SSID visible in the network list and said he would share its credentials after class to test load capacity when many students connect simultaneously.
- **Next class:** Will explain the issue with combining non-aggregated attributes (such as `name`) with aggregate functions like `MAX(...)`, and continue aggregate functions. Joins will also be revisited in detail in the next chapter.

## Open Questions / Unclear Parts
- **02:53 to 04:47:** Extended pause while the teacher handled a phone call; background student conversation omitted.
- **34:15 to 36:15:** Extended background chatter during a classroom break/interruption while the teacher stepped away briefly; no lecture content missed.
