---
course: "CSE 3102: Database Systems Sessional (DBS Lab)"
class: "DBS Lab - 1"
duration: "39:28"
---
# DBS Lab - 1: Lab Orientation, Tools Setup, and Evaluation Policy

## Overview
Subject check: DBS (confidence: high; the teacher explicitly discusses primary and foreign keys, SQL commands for creating/inserting/fetching data, XAMPP with MariaDB/MySQL, and MySQL Workbench for the Database Systems lab).

Continuity: The teacher confirmed that the previous theory class covered primary keys and foreign keys (noting this section has only had about 3 classes and has not yet covered SQL commands, unlike another section). Next week's first hands-on lab will stay lightweight (getting familiar with the database tools and testing primary/foreign key constraints in practice), with SQL querying labs starting once commands are taught in theory.

This lecture is the introductory orientation for the Database Systems (CSE 3101) lab, explaining the pedagogical philosophy, required software stack, weekly workflow, and grading structure. The teacher emphasized hands-on learning, genuine effort over rote output checking, and maintaining a lightweight Google Doc record for course-file compliance.

## Topic Map
- Lab Philosophy & Interaction Model
  - Moving from one-way theory lectures to hands-on (*hate-kolome*) verification
  - Live one-to-one debugging during lab hours
  - Lab PCs vs. personal laptops and open-resource lab finals
- First Lab Goal & Continuity with Theory
  - Practical verification of primary key and foreign key constraints
  - Progression to SQL queries on pre-built sample databases (e.g., movies database)
- Software & Platform Options
  - Option 1: XAMPP (Cross-platform, Apache, MariaDB/MySQL, Perl, PHP)
  - Option 2: MySQL Workbench (flexibility and database visualization)
- Weekly Workflow & Google Doc Lab Log
  - No hard-copy lab reports required
  - Single cumulative Google Doc for OBE/accreditation course files
  - Required per-problem format (prompt, copyable SQL text, output screenshot)
  - Caution against unverified AI-generated table-creation scripts
- Lab Session Time Management
  - First 2 hours: guided work, Q&A, early sign-off allowed
  - Last 30 minutes: strict evaluation-only window, silent environment
- Grading Breakdown & Authenticity Policy
  - Overall 100-mark lab structure (Attendance 10, Quiz 20, Performance 45, Viva 25)
  - 45-mark performance split (30 regular evaluation + 15 lab final)
  - Scaling from 50-60+ raw points and hidden color-coding for effort/authenticity
  - Allowed resources (documentation, syntax lookup) vs. penalized copying/full-solution AI use
- Scheduling & Today's Logistics
  - Section responsibility until before the mid-semester break
  - Attendance granted to everyone for today's orientation

## Detailed Notes

### 1. Lab Philosophy and Interaction Model
- **Hands-on (*hate-kolome*) verification**: Theory classes are largely one-way (the teacher speaks while students listen). The lab exists so students can test whether what was taught in class actually works in practice and immediately ask *why* if something behaves unexpectedly.
- **One-to-one live support**: Unless interrupted by urgent departmental meetings (the teacher arrived slightly late today due to a meeting with the department head), the teacher remains in the lab for the full session, walking around to help students debug setup or query issues on the spot.
- **Lab PCs vs. personal laptops**:
  - The department prefers students to use the pre-configured lab PCs; the teacher has submitted a software list for lab setup (currently in progress).
  - The teacher personally prefers students bringing their own laptops if convenient, so all code and setup stay on one familiar machine, which can also be used in the lab final. If the lab PCs present genuine technical barriers, personal laptops will be allowed.
- **Open-resource lab final**: In the teacher's lab final, students may bring and use any personal notes (*khata*), cheat sheets (*chotha*), or previously written code.

### 2. Continuity and Progression of Lab Topics
- **Current status**: This section has had roughly 3 theory classes so far and has covered up to **primary keys** and **foreign keys**, but has not yet covered SQL commands (`CREATE`, `INSERT`, `SELECT`). (Another section that had 3 dedicated classes has already progressed into database commands.)
- **Next lab (first hands-on session)**: Intentionally lightweight.
  1. Explore the chosen database tool interface (where to write commands, run them, and view results).
  2. Put primary key and foreign key theory into practice:
     - **Primary key**: Confirm that duplicate key entries are actually rejected.
     - **Foreign key**: Confirm referential integrity against a parent ("mother") table, verifying that a child table cannot reference an object/record that does not exist in the parent table, and checking whether constraints were actually created properly.
- **Subsequent labs**: Once SQL commands are covered in theory, labs will focus on querying realistic databases rather than rebuilding tables from scratch.
  - *Teacher's example*: Given a movie database, write queries to retrieve all movies released in 2026, filter specifically for the Thriller genre, and sort them by IMDb rating so the highest-rated movie appears at the top.

### 3. Software and Platform Setup
Students need to install **at least one** of the following two options on their personal machines (or both) before the next lab using a standard installer ("Next, Next, I agree"). Any configuration issues (such as port conflicts) will be addressed via the common course platform once the teacher has time after an upcoming workshop and CSE Fest, or handled directly in the lab.

1. **XAMPP** (cross-platform web/database stack):
   - **X**: Cross-platform (multi-OS support)
   - **A**: Apache (web server)
   - **M**: **MariaDB** or **MySQL** (the database component, which is the main focus for this course)
   - **P**: Perl
   - **P**: PHP
2. **MySQL Workbench**:
   - Provides greater flexibility and built-in **database visualization** features.

