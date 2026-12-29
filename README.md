# RUET CSE 5th Semester (3rd Year, 1st Semester) Class Recordings

These notes were generated from audio recordings of the lectures. Each one is a topic-by-topic summary of what was taught, not a word-for-word transcript. They were transcribed with Gemini 4 Hydrogen.
The audio files themselves are kept locally and are git-ignored because of their size.

**Naming:** `<COURSE> - <class no>.md`. A letter suffix such as `(M)` is the first initial of the teacher who took that class, for courses taught by more than one teacher. Those classes follow that teacher's own part of the syllabus.

## Courses

| Code | Acronym | Course Title |
| --- | --- | --- |
| CSE 3101 | DBS | Database Systems |
| CSE 3103 | TOC | Theory of Computation |
| CSE 3105 | CIES | Computer Interfacing and Embedded Systems |
| CSE 3107 | CA | Computer Architecture |
| CSE 3109 | ASQT | Applied Statistics and Queuing Theory |

## Lecture Index

### CSE 3101: Database Systems
- [DBS - 1](3101%20-%20DBS/DBS%20-%201.md): Course intro, purpose of databases, file-processing limitations (redundancy, inconsistency, atomicity)
- [DBS - 2 (M)](3101%20-%20DBS/DBS%20-%202%20(M).md): *(teacher M)* Course roadmap, syllabus split, database design, preview of ER, normalization, transactions (ACID)
- [DBS - 3](3101%20-%20DBS/DBS%20-%203.md): Remaining file-system drawbacks (isolation, integrity, security, access, durability), data models, relational model basics
- [DBS - 4](3101%20-%20DBS/DBS%20-%204.md): Keys in the relational model: super key, candidate key, primary key, natural vs. surrogate keys, foreign keys and referential integrity
- [DBS - 5 (M)](3101%20-%20DBS/DBS%20-%205%20(M).md): *(teacher M)* Database design with the ER model: design phases, entity and relationship sets, descriptive attributes, complex attributes, mapping cardinalities
- [DBS - 6](3101%20-%20DBS/DBS%20-%206.md): SQL basics: SQL standards vs. DBMS dialects, `CREATE DATABASE` and `CREATE TABLE`, numeric, string and date data types, constraints (`PRIMARY KEY`, `NOT NULL`, `UNIQUE`), preview of foreign keys and composite keys
- [DBS - 7](3101%20-%20DBS/DBS%20-%207.md): SQL DML (`INSERT`, `UPDATE`, `DELETE`) vs. DDL (`DROP TABLE`, `ALTER TABLE` for columns and primary keys), `DELETE` vs. `DROP`, basic `SELECT` with `WHERE`, `AND`/`OR`, multi-table queries via Cartesian product and join conditions
- [DBS - 8](3101%20-%20DBS/DBS%20-%208.md): Multi-table joins with qualified names and table/column aliases, explicit `JOIN ... ON`, `JOIN ... USING`, `NATURAL JOIN` and its schema pitfalls, `ORDER BY`, `IN`, aggregate functions (`MAX`, `MIN`, `SUM`, `AVG`, `COUNT`)
- [DBS Lab - 1](3101%20-%20DBS/DBS%20Lab%20-%201.md): Lab orientation: XAMPP or MySQL Workbench setup, cumulative Google Doc lab log, session time split, 45-mark lab performance policy

### CSE 3103: Theory of Computation
- [TOC - 1](3103%20-%20TOC/TOC%20-%201.md): Intro to ToC (automata, computability, complexity), machine hierarchy, DFA basics
- [TOC - 2](3103%20-%20TOC/TOC%20-%202.md): Math preliminaries (sets, strings, languages, closures), formal DFA definition, dead states, five worked DFA examples
- [TOC - 3](3103%20-%20TOC/TOC%20-%203.md): DFA design patterns (ends with 01, starts/ends with 01 variants), complement construction (no `aabb`, at most one `b`, no two equal neighbours), transition tables, extended transition function
- [TOC - 4](3103%20-%20TOC/TOC%20-%204.md): DFA examples: binary numbers divisible by 3 and 5, digit sum divisible by 4, 10th symbol from the left is `1`, C identifiers, integer literals
- [TOC - 5](3103%20-%20TOC/TOC%20-%205.md): DFA for floating-point literals, implicit dead-state convention, reading DFAs as regular expressions, NFA definition (transition function to the power set, transition tables)
- [TOC - 6](3103%20-%20TOC/TOC%20-%206.md): NFA vs. DFA, epsilon-NFA (motivated by `a*b*c*`), epsilon-closure, NFA-to-DFA conversion by subset construction (full and reachable-only)
- [TOC - 7](3103%20-%20TOC/TOC%20-%207.md): Recap of NFA-to-DFA subset construction, epsilon-NFA to NFA conversion using epsilon-closures, worked examples on the a*b*c* epsilon-NFA and a binary-alphabet epsilon-NFA
- [TOC - 8](3103%20-%20TOC/TOC%20-%208.md): Epsilon-NFA to DFA conversion (worked on `a*b*c*`), DFA minimization: unreachable and equivalent states, partitioning (equivalence) method with worked examples

