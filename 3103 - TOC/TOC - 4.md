---
course: "CSE 3103: Theory of Computation (TOC)"
class: "TOC - 4"
duration: "29:09"
---
# TOC - 4: DFA Construction Examples (Divisibility, Positional, Identifiers, Integers)

## Overview
Subject check: TOC (confidence: high; the lecture covers constructing Deterministic Finite Automata (DFA) for binary divisibility, digit sums, symbol positions, C identifiers, and integer literals.)

Continuity: Picks up directly from the start of "binary numbers divisible by 3" (where TOC - 3 left off) and covers five DFA design problems; announces floating-point literals for the next class.

This lecture walks through designing DFAs for progressively more realistic pattern-recognition problems. It covers modular arithmetic reasoning (divisibility by 3, 5, and digit sums divisible by 4), handling the empty-string ($\epsilon$) edge case by separating the start and final states, positional counting, and lexical patterns such as C identifiers and decimal integer literals.

## Topic Map
- DFA for Binary Numbers Divisible by 3
  - Modulo-3 remainder states ($q_0, q_1, q_2$)
  - Effect of appending `0` ($2n$) vs. `1` ($2n+1$) at the LSB
  - Fixing empty-string ($\epsilon$) acceptance with a separate start state
  - Extension to binary numbers divisible by 5
- DFA for Strings over $\{0, 1, 2, 3\}$ with Digit Sum Divisible by 4
  - Modulo-4 remainder states ($q_0, q_1, q_2, q_3$)
  - Self-loops on `0` and remainder transitions $(r + d) \bmod 4$
  - Separate start state to exclude $\epsilon$
- DFA Where the 10th Symbol from the Left is `1`
  - Counting states ($q_0$ to $q_9$), accepting state, and dead state
- DFA for Valid C Identifiers
  - Character classes $L = \{a\text{-}z, A\text{-}Z, \_\}$ and $D = \{0\text{-}9\}$
  - Handling unlisted/invalid characters with an implicit dead state
  - Limitation: accepting keywords/reserved words (e.g., `for`)
- DFA for Integer Numbers (Signed and Unsigned)
  - Handling optional `+` / `-`, standalone `0` (and `+0`, `-0`), and excluding leading zeros

## Detailed Notes

### 1. DFA for Binary Numbers Divisible by 3
- **Goal**: Design a DFA over $\Sigma = \{0, 1\}$ that accepts binary strings whose value is divisible by $3$.
- **Minimum States**: Any integer divided by $3$ has remainder $0$, $1$, or $2$, so at least three states are needed:
  - $q_0$: remainder $0$ (divisible by $3$; final state)
  - $q_1$: remainder $1$
  - $q_2$: remainder $2$
- **Effect of Appending a Bit at the LSB**:
  - Reading a binary string left-to-right means each new bit is inserted at the least significant bit (LSB), shifting the previous value $n$ left:
    - Appending `0` multiplies the current value by $2$ ($n \to 2n$).
      - Worked examples: `1` ($1$) $\to$ `10` ($2 = 2 \times 1$); `011` ($3$) $\to$ `0110` ($6 = 2 \times 3$).
    - Appending `1` turns $n$ into $2n + 1$.
      - Worked examples (starting from multiples of $3$): `11` ($3$) $\to$ `111` ($7 = 2 \times 3 + 1$); `110` ($6$) $\to$ `1101` ($13 = 2 \times 6 + 1$); `1001` ($9$) $\to$ `10011` ($19 = 2 \times 9 + 1$).
- **Transitions**:
  - From $q_0$ (value $n$, where $n \equiv 0 \pmod 3$):
    - Input `0`: $2n \equiv 0 \pmod 3 \implies q_0$
    - Input `1`: $2n + 1 \equiv 1 \pmod 3 \implies q_1$
  - From $q_1$ (value $n + 1$, where $n \equiv 0 \pmod 3$):
    - Input `0`: $2(n + 1) = 2n + 2 \equiv 2 \pmod 3 \implies q_2$
    - Input `1`: $2(n + 1) + 1 = 2n + 3 \equiv 0 \pmod 3 \implies q_0$
  - From $q_2$ (value $n + 2$, where $n \equiv 0 \pmod 3$):
    - Input `0`: $2(n + 2) = 2n + 4 \equiv 1 \pmod 3 \implies q_1$
    - Input `1`: $2(n + 2) + 1 = 2n + 5 \equiv 2 \pmod 3 \implies q_2$
