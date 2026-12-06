---
course: "CSE 3103: Theory of Computation (TOC)"
class: "TOC - 5"
duration: "38:25"
---
# TOC - 5: Floating-Point Literal DFA, Reading DFAs, and Non-deterministic Finite Automata (NFA)

## Overview
Subject check: TOC (confidence: high; covers DFA construction for floating-point literals, reading DFAs into regular expressions, and Non-deterministic Finite Automata).

Continuity: Last class finished earlier DFA examples and introduced the floating-point literal DFA; this class completes the floating-point literal DFA, previews reading DFAs as regular expressions, and introduces NFA; next class will cover $\epsilon$-NFA.

This lecture bridges deterministic finite automata (DFA) design and non-deterministic finite automata (NFA) in CSE 3103 (Theory of Computation). It first walks through a complete DFA design for recognizing valid floating-point literals and introduces the convention of omitting dead-state arcs with a footnote on large DFAs. It then briefly shows how a DFA corresponds to a regular expression before introducing the formal definition, transition tables, and design patterns of NFAs.

## Topic Map
- DFA for Floating-Point Literals (05:17)
  - Accepted vs. rejected literal formats (integers rejected, mandatory digits, optional sign, decimal point, exponent `e`)
  - Structural pattern and optional blocks (`[+|-]?`, fractional part, exponent part)
  - State-by-state DFA construction ($q_0$ to $q_7$)
  - Implicit dead-state convention for large DFAs
- Reading DFAs as Regular Expressions (19:50)
  - Kleene closure (`*`) and union (`+`)
  - Example 1: $11^*0 + 01$
  - Example 2: Strings starting with $01$, i.e., $01(0+1)^*$
- Non-deterministic Finite Automata (NFA) (23:25)
  - Relaxing DFA constraints (omitting transitions, multiple targets per input symbol)
  - Formal 5-tuple definition ($\Sigma, Q, \delta: Q \times \Sigma \to 2^Q, q_0, F$)
  - Transition table with set-valued entries and $\emptyset$
  - Design simplicity vs. implementation requirement (DFA needed for implementation)
  - Worked NFA design examples (13 standard string patterns)
- Next Class Preview: $\epsilon$-NFA (32:50)

## Detailed Notes

### 1. DFA for Floating-Point Literals (05:17 - 19:50)
The teacher resumes from the floating-point literal example left at the end of the previous class, explaining how a DFA recognizes valid floating-point literals.

#### Valid vs. Invalid Floating-Point Formats
- **Accepted examples**: `3.0`, `45.02`, `4.39`, `0.1234`, `1.234e-1`, `3e-6`, `3e6`, `3.4e6`.
- **Rejected examples**: Pure integers without a decimal point or exponent, such as `3`, `30`, and `03`. Also invalid are incomplete forms like `3.` (no digit after the decimal point) or `3e+` / `3e-` (empty exponent after a sign).
- **Components of a floating-point literal**:
  1. **Optional leading sign**: `+`, `-`, or omitted (implicitly positive).
  2. **Integral digits**: At least one digit from $0\text{--}9$ before the decimal point (or before `e`).
  3. **Optional fractional block**: A radical/decimal point `.` followed by at least one digit ($0\text{--}9$).
  4. **Optional exponent block**: The symbol `e` (representing $\times 10^{\text{power}}$, just like on a calculator, since superscripts cannot be written in plain ASCII/DFA input and multiplication is implicit), followed by an optional sign (`+`, `-`, or nothing), followed by at least one digit ($0\text{--}9$).
- **Key rule**: You may omit the fractional block if the exponent block is present (e.g., `3e-6`, `3e6`), or omit the exponent block if the fractional block is present (e.g., `3.0`), or include both (e.g., `3.4e6`). You cannot omit both at once, because then the input is just an integer.