### CSE 3105: Computer Interfacing and Embedded Systems
- [CIES - 1](3105%20-%20CIES/CIES%20-%201.md): Computer interfacing, embedded systems, Arduino vs. STM32, embedded system characteristics
- [CIES - 2](3105%20-%20CIES/CIES%20-%202.md): IoT vs. CPS, edge computing and security, real-time constraints, 5-step design process
- [CIES - 3](3105%20-%20CIES/CIES%20-%203.md): STM32F103C8T6 Blue Pill: part-number decoding, pinout and pin groups, 3.3 V vs. 5 V tolerance, clock sources (HSI, LSI, HSE, LSE), VBAT and RTC backup
- [CIES - 4](3105%20-%20CIES/CIES%20-%204.md): STM32F103 internals (Cortex-M3, memory map, clock tree), BOOT0/BOOT1 modes, flashing via SWD (ST-Link) or USB/USART, GPIO ports, LED blink (digital output)
- [CIES - 5](3105%20-%20CIES/CIES%20-%205.md): Blue Pill electrical limits (3.3 V logic, 5 V tolerant pins, ~8 mA GPIO), GPIO ports, active-low PC13 LED in Arduino code, floating inputs and pull-up/pull-down, analog input via ADC, why PWM is needed
- [CIES - 6](3105%20-%20CIES/CIES%20-%206.md): External LED blink, 12-bit ADC voltage mapping, PWM as simulated analog output (LED fading), pull-up/pull-down inputs, software button debouncing, motor drivers for the 8 mA GPIO limit
- [CIES - 7](3105%20-%20CIES/CIES%20-%207.md): Analog vs. digital signals (no DAC on the board), resistive sensors and voltage dividers, ADC quantization and resolution, potentiometers, scaling 12-bit ADC readings to 8-bit PWM
- [CIES - 8](3105%20-%20CIES/CIES%20-%208.md): STM32 Blue Pill pins and the forbidden voltage region, voltage/ADC reading conversions, potentiometer as a voltage divider for the next lab, intro to UART serial communication and baud rate vs. bit rate
- [CIES - 9](3105%20-%20CIES/CIES%20-%209.md): Recap of analog I/O and the potentiometer, UART baud rate vs. bit rate (signal vs. data elements), TMP36 temperature sensor interfacing with 10-bit and 12-bit ADC calculations, general pattern for analog sensors

### CSE 3107: Computer Architecture
- CA - 1: *not recorded*
- [CA - 2](3107%20-%20CA/CA%20-%202.md): ISA vs. microarchitecture, program execution lifecycle, transistors to CMOS logic
- [CA - 3](3107%20-%20CA/CA%20-%203.md): CMOS logic gates, VLSI design flow, IC packaging, FPGA architecture, Verilog basics (1-bit comparator, testbench, iverilog and GTKWave)
- [CA - 4](3107%20-%20CA/CA%20-%204.md): Combinational circuits in Verilog: module and testbench structure, operators and bit-vectors, `always @(*)` and blocking vs. non-blocking, 2:4 decoder (`assign`, `if-else`, `case`), priority encoder, MUX and DEMUX
- [CA - 5](3107%20-%20CA/CA%20-%205.md): Sequential circuits in Verilog: edge vs. level triggering, synchronous design (state register, next-state and output logic), D flip-flop with async reset and sync enable, 7-bit register, 7-bit up-counter
- [CA - 6](3107%20-%20CA/CA%20-%206.md): 4-bit computer roadmap (Von Neumann), ALU operation list, half/full adders, 4-bit ripple-carry adder, XOR-controlled unified adder-subtractor, carry look-ahead tradeoffs
- [CA - 7](3107%20-%20CA/CA%20-%207.md): Unsigned binary multiplication, AND-plus-full-adder multiplier cell, 2x2 and 4x4 array multipliers, why naive signed multiplication fails, Booth's algorithm with a 4-bit worked trace
- [CA - 8](3107%20-%20CA/CA%20-%208.md): Booth's multiplication Type 2 (sign-extended multiplicand shifted left), Booth multiplier hardware: B-block (add/subtract/pass-through cell), C-block control cell, 2x2 and n x n Booth array

### CSE 3109: Applied Statistics and Queuing Theory
- [ASQT - 1](3109%20-%20ASQT/ASQT%20-%201.md): Course intro and CO/PO mapping, basics of statistics, population vs. sample, sampling errors 
- [ASQT - 2](3109%20-%20ASQT/ASQT%20-%202.md): Sampling methods, variable types, levels of measurement (nominal, ordinal, interval, ratio), data quality and collection, frequency distributions (class boundaries, Sturges' rule)
- [ASQT - 3](3109%20-%20ASQT/ASQT%20-%203.md): Grouped frequency distributions (relative and cumulative frequency, class marks), bar charts, pie charts, dot plots, stem-and-leaf displays, histograms
- [ASQT - 4](3109%20-%20ASQT/ASQT%20-%204.md): Frequency polygons, less-than and more-than ogives, distribution shapes and modality, line charts, scatter plots, summation notation, arithmetic mean (direct and coding methods)
- [ASQT - 5](3109%20-%20ASQT/ASQT%20-%205.md): Weighted mean (exam weighting, GPA/CGPA), combined mean of subgroups, median for ungrouped and grouped data, why the median resists outliers
- [ASQT - 6](3109%20-%20ASQT/ASQT%20-%206.md): Quartiles, deciles and percentiles for grouped data, mode (grouped formula, nominal data), geometric and harmonic means vs. arithmetic mean, ordering of the three means, empirical mean-median-mode relationship
- [ASQT - 7](3109%20-%20ASQT/ASQT%20-%207.md): Measures of dispersion: range, IQR and quartile deviation, five-number summary and box plots, Tukey's outlier fences, mean deviation, variance and standard deviation, Bessel's correction (n - 1)
- [ASQT - 8](3109%20-%20ASQT/ASQT%20-%208.md): Dispersion recap (range, IQR, box plots, outlier fences, mean deviation), variance and standard deviation, Bessel's correction and degrees of freedom, computational variance formula, grouped-data standard deviation (direct and coding methods)