- **Empty String ($\epsilon$) Issue and Fix**:
  - If $q_0$ is both the start state and the final state, the DFA accepts $\epsilon$ ("nothing") before any `0` or `1` is read, which is a flaw because an empty string is not a binary number.
  - **Fix**: Introduce a separate start state ($q_s$) that is not final:
    - $q_s \xrightarrow{0} q_0$ (since $0$ is the smallest binary number divisible by $3$)
    - $q_s \xrightarrow{1} q_1$
- **Extension to Divisibility by 5**:
  - To recognize binary numbers divisible by $5$, use $5$ remainder states ($q_0, q_1, q_2, q_3, q_4$) and route each state $q_r$ on `0` to $q_{2r \bmod 5}$ and on `1` to $q_{(2r+1) \bmod 5}$, with $q_0$ as the final state (plus a separate start state if $\epsilon$ is excluded).

### 2. DFA for Strings over $\{0, 1, 2, 3\}$ with Digit Sum Divisible by 4
- **Language**:
  $$L = \{ w \in \{0, 1, 2, 3\}^* \mid \text{sum of all digits in } w \text{ is divisible by } 4 \}$$
  (excluding $\epsilon$ after adding a separate start state).
- **Worked Examples**:
  - `121` $\to 1 + 2 + 1 = 4$, divisible by $4$ (accepted).
  - `300` $\to 3 + 0 + 0 = 3$ (rejected).
  - `343` (rejected) vs. `3432` ($3 + 4 + 3 + 2 = 12$, accepted) (note: the teacher used digit `4` in these quick illustrative examples even though `4` is outside the stated alphabet $\{0, 1, 2, 3\}$).
  - Inserting `0` anywhere in a string (e.g., `34032`, `34320`, `3432000`) does not change the digit sum, so acceptance is unaffected.
- **States (4 states)** representing sum modulo $4$:
  - $q_0$: remainder $0$ (final state)
  - $q_1$: remainder $1$
  - $q_2$: remainder $2$
  - $q_3$: remainder $3$
- **Transitions**: Reading digit $d \in \{0, 1, 2, 3\}$ updates remainder $r$ to $(r + d) \bmod 4$.
  - On `0`: every state loops to itself.
  - From $q_0$: `0` $\to q_0$, `1` $\to q_1$, `2` $\to q_2$, `3` $\to q_3$.
  - From $q_1$: `0` $\to q_1$, `1` $\to q_2$, `2` $\to q_3$, `3` $\to q_0$.
  - From $q_2$: `0` $\to q_2$, `1` $\to q_3$, `2` $\to q_0$, `3` $\to q_1$ ($2 + 3 = 5 \equiv 1 \pmod 4$).
  - From $q_3$: `0` $\to q_3$, `1` $\to q_0$, `2` $\to q_1$, `3` $\to q_2$ ($3 + 3 = 6 \equiv 2 \pmod 4$).
- **Separate Start State**:
  - Again, making $q_0$ both the start state and final state erroneously accepts $\epsilon$.
  - **Fix**: Add a separate start state $q_s$ with transitions `0` $\to q_0$, `1` $\to q_1$, `2` $\to q_2$, `3` $\to q_3$.

```mermaid
flowchart LR
    qs((start)) -->|0| q0(((q0)))
    qs -->|1| q1((q1))
    qs -->|2| q2((q2))
    qs -->|3| q3((q3))
    q0 -->|0| q0
    q1 -->|0| q1
    q2 -->|0| q2
    q3 -->|0| q3
    q0 -->|1| q1
    q1 -->|1| q2
    q2 -->|1| q3
    q3 -->|1| q0
```
*(Note: transitions for `2` and `3` between $q_0 \dots q_3$ follow $(r + d) \bmod 4$ as listed above; omitted from the diagram for readability.)*

