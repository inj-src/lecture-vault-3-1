---
course: "CSE 3101: Database Systems (DBS)"
class: "DBS - 4"
duration: "38:57"
---
# DBS - 4: Keys in the Relational Model

## Overview
Subject check: DBS (confidence: high; covers relational model keys including super key, candidate key, primary key, natural vs. surrogate keys, and foreign key / referential integrity constraints)

Continuity: Recapped last class on the relational model (relation/table, tuple/row, attribute/column) and file-system data redundancy; announced next class will practice identifying primary and foreign keys on a sample database schema (though Wednesday's class may be taken by another teacher or adjusted due to official duty), plus a combined lab orientation tomorrow at 12:30 PM.

This lecture builds directly on the introduction to the relational model by explaining why and how tuples in a relation must be uniquely identified. It progresses through the hierarchy of relational keys (Super Key, Candidate Key, Primary Key), discusses design trade-offs including natural versus surrogate keys, and introduces Foreign Keys as referential integrity constraints across tables.

## Topic Map
- Relational Model Recap
  - Organization options (structured, semi-structured, unstructured, object-oriented)
  - Core terms: Relation (Table), Tuple (Row), Attribute (Column)
- Motivation for Keys
  - Distinguishing objects/tuples
  - Preventing data redundancy
- Super Key
  - Definition and purpose
  - Schema vs. Instance (revisited with Movie Database example)
  - Worked evaluation of attribute sets (`Movie` and `Director` tables)
- Candidate Key
  - Minimal Super Key (removing redundant attributes)
  - Evaluating candidate keys on `Movie` and `Person` examples
- Primary Key
  - Selection criteria from Candidate Keys (simplicity, processing efficiency, stability, availability)
  - Natural Key vs. Surrogate Key (examples: `NID`, `DOI`, `ISBN` vs. `M_ID`, `D_ID`, student roll numbers)
  - Constraints: Unique and Not Null (meaning of `NULL`)
  - Schema notation (underlining)
- Foreign Key (Referential Integrity Constraint)
  - Purpose: enforcing data integrity across tables (beyond merely linking tables)
  - Referenced (Parent/Mother) vs. Referencing (Child) relations
  - Blocking non-existent references on insert

## Detailed Notes

### 1. Relational Model Recap
The teacher reviewed how data can be arranged using various models: structured, semi-structured, unstructured, and object-oriented. The most popular and foundational model is the **Relational Model**, where three core terms map to table concepts:
- **Relation**: A table in database terminology.
- **Tuple**: A row in a table, representing the complete set of related values for a single object or entity (e.g., one person's name, birth year, CGPA, and section).
- **Attribute**: A column (column name) representing a specific property or characteristic of the object being modeled.

### 2. Motivation for Keys
Every tuple in a table represents a distinct object (such as a person or a movie). We must be able to distinguish one tuple from another (just as students are assigned roll numbers so each student can be uniquely identified).
- **Connection to file-system drawbacks**: The biggest issue with storing data together in traditional systems is **data redundancy**. If tuples cannot be uniquely distinguished from one another, duplicate/redundant records cannot even be detected.
- This requirement gives rise to the concept of **Keys** (*chabi*).

### 3. Super Key
- **Purpose**: Just like Candidate Keys and Primary Keys, the sole purpose of a Super Key is to uniquely identify every tuple in a relation.
- **Definition**: A set (collection) of one or more attributes through which every tuple in a table can be uniquely identified. A Super Key is allowed to contain extra (unnecessary) attributes as long as the set as a whole uniquely identifies each tuple.

#### Running Example: Movie Database
The teacher set up a **Movie Database** containing tables such as `Movie` and `Director` (and mentioned others like `Producer`):
- `Movie` attributes: `M_ID`, `Movie_Name`, `Genre`, `Release_Year`, `Industry`, `IMDB_Rating`
- `Director` attributes: `D_ID`, `D_Name`, `Birth_Year`, `Death_Year`, `Awards`

#### Schema vs. Instance (Revisited)
- Showing only the table names and attribute lists (without actual data rows) represents the **Database Schema** (currently incomplete, since constraints are not yet specified).
- Viewing the actual data stored inside those tables at a specific moment (e.g., 100 movies currently in the `Movie` table and the current rows in `Director`) represents the **Instance** at that moment, which changes seconds later as new movies are added or updated.

#### Worked Examples: Testing Super Keys
The teacher evaluated several attribute sets to see whether they qualify as Super Keys:
1. $\{\text{M\_ID}, \text{Genre}\}$: **Yes, Super Key.** Since each movie has a unique `M_ID`, adding `Genre` still uniquely identifies every tuple. (`Genre` is redundant here, but a Super Key allows extra attributes.)
2. $\{\text{Movie\_Name}, \text{Genre}, \text{Release\_Year}\}$: **No.** Two movies with the same name and genre can be released in the same year across different film industries (e.g., remakes in different industries).
3. $\{\text{D\_Name}, \text{Birth\_Year}, \text{Awards}\}$: **No.** By coincidence, two directors can share the same name, birth year, and total number of awards. Relying on this risks collisions.
4. $\{\text{M\_ID}\}$: **Yes, Super Key.** The ID is explicitly created so that no two movies share an `M_ID`.
5. $\{\text{Movie\_Name}, \text{Genre}, \text{Release\_Year}, \text{Industry}\}$: **Yes, Super Key** (under practical real-world assumptions). Within the *same* film industry in the *same* year, two movies with the exact same name do not normally release (due to naming conflicts and publicity confusion).

### 4. Candidate Key
- **Problem with Super Keys**: A Super Key like $\{\text{M\_ID}, \text{Genre}\}$ includes extra attributes that contribute nothing to unique identification.
- **Definition**: A **minimal Super Key**. If we strip away all redundant attributes from a Super Key so that removing even one remaining attribute breaks unique identification, the resulting minimal set is a **Candidate Key**.
- **Evaluating the earlier Super Keys**:
  - $\{\text{M\_ID}, \text{Genre}\}$: **Not a Candidate Key** (removing `Genre` still leaves $\{\text{M\_ID}\}$, which uniquely identifies tuples).
  - $\{\text{M\_ID}\}$: **Candidate Key** (only one attribute; removing it leaves nothing).
  - $\{\text{Movie\_Name}, \text{Genre}, \text{Release\_Year}, \text{Industry}\}$: **Not a Candidate Key** (`Genre` can be removed without losing uniqueness).
  - $\{\text{Movie\_Name}, \text{Release\_Year}, \text{Industry}\}$: **Candidate Key**. Removing any single attribute breaks uniqueness:
    - Without `Movie_Name`: an industry releases many movies in the same year.
    - Without `Industry`: different industries can release same-named movies in the same year.
    - Without `Release_Year`: the same industry can release a remake or tribute with the same name 20 years later.

### 5. Primary Key
In practice, we do not implement Super Keys or Candidate Keys directly; instead, they lead us to the **Primary Key**.
- **Why "Candidate" Key?**: A single table often has multiple Candidate Keys. For example:
  - In `Movie`: $\{\text{M\_ID}\}$ and $\{\text{Movie\_Name}, \text{Release\_Year}, \text{Industry}\}$.
  - In a `Person` table: `Roll_Number`, `NID_Number`, `Birth_Registration_Number`, `Mobile_Number`, `Email_Address`.
  - These are all "candidates" competing for the single role of **Primary Key**. The database designer selects **one** Candidate Key as the Primary Key.

#### Criteria for Choosing the Primary Key
1. **Minimal attributes / Simplicity**: Prefer a single-attribute key (e.g., `M_ID`) over a multi-attribute composite key (e.g., `Movie_Name`, `Release_Year`, `Industry`).
2. **Efficient processing / Data type**: Numeric or fixed-length limited-digit IDs (e.g., `NID_Number` or `Mobile_Number`) are easier and faster to index/compare than long variable-length strings (e.g., `Email_Address`).
3. **Stability and Mandatory Availability**:
   - Avoid attributes whose values change frequently (e.g., `Mobile_Number`, `Email_Address`).
   - Avoid attributes that may be missing for some entities (e.g., ordinary citizens in a general public application who do not own a mobile phone or have an email address).

#### Natural Key vs. Surrogate Key
- **Natural Key**: A key built from attributes that naturally exist in the real world outside the database. Examples mentioned: `NID_Number`, `Mobile_Number`, `Email_Address`, `ISBN` (International Standard Book Number for books), and `DOI` (Digital Object Identifier for research papers/digital objects).
- **Surrogate Key**: An artificial identifier created purely by the system/database that has no independent real-world existence (named after the idea of a surrogate). Examples: `M_ID`, `D_ID`, and university roll numbers (which carry no meaning outside the university). When no clean natural key is suitable, a surrogate key is introduced to guarantee unique rows.

#### Primary Key Constraints & Notation
A Primary Key enforces two strict rules:
1. **Unique**: No duplicate values are allowed (blocks duplicate entries).
2. **Not Null**: A value must always be provided; `NULL` is not allowed.
   - **What is `NULL`?**: Used when an attribute's value is currently unknown/unavailable (e.g., you watched *Toofan* and do not yet know the director's ID) or does not apply to that entity (e.g., a person who does not use a mobile phone).
- Note on other Candidate Keys: If another column (like `Email` or `Mobile_Number`) also needs to disallow duplicates without being the Primary Key, a separate `UNIQUE` constraint can be declared on it.
- **Notation**: In relational schemas, Primary Key attributes are **underlined**:
  - `Movie`: $\underline{\text{M\_ID}}$
  - `Director`: $\underline{\text{D\_ID}}$

### 6. Foreign Key (Referential Integrity Constraint)
- **Analogy**: Like a "foreigner" visiting another country, a **Foreign Key** is the Primary Key of one table placed inside another table.
- **Example**: To record who directed each movie, we add `D_ID` (the Primary Key of `Director`) as an attribute inside the `Movie` table.
- **Common Misconception**: Many students say a Foreign Key exists "to create a relationship between tables." In reality, simply storing `D_ID` inside `Movie` already lets you relate the two tables. The true purpose of declaring a Foreign Key is **enforcing data integrity**.
- **How it works**: Suppose you insert a new movie (e.g., `M_ID = 333`) whose director is not yet recorded in the `Director` table. Or recall the earlier student-department example where an over-enthusiastic student entered a non-existent department code like `"CS"` instead of `"CSE"`. A Foreign Key **blocks** inserting any `D_ID` into `Movie` that does not already exist in `Director`'s Primary Key (unless left `NULL`, if allowed). You must first insert the director into `Director`, and only then reference their `D_ID` in `Movie`.
- **Formal Name**: **Referential Integrity Constraint**
  - **Referential**: Refers to the Primary Key of another table.
  - **Integrity**: Preserves data accuracy and consistency.
  - **Constraint**: Restricts/blocks invalid inserts.
- **Table Roles**:
  - **Referenced Relation** (Parent / Mother table): The table whose Primary Key is being pointed to (e.g., `Director`).
  - **Referencing Relation** (Child table): The table holding the Foreign Key (e.g., `Movie`).

## Exam / Important Points
- **Super Key vs. Candidate Key**: Every Candidate Key is a Super Key, but a Super Key is only a Candidate Key if it is *minimal* (contains no extra/redundant attributes).
- **Choosing a Primary Key**: Prefer keys that are minimal, immutable (do not change over time), and guaranteed to exist for every tuple (never `NULL`).
- **Two rules of a Primary Key**: Must be both **Unique** and **Not Null**.
- **Foreign Key purpose**: Do not answer only "to create relationships"; emphasize that it enforces the **Referential Integrity Constraint** by preventing references to non-existent tuples in the referenced (parent) table.
- **Schema Notation**: Primary keys are indicated by **underlining** the attribute(s).
- **Next class preview**: The teacher will present a database schema and ask students to identify the Primary Keys and Foreign Keys.

## Announcements & Logistics
- **Student Information**: The teacher reminded the class (via CR) to send four details for all students via WhatsApp: Name, Roll Number, Email Address, and Phone Number.
- **Lab Orientation Tomorrow (12:30 PM)**: Because the class has not yet covered enough foundational concepts to jump into SQL commands, tomorrow's morning lab (8:00 AM) is replaced for this week by a combined session for all 60 students at **12:30 PM** (for one period). Students should check the routine for an available room (e.g., rooms ending in 10, 20, 30, or 40) and inform the teacher. The session will cover the lab format, marks breakdown, and expectations.
- **Next Theory Class (Wednesday)**: Scheduled for Wednesday, though the teacher noted he will be away on official duty on Wednesday, so the class may be taken by another teacher or rescheduled.

## Open Questions / Unclear Parts
- **29:43**: The teacher gave a recent movie title as an example when illustrating inserting a movie whose director is not yet in the `Director` table; the title was slightly unclear in the audio (sounded like *Roid* or *Roit*).
- **36:40 - 38:00**: Exact room number for tomorrow's 12:30 PM lab orientation was left for students to check against the routine and confirm with the teacher.
