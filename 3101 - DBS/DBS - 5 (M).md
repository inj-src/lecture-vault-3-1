---
course: "CSE 3101: Database Systems (DBS), taught by a different teacher (M) than the other DBS classes"
class: "DBS - 5 (M)"
duration: "28:53"
---
# DBS - 5 (M): Database Design Using the ER Model

## Overview
Subject check: DBS (confidence: high; the lecture explicitly covers Chapter 6 "Database Design Using the ER Model", building on the relational model, primary keys, and foreign keys).

Continuity: Recaps that students have already learned the relational model, tables/relations, primary keys, and foreign keys from the other teacher; begins Chapter 6 (ER Model) from the start and notes that Normalization (Chapter 7) will be covered later.

This lecture introduces database design using the Entity-Relationship (ER) model and contrasts it with the relational model. It walks through the three phases of database design, explains entity sets, relationship sets, descriptive attributes, and relationship degrees, classifies complex attributes, and concludes with the four mapping cardinality constraints and their ER diagram notations.

## Topic Map
- Database Design Using the ER Model (Chapter 6)
  - Relational Model vs. ER Model
  - Phases of Database Design
    - Initial Phase: User Requirement Analysis
    - Second Phase: Choosing a Data Model & Conceptual Schema
    - Final Design Phase: Logical Design & Physical Design
    - Design Decisions (Business vs. Computer Science) and "Good" Design Criteria
    - Design Alternatives & Approaches (ER Model, Normalization)
  - Entity Sets
    - Definition of Entity and Entity Set
    - Primary Key and ER Box Notation
  - Relationship Sets
    - Definition and Diamond Notation
    - Descriptive Attributes (Attributes on a Relationship Set)
    - Degree of a Relationship Set (Binary vs. Ternary / Non-binary)
  - Complex Attributes
    - Simple vs. Composite Attributes
    - Derived Attributes
    - Multi-valued Attributes
    - ER Diagram Notation for Complex Attributes
  - Mapping Cardinality Constraints
    - One-to-One (1:1)
    - One-to-Many (1:N)
    - Many-to-One (N:1)
    - Many-to-Many (M:N)
    - Arrow Notation Rules

## Detailed Notes

### 1. Relational Model vs. ER Model
- In the **Relational Model**, data is represented using tables, where each table is called a *relation*.
- In the **Entity-Relationship (ER) Model**, each table/object is treated as an *entity* (or entity set), and *relationships* are explicitly created between them.

### 2. Phases of Database Design
Designing a database requires multiple structured phases rather than jumping straight to implementation:

1. **Initial Phase (User Requirement Analysis):**
   - Before designing, the designer must gather and analyze what the user wants.
   - Example: When designing a database for a company, the designer must consult administrators, staff, and end users to collect everyone's requirements.

2. **Second Phase (Choosing a Data Model & Conceptual Schema):**
   - **Choosing a Data Model:** Select the appropriate model for the task: Relational model, ER model (ER diagram), or Object-Oriented concepts.
   - **Applying Model Rules:** Apply the rules of the chosen model. For the relational model, this means creating tables, defining attributes/columns, applying integrity constraints, and specifying primary keys and foreign keys.
   - **Fully Developed Conceptual Schema:**
     - *Schema vs. Instance (recap):* A **schema** is the logical representation of the database; an **instance** is the set of records stored in the database at a particular point in time.
     - Developing the conceptual schema also requires analyzing **functional requirements**: what operations and transactions will run on the database.

3. **Design Phase (Final Phase: Logical & Physical Design):**
   - **Logical Design:** Deciding on the database schema (which relations to keep, their constraints, and logical representation).
     - Involves two distinct types of decisions:
       - **Business decision:** Deciding *which attributes* should be recorded in the database. Example: For a `student` table, deciding whether to store `ID`, `name`, `department`, or `blood_group` (e.g., blood group might be omitted if unnecessary).
       - **Computer Science decision:** Deciding *what the schemas should be* and *how attributes and relationships should be structured* across them.
     - Criteria for a **good** database design:
       - No **redundancy** (the same information should not be repeated unnecessarily).
       - **Consistency** (no conflicting or inconsistent data).
       - **Completeness** (no incomplete data; if collecting data yields mostly missing values because users will not share certain information, that incomplete data should not be forced into the design).
   - **Physical Design:** Deciding how the database is stored on the physical device: which DBMS/database software to use, which language to use, and the physical storage layout (where and how files are stored).