### 3. DFA Where the 10th Symbol from the Left is `1`
- **Alphabet**: $\Sigma = \{0, 1\}$.
- **Construction**:
  - Chain states $q_0 \xrightarrow{0,1} q_1 \xrightarrow{0,1} q_2 \xrightarrow{0,1} \dots \xrightarrow{0,1} q_9$ to consume the first $9$ symbols (any combination of `0` and `1` is allowed).
  - From $q_9$ (reading the 10th symbol):
    - Input `1` $\to$ final state ($q_{10}$), which self-loops on `0, 1` (subsequent characters do not change the 10th symbol).
    - Input `0` $\to$ dead state, which self-loops on `0, 1`.

### 4. DFA for Valid C Identifiers
- **C Identifier Rules**:
  - Must start with a letter (`a-z`, `A-Z`) or underscore (`_`).
  - Followed by zero or more letters, underscores, or digits (`0-9`).
- **Grouped Symbol Sets**:
  - $L = \{a\text{-}z, A\text{-}Z, \_\}$
  - $D = \{0\text{-}9\}$
- **Construction**:
  - Start state $q_0$: on $L \to q_1$ (final state); on $D \to$ dead state.
  - Final state $q_1$: self-loop on $L$ and $D$ (accepts examples like `a0`, `a456`, `a4562`).
  - Dead state: any unlisted character (such as a space in `ab c`, or other ASCII punctuation) transitions to the dead state and stays there. When working with large alphabets like ASCII, valid transitions are drawn explicitly and all remaining symbols are assumed to go to the dead state.
- **Limitation (Reserved Words / Keywords)**:
  - This DFA also accepts C keywords/reserved words such as `for` (and `main`, though in C `main` is a conventional function name rather than a reserved keyword) because they match $L(L \cup D)^*$.
  - While it is technically possible in a DFA to trace paths for every keyword and mark/flip their accepting states so keywords are rejected, keywords have varying lengths and patterns, making a single DFA very cumbersome and lacking extra memory to look up a keyword table. More capable machine models later in the course handle reserved words alongside identifiers cleanly.

### 5. DFA for Integer Numbers (Signed and Unsigned)
- **Requirements**:
  - Optional leading `+` or `-`, followed by at least one digit.
  - Or digits directly without a sign.
  - Leading zeros on multi-digit integers are excluded (e.g., `012` and `0012` are not accepted because leading zeros carry no value).
  - Standalone `0`, as well as `+0` and `-0`, are accepted as valid in this design.
- **Construction**:
  - From the start state:
    - On `1-9` $\to$ final state $q_f$, which self-loops on `0-9` (accepts multi-digit integers with no leading zero).
    - On `0` $\to$ final state $q_z$ (accepts `0`; any extra character goes to the dead state).
    - On `+` or `-` $\to$ intermediate non-final state $q_{\text{sign}}$ (ensuring a bare `+` or `-` is not accepted).
  - From $q_{\text{sign}}$:
    - On `1-9` $\to q_f$ (with self-loop on `0-9`).
    - On `0` $\to q_z$ (accepting `+0` and `-0`).
  - Any other transitions (e.g., signs after digits, or digits after standalone `0`) implicitly route to the dead state.

## Exam / Important Points
- Always check whether making the start state a final state accidentally accepts the empty string $\epsilon$. When $\epsilon$ should not be in the language (such as binary numbers divisible by $3$ or digit-sum divisibility), separate the start state from the final state and route initial valid symbols into the appropriate remainder state.
- For large alphabets (e.g., ASCII in C identifiers or digits/signs in integers), it is standard to draw transitions for the relevant character classes and assume all other unlisted symbols route to a dead state.
- Remember that a standalone `+` or `-` is not a valid integer, so a sign must go to a non-final intermediate state requiring at least one digit afterward.
- A basic DFA for C identifiers cannot easily separate reserved keywords from identifiers without a complex construction; this motivation leads toward more advanced models later in the course.

## Announcements & Logistics
- Next class will cover constructing a DFA for **floating-point literals** (deferred from the end of this lecture due to time).

## Open Questions / Unclear Parts
- `13:30-14:00`: The teacher used digit `4` in quick examples (`343`, `3432`) for the digit-sum-divisible-by-4 DFA despite defining the alphabet as $\{0, 1, 2, 3\}$; around `13:37`, his spoken sum for `343` was slightly muffled.
- `17:15-18:45`: Brief pause in teaching while addressing classroom noise; no technical content missed.
- `29:00-29:09`: Audio fades amidst end-of-class movement while announcing floating-point literals for the next lecture.