#### Conceptual Pattern Breakdown
In regular-expression style (where `d` denotes a digit in $0\text{--}9$ and `?` means optional):
- Sign: $(+ \mid -)?$
- Integer part: $d^+$ (at least one digit, then zero or more digits)
- Fractional block (optional): $(.\, d^+)?$
- Exponent block (optional): $(e\, (+ \mid -)?\, d^+)?$

The teacher notes that regular expression matching is the backend mechanism behind text searching: a search query is matched against an established regular expression to return matching results.

#### State-by-State DFA Construction
Let $d \in \{0, 1, \dots, 9\}$. The states are numbered to match the lecture slide:
- $q_0$ (start state):
  - On `+` or `-`: go to $q_2$.
  - On $d$: go to $q_1$ (skips the optional sign).
- $q_2$:
  - On $d$: go to $q_1$ (enforces at least one digit after the sign).
- $q_1$:
  - Self-loop on $d$ (allows multiple digits before `.` or `e`).
  - On `.`: go to $q_3$.
  - On `e`: go to $q_5$ (allows valid literals with an exponent but no decimal point, such as `3e-6`).
- $q_3$:
  - On $d$: go to $q_4$ (enforces at least one digit after the decimal point).
- $q_4$ (**accepting/final state**):
  - Self-loop on $d$ (allows multiple fractional digits).
  - On `e`: go to $q_5$ (links the fractional block to the exponent block so literals like `3.4e6` or `1.234e-1` are accepted).
- $q_5$:
  - On `+` or `-`: go to $q_6$.
  - On $d$: go to $q_7$ (skips the optional exponent sign, e.g., `3e6`).
- $q_6$:
  - On $d$: go to $q_7$ (enforces at least one digit after `+` or `-` in the exponent).
- $q_7$ (**accepting/final state**):
  - Self-loop on $d$ (allows multi-digit exponents, e.g., `20`).

```mermaid
flowchart LR
  start(( )) --> q0((q0))
  q0 -->|"+, -"| q2((q2))
  q0 -->|"0..9"| q1((q1))
  q2 -->|"0..9"| q1
  q1 -->|"0..9"| q1
  q1 -->|"."| q3((q3))
  q1 -->|"e"| q5((q5))
  q3 -->|"0..9"| q4(((q4)))
  q4 -->|"0..9"| q4
  q4 -->|"e"| q5
  q5 -->|"+, -"| q6((q6))
  q5 -->|"0..9"| q7(((q7)))
  q6 -->|"0..9"| q7
  q7 -->|"0..9"| q7
```

#### Implicit Dead-State Convention
Because the input alphabet has many symbols (`+`, `-`, `.`, `e`, and digits `0` to `9`), drawing explicit dead-state transitions from every state for every invalid symbol would make the diagram very large and cluttered. Therefore, the diagram omits invalid transitions and includes a note stating that **missing arcs implicitly go to a dead state**.

### 2. Reading DFAs as Regular Expressions (19:50 - 23:25)
The teacher briefly shows how any DFA can be read and represented as a regular expression (to be studied formally in a few lectures):
- **Loop notation**: A self-loop on a symbol (e.g., $1$) corresponds to zero or more repetitions, written using Kleene closure as $1^*$.
- **Example 1 (from slide)**: Start state $A$, two accepting states $D$ and $E$:
  - Path to $D$: starts with $1$, followed by zero or more $1$s ($1^*$), followed by $0$, giving $11^*0$.
  - Path to $E$: simply $01$.
  - Combined regular expression: $11^*0 + 01$ (also described in words as strings starting with $1$, ending with $0$, with any number of $1$s in between, or simply $01$).
- **Example 2 (strings starting with `01`)**:
  - Must begin with `01`, followed by a self-loop on $0$ and $1$.
  - Regular expression: $01(0+1)^*$, where $(0+1)^*$ represents any combination of $0$ and $1$ of length zero or more (e.g., empty, single $0$, single $1$, $00$, $01$, etc.).