### 4. Lab Log (Google Doc) and Pre-Built Schemas
- **No hard-copy lab reports**: The teacher never collects physical/printed lab reports or written assignments.
- **Why a digital log is still required**: Departmental OBE (Outcome-Based Education) and accreditation processes require a separate **course file** for the lab containing evidence of student work, and external review teams may inspect evaluation records.
- **Single cumulative Google Doc**:
  - Maintain **one** Google Doc for the entire semester, adding each lab's work sequentially under its date/session.
  - Include a clean cover page (if using an AI tool to generate a cover page with the university logo, verify that the logo and motto, such as RUET's "Heaven's Light is Our Guide", are not corrupted into garbled/unreadable text).
  - **Entry format for every assigned query/problem**:
    1. The **problem statement** given by the teacher.
    2. The **SQL command** pasted as **plain text** (not an image/screenshot, so you can easily copy and reuse your own queries later).
    3. A **screenshot of the execution output**.
  - Updating the doc takes about **5 to 7 minutes** if done during or immediately after the lab. Do not defer it until the end of the semester. There are no separate marks awarded for the Google Doc itself.
- **Pre-built schemas from the teacher**: After the first lab, the teacher will provide a PDF (or resource) with the database schema and data ahead of each lab so students do not waste every session repeating `CREATE TABLE` and `INSERT` statements.

### 5. Lab Session Time Split (2.5 Hours)
- **First 2 hours (Guided Work Window)**:
  - Tasks are assigned at the start (or shared ahead of time; pre-lab preparation is optional).
  - The teacher actively answers all questions and helps troubleshoot.
  - Students who finish early may show their work during this window and leave respectfully once checked, or stay quietly to read/code.
- **Last 30 minutes (Strict Evaluation Window)**:
  - **No interruptions or troubleshooting questions** are permitted during the final 30 minutes.
  - The teacher evaluates remaining students sequentially, starting from any arbitrary position in the room (front, back, middle, etc.).
  - **Silence requirement**: Students must not whisper or chat across the room. Even low background chatter from many students builds into loud noise that disrupts concentration while reading multi-level SQL queries.

### 6. Evaluation, Scaling, and Effort/Authenticity Policy
- **Overall Lab Course Marks (100 total)**:
  - Attendance: $10$
  - Quiz: $20$
  - Lab Performance (Regular Evaluation + Lab Final): $45$
  - Board / Viva: $25$
- **Breakdown of the 45-mark Lab Performance component**:
  - **Regular Lab Evaluation**: $30$ marks
  - **Lab Final**: $15$ marks (will contain at least 3 difficulty levels/tiers of problems, from basic to advanced)
- **Raw-to-scaled scoring**:
  - Across regular labs, cumulative raw scores typically reach **50 to 60+ points** (and rarely near 100), which are scaled down to the $30$-mark regular component. Scaling from a larger raw total (e.g., 60 scaled to 30) ensures students lose very few final marks from minor slips compared to scaling from a small base (e.g., 10).
- **Code-first grading & color-coding**:
  - The teacher primarily inspects the **SQL code directly** rather than relying only on outputs (running code only when an output is questionable).
  - Alongside numeric marks, the teacher maintains a private **color-coding system** across labs to track each student's working habits and authenticity over time.
- **Allowed vs. penalized help**:
  - **Encouraged**: Asking the teacher when stuck; looking up syntax on W3Schools or documentation; even asking an AI tool solely for syntax (e.g., how sorting/ordering syntax works) and then experimenting with it yourself.
  - **Penalized**: Copying from a classmate, or pasting the entire lab problem into an AI to obtain the complete answer (even if you also ask the AI for a line-by-line explanation to prepare for questions).
  - Because effort and genuine learning drive the final evaluation, a student who honestly completes **7 out of 10** tasks on their own can earn a higher grade than a student who submits **10 out of 10** copied or AI-solved queries.

## Exam / Important Points
- **Lab Final format**: Open-resource (notes, cheat sheets, and prior code allowed), worth **15 marks**, containing at least **3 tiers of problems** (progressive difficulty).
- **Caution on AI-generated SQL in exams**: In a previous batch's lab final, students blindly generated `CREATE TABLE` scripts via AI containing unfamiliar constraints, failed to create tables, and could not debug the errors. Always understand every command and constraint you run.
- **Do not memorize SQL syntax**: In real-world work, developers look up syntax as needed; focus on understanding *when* and *how* to apply commands rather than memorizing them.
- **Keep the last 30 minutes silent**: Talking during the final evaluation window directly disrupts the teacher's grading.

## Announcements & Logistics
- **Setup action items before next lab**:
  1. Install **XAMPP** or **MySQL Workbench** (or both) on your personal machine and verify basic installation.
  2. Create a single cumulative **Google Doc** (with a cover page) to log lab queries and outputs throughout the semester.
- **Course coordination**: Two instructors share the lab/course load; due to semester scheduling constraints, this teacher will handle this section's lab until before the mid-semester break.
- **Materials & upcoming schedule**: Updated lab resources/manuals will be shared after the teacher finishes commitments for an upcoming workshop and CSE Fest.
- **Today's attendance**: Everyone was granted attendance for today's orientation session.

## Open Questions / Unclear Parts
- **21:25 to 25:55**: The teacher stepped aside/paused the lecture briefly ("after coming from class, 10 minutes..."), during which background student conversations (off-topic) are audible before the teacher resumes at 25:55.
- **37:55 to 38:20**: Audio around the afternoon schedule/class timing check (1:00 PM vs. 3:30 PM) is slightly muffled due to overlapping student responses.
- **38:30 to 39:10**: Mention of exact class/section split arrangements between the two instructors ("before the mid-semester break") has some background noise, making the exact post-midterm lab arrangement slightly unclear.