4. **Design Alternatives & Approaches:**
   - A first draft usually contains redundancy or incompleteness; the designer evaluates multiple design alternatives and iteratively removes redundancy and missing data.
   - Two major design approaches mentioned: **ER Model** (Chapter 6, current focus) and **Normalization** (Chapter 7, upcoming).

### 3. Entity Sets
- **Entity:** An object or "thing" that exists and is distinguishable from other objects.
  - Example: In a class of 60 students, each student is a distinct entity (e.g., `(id1, A)`, `(id2, B)`, `(id3, C)`, ...).
  - Example for a university (RUET): entity sets could include `student`, `teacher`, `staff`, and `department` (e.g., administrative vs. non-administrative).
- **Entity Set:** A collection of entities of the same type sharing the same attributes (e.g., the `student` entity set containing all 60 students).
- **Primary Key:** An attribute (or set of attributes) that uniquely identifies each entity/tuple in an entity set (e.g., `ID` for `instructor` or `student`).
- **Examples from slides:**
  - `instructor` (`<u>ID</u>`, `name`, `salary`)
  - `course` (`<u>course_id</u>`, `title`, `credits`)
  - `student` (`<u>ID</u>`, `name`, `tot_cred`)
- **ER Block Diagram Notation:**
  - Drawn as a rectangle with the entity set name in the header and its attributes listed below. The primary key attribute is **underlined**.

```
+----------------+
|   instructor   |
+----------------+
| _ID_           |
| name           |
| salary         |
+----------------+
```

### 4. Relationship Sets and Descriptive Attributes
- **Relationship Set:** An association connecting two or more entity sets.
  - Worked example (`advisor`): Connects `instructor` (`ID`, `name`, `salary`) and `student` (`ID`, `name`, `tot_cred`) to represent which instructor advises which student.
  - Teacher's real-world comparison: In the textbook slide example (foreign university context), a student might have one or multiple advisors; at RUET, one course advisor is assigned to 60 students, and each of those 60 students has 1 course advisor.
- **ER Notation:** A **diamond** containing the relationship name (`advisor`), connected by straight lines to the participating entity set rectangles.

```
+------------+          / \          +-----------+
| instructor |---------<adv>---------|  student  |
+------------+          \ /          +-----------+
                         :
                  +-------------+
                  |    date     |
                  +-------------+
```

- **Descriptive Attributes (Attributes on a Relationship Set):**
  - A relationship set can have its own attributes separate from the entity sets.
  - Example: `date` (such as May 2008 or June 2007, indicating since when an instructor has been advising a student) is stored on the `advisor` relationship set rather than inside `student` or `instructor`.
  - **ER Notation:** Connected to the relationship diamond using a dotted line/dot notation.

### 5. Degree of a Relationship Set
- **Degree:** The number of entity sets that participate in a relationship set.
- **Binary Relationship Set (Degree = 2):** Connects 2 entity sets (e.g., `instructor` and `student` connected by `advisor`).
- **Non-binary / Ternary Relationship Set (Degree != 2, e.g., Degree = 3):**
  - Worked example: Suppose `instructor` (`Mr. X`) acts as an advisor for both `UG` (undergraduate) students and `PG` (postgraduate, e.g., Masters or PhD) students. If `advisor` connects `instructor`, `UG`, and `PG`, then 3 entity sets participate, giving **degree = 3** (a ternary relationship).

### 6. Complex Attributes
Attributes can be classified beyond simple single-valued columns:

1. **Simple vs. Composite Attributes:**
   - **Simple (Single-valued) Attribute:** Represents a single atomic value/column that is not subdivided.
   - **Composite Attribute:** An attribute that can be divided into smaller sub-attributes (components).
     - Note: Not to be confused with a *composite primary key* (where multiple columns combine to form a primary key).
     - Examples:
       - `name` splits into `first_name`, `middle_initial`, `last_name`.
       - `address` splits into `street`, `city`, `state`, `postal_code`.
       - `street` itself is composite and splits into `street_number`, `street_name`, `apartment_number`.
   - **ER Notation:** Sub-attributes are indented underneath their parent composite attribute inside the entity box.