### 3. Non-deterministic Finite Automata (NFA) (23:25 - 32:50)

#### Relaxing DFA Rules
A DFA enforces two strict conditions:
1. Every state must have a transition for every symbol in the alphabet $\Sigma$.
2. From any state on a given input symbol, there must be a unique next state.

An NFA relaxes both conditions:
1. **Missing transitions allowed**: There is no need to specify transitions from every state for every input symbol (no explicit or implicit dead state is required for rejected branches).
2. **Multiple transitions on one symbol**: From a single state, the same input symbol can transition to multiple states simultaneously (e.g., from $q_0$ on `0`, transitioning to $q_0$, $q_1$, and $q_2$).

#### Formal Definition (5-Tuple)
An NFA is defined as a 5-tuple $(Q, \Sigma, \delta, q_0, F)$:
1. $Q$: Finite set of states.
2. $\Sigma$: Finite set of input symbols (alphabet).
3. $\delta$: Transition function $\delta : Q \times \Sigma \to 2^Q$, where $2^Q$ is the power set of $Q$.
   - Contrast with DFA: In a DFA, $\delta : Q \times \Sigma \to Q$, so every $(state, symbol)$ pair maps to a single state in $Q$.
   - In an NFA, $\delta(q, a)$ returns a **subset** of $Q$: it can be empty ($\emptyset$), a single state (e.g., $\{q_1\}$), or multiple states (e.g., $\{q_0, q_1, q_2\}$).
4. $q_0 \in Q$: Start state.
5. $F \subseteq Q$: Set of final (accepting) states.

#### Worked Transition Table Example
For states $Q = \{q_0, q_1, q_2\}$ and $\Sigma = \{0, 1\}$, where $q_0$ transitions on `0` to $\{q_0, q_1, q_2\}$ and on `1` to $\{q_0, q_1\}$, while $q_1$ and $q_2$ have no outgoing transitions (with $q_1$ or $\{q_1, q_2\}$ as final states):

| State | `0` | `1` |
|---|---|---|
| $\to q_0$ | $\{q_0, q_1, q_2\}$ | $\{q_0, q_1\}$ |
| $*q_1$ | $\emptyset$ | $\emptyset$ |
| $*q_2$ | $\emptyset$ | $\emptyset$ |

- Unlike a DFA transition table, NFA table cells contain **sets** of states, including $\emptyset$.

#### Design vs. Implementation
- NFAs are much easier to design than DFAs because you do not need to account for every invalid symbol or construct dead states.
- However, an NFA cannot be directly implemented deterministically in practice; for implementation, one must still move to a DFA.

#### Worked NFA Examples (from earlier DFA problems)
The teacher walks through how earlier DFA exercises become much simpler as NFAs:
1. **Strings ending with `0`**:
   - Start state $A$ with self-loop `0, 1`, and transition $A \xrightarrow{0} B$ (final). Nothing leaves $B$. (Not a valid DFA because $A$ has two transitions on `0` and $B$ has none.)
2. **Strings starting with `0`**:
   - Start state $A \xrightarrow{0} B$ (final), with self-loop `0, 1` on $B$. No `1`-transition from $A$ is needed.
3. **Length exactly 2**:
   - Chain of 3 states connected by `0, 1` transitions ($q_0 \xrightarrow{0,1} q_1 \xrightarrow{0,1} q_2$ final), with no transitions out of the final state.
4. **Ends with `1`**:
   - Start state with self-loop `0, 1` and transition `1` to the final state.
5. **Contains `0`**:
   - Start state $A$ (loop `0, 1`) $\xrightarrow{0}$ final state $B$ (loop `0, 1`).
6. **Starts with `10`**:
   - $q_0 \xrightarrow{1} q_1 \xrightarrow{0} q_2$ (final, with loop `0, 1`).
7. **Contains `01`**:
   - $q_0$ (loop `0, 1`) $\xrightarrow{0} q_1 \xrightarrow{1} q_2$ (final, with loop `0, 1`).