2. **Multi-valued Attributes:**
   - An attribute that can hold multiple values for a single entity (e.g., one person can have multiple phone numbers).
   - **ER Notation:** Enclosed in curly braces, e.g., `{phone_number}`.

3. **Derived Attributes:**
   - An attribute whose value is computed/derived from another stored attribute rather than stored independently.
   - Example: `age` derived from `date_of_birth` using $\text{age} = \text{current\_date} - \text{date\_of\_birth}$.
   - **ER Notation:** Written with parentheses like a function, e.g., `age()`.

- **Complete ER Entity Box Example (with complex attributes):**
  - `<u>ID</u>` (underlined: primary key)
  - `name` (indented: `first_name`, `middle_initial`, `last_name`)
  - `address` (indented: `street` -> further indented: `street_number`, `street_name`, `apartment_number`; then `city`, `state`, `postal_code`)
  - `{phone_number}` (curly braces: multi-valued)
  - `date_of_birth`
  - `age()` (parentheses: derived from `date_of_birth`)

### 7. Mapping Cardinality Constraints
Unlike integrity constraints (primary key, foreign key, NOT NULL), **mapping cardinality constraints** define how many entities from one set can be associated with entities from another set in a binary relationship set. There are four types:

1. **One-to-One (1:1):**
   - An entity in set A associates with at most one entity in set B, and vice versa.
   - Example: One `person` has one `passport` (in general, ignoring special cases like dual citizenship where someone holds multiple passports), or one `student` has one `ID`.
   - **Notation:** Arrows on **both** sides pointing from the relationship diamond toward both entity sets.

2. **One-to-Many (1:N):**
   - One entity in set A can associate with many entities in set B, while each entity in B associates with at most one entity in A.
   - Example: One `advisor` (`instructor`) advises many `students` (e.g., 60 students).
   - **Notation:** Arrow pointing toward the **"one"** side (`instructor`/`advisor`), and a plain line (no arrow) on the **"many"** side (`student`).

3. **Many-to-One (N:1):**
   - Many entities in set A can associate with at most one entity in set B.
   - Example: Many `students` have only one `advisor`.
   - **Notation:** Plain line on the `student` ("many") side, and an arrow pointing toward the `advisor` ("one") side.

4. **Many-to-Many (M:N):**
   - Entities in set A can associate with many entities in set B, and entities in set B can associate with many entities in set A.
   - Example: `student` and `course` connected by `enroll` (or `takes`). One student enrolls in multiple courses (e.g., 5 courses in a semester), and one course is taken by multiple students.
   - **Notation:** Plain lines on **both** sides (no arrows on either side).

**Summary Rule for Arrow Notation:**
- An **arrow** pointing into an entity set means **"one"** (at most one).
- A **plain line** (no arrow) means **"many"**.

## Exam / Important Points
- Know the distinction between **schema** (logical representation) and **instance** (data stored at a given moment).
- Remember what makes a database design "good": no **redundancy**, **consistency**, and no **incompleteness**.
- Know the difference between **business decisions** (which attributes to record) and **computer science decisions** (what schemas and relationships to create).
- Distinguish **composite attributes** (one attribute broken into sub-parts, e.g., `name`, `address`) from **composite primary keys** (multiple columns forming a key).
- Remember the ER notation conventions taught in class:
  - **Underlined** attribute = Primary key.
  - **Indented** attributes = Sub-parts of a composite attribute.
  - **`{attribute}`** (curly braces) = Multi-valued attribute.
  - **`attribute()`** (parentheses) = Derived attribute.
  - **Dotted connection** on a relationship diamond = Descriptive attribute of the relationship set.
  - **Arrows on relationship lines**: Arrow points to the "one" side; plain line (no arrow) indicates the "many" side.

## Announcements & Logistics
None mentioned. (At the very end around 28:25, the teacher briefly asked students about what labs they have this semester, and students mentioned a 1.5-credit lab, possibly Object-Oriented, before the recording ended.)

## Open Questions / Unclear Parts
- **26:55 - 28:53:** The last two minutes contain noticeable student chatter and laughter in the background, making some student remarks and the teacher's brief lab inquiry at the very end partially muffled.