8. **Ends with `11`**:
   - $q_0$ (loop `0, 1`) $\xrightarrow{1} q_1 \xrightarrow{1} q_2$ (final).
9. **Second-last symbol is `1`**:
   - $q_0$ (loop `0, 1`) $\xrightarrow{1} q_1 \xrightarrow{0,1} q_2$ (final). Nothing leaves $q_2$.
10. **Ends with `01`**:
    - $q_0$ (loop `0, 1`) $\xrightarrow{0} q_1 \xrightarrow{1} q_2$ (final).
11. **Third symbol from the end is `1`**:
    - $q_0$ (loop `0, 1`) $\xrightarrow{1} q_1 \xrightarrow{0,1} q_2 \xrightarrow{0,1} q_3$ (final).
12. **Starts with `a` and ends with `b`**:
    - $q_0 \xrightarrow{a} q_1$ (loop `a, b`) $\xrightarrow{b} q_2$ (final). Corresponds to $a(a+b)^*b$.
13. **Contains `aa` or `bb`**:
    - Start state (loop `a, b`) branches into two paths: $a \to a \to \text{final}$ and $b \to b \to \text{final}$, with a loop `a, b` on the final state so `aa` or `bb` can appear anywhere as a substring.

### 4. Next Class Preview: $\epsilon$-NFA (32:50 - 33:12)
The teacher introduces the idea of another machine variant: **$\epsilon$-NFA** (epsilon-NFA), in which a state transition can happen without consuming any input symbol. This will be covered in the next class.

## Exam / Important Points
- **Dead-state rule on exams**: If a DFA is small (few symbols/states), draw the dead state explicitly. Only omit dead-state transitions on large, complex DFAs (such as when the alphabet has around 10 or more symbols), and if you omit them, always write an explicit note/footnote stating that missing arcs implicitly go to a dead state.
- **Floating-point literal edge cases**:
  - Pure integers (`3`, `30`, `03`) must be rejected.
  - A decimal point cannot be left hanging without following digits (`3.` is invalid).
  - After `e` (or `e+` / `e-`), at least one digit is mandatory (`3e+` is invalid).
  - A literal with no decimal point is still valid if it has `e` followed by an exponent (e.g., `3e-6`, `3e6`).
- **DFA vs. NFA distinction**:
  - Key formal difference is the transition function: DFA uses $\delta: Q \times \Sigma \to Q$, whereas NFA uses $\delta: Q \times \Sigma \to 2^Q$ (power set of $Q$, allowing $\emptyset$ and multiple target states).
  - In a transition table, DFA entries are single states; NFA entries are sets of states (including $\emptyset$).
  - NFA is easier to design, but DFA is required for implementation.

## Announcements & Logistics
- **Next class**: Will cover $\epsilon$-NFA (epsilon-NFA).
- **Upcoming topic**: Formal coverage of regular expressions (how to convert DFAs to regular expressions) will appear a few lectures later.

## Open Questions / Unclear Parts
- `00:00 - 05:17`: Pre-class ambient classroom noise and student chatter before the teacher began speaking.
- `19:50 - 23:25`: The teacher pointed directly to state labels and diagrams on the slide while explaining the $11^*0 + 01$ and $01(0+1)^*$ regular-expression examples; intermediate state names for the $11^*0 + 01$ diagram were not all spoken aloud.
- `27:15 - 30:10`: While building the sample 3-state NFA ($q_0, q_1, q_2$), the teacher initially drew transitions on `0` to $q_1, q_2$ and later included $q_0$ in the `0` transition row of the table ($q_0 \xrightarrow{0} \{q_0, q_1, q_2\}$) to illustrate the power-set output; which of $q_1$ or $\{q_1, q_2\}$ was marked final on the board was left flexible ("either one or both").
- `33:12 - 38:25`: Post-class ambient chatter after the teacher ended the lecture.
