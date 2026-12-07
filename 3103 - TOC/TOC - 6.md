---
course: "CSE 3103: Theory of Computation (TOC)"
class: "TOC - 6"
duration: "39:01"
---
# TOC - 6: Epsilon-NFA, Epsilon-Closure, and NFA-to-DFA Conversion

## Overview
Subject check: TOC (high; covers NFA vs. DFA comparison, epsilon-NFA, epsilon-closure, and NFA-to-DFA subset construction)

Continuity: Recaps NFA vs. DFA (the "ends with 01" NFA from last class and why NFAs are easy to design but not directly implementable); announces converting epsilon-NFA to NFA and epsilon-NFA to DFA for the next class.

This lecture bridges non-deterministic finite automata (NFA) and deterministic implementation by introducing epsilon-transitions ($\epsilon$-NFA) and showing how to convert an NFA back into an equivalent DFA. The teacher begins by contrasting NFA and DFA behavior, motivates $\epsilon$-NFA using the language $a^* b^* c^*$, formalizes transition functions and $\epsilon$-closures, and then demonstrates NFA-to-DFA conversion via both full subset generation and an optimized reachable-only method.

## Topic Map
- NFA vs. DFA Recap and Comparison
  - Ease of design vs. implementation feasibility
  - Nondeterministic "loophole" in the "ends with 01" NFA
  - Relationship between DFA and NFA (subset vs. equivalence)
  - Exam presentation tip (tabular comparison)
- Motivation and Definition of $\epsilon$-NFA
  - Designing for $L = a^* b^* c^*$ over $\Sigma = \{a, b, c\}$
  - Why single-state and direct-symbol transitions fail
  - Introducing empty ($\epsilon$) transitions
- Formal Transition Functions ($\delta$)
  - DFA vs. NFA vs. $\epsilon$-NFA signatures
- $\epsilon$-Closure vs. $\epsilon$-NFA Transition Table
  - Definition and calculation of $\epsilon^*(q)$
  - Direct arcs only in the $\epsilon$ column of the transition table
- Additional $\epsilon$-NFA Examples
  - $a^* + b^*$, $0^* 1^*$, and "ends with 01 or ends with 10"
- NFA-to-DFA Conversion (Subset Construction)
  - Full subset generation ($2^n$ subsets) on "ends with 01"
  - Union rule for subset transitions and identifying final states
  - Drawing the DFA from the start state
  - Complexity ($2^n$) and the optimized reachable-only approach

## Detailed Notes

### 1. NFA vs. DFA Recap and Comparison
- **Design vs. Implementation**: NFAs are easy to design, whereas DFAs are feasible for actual implementation.
- **The NFA Nondeterminism Loophole**:
  - Consider the NFA for **"ends with $01$"** ($q_0 \xrightarrow{0,1} q_0$, $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$, with $q_2$ final).
  - Unlike a DFA (which forces every string ending in $01$ to land in the final state), the NFA allows the machine to stay in $q_0$ on $01$ instead of moving to $q_1 \to q_2$.
  - On a valid string like $010101$, the NFA must choose to stay in $q_0$ for the first two $01$ pairs and only take $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$ on the final $01$ (moving to $q_2$ earlier fails because $q_2$ has no outgoing transitions).
- **Equivalence**:
  - Every DFA is an NFA, though not every NFA is a DFA.
  - However, every NFA has an **equivalent** DFA (not identical in structure, but equivalent in the language it recognizes).

### 2. Motivation and Definition of $\epsilon$-NFA
- **Goal**: Design an automaton for $L = a^* b^* c^*$ over $\Sigma = \{a, b, c\}$.
  - Accepts zero or more $a$'s, followed by zero or more $b$'s, followed by zero or more $c$'s (including the empty string).
- **Why Naive Designs Fail**:
  - *Single final state $q_0$ with loops on $a, b, c$*: Allows $b$ or $c$ before $a$, violating the required relative order ($a$ before $b$ before $c$).
  - *Three chained states ($q_0$ looping on $a$, $q_1$ looping on $b$, $q_2$ looping on $c$) connected by $b$ and $c$*: Forces at least one $b$ and one $c$ to be read, rejecting valid strings like $aaaaa\,cc$, $a^*$, or the empty string.
- **Solution Using Empty ($\epsilon$) Transitions**:
  - Connect $q_0 \xrightarrow{\epsilon} q_1$ and $q_1 \xrightarrow{\epsilon} q_2$, with $q_0$ as start state and $q_2$ as final state:
    ```
    (-> q0) --eps--> (q1) --eps--> ((q2))
      | a              | b           | c
      v                v             v
    (loops)          (loops)       (loops)
    ```
  - By reading nothing ($\epsilon$), the automaton can skip any section:
    - Empty string: $q_0 \xrightarrow{\epsilon} q_1 \xrightarrow{\epsilon} q_2$.
    - Only $a$'s and $c$'s: loop $a$ at $q_0$, take $\epsilon$ to $q_1$, take $\epsilon$ to $q_2$, loop $c$ at $q_2$.
    - Only $c$'s: skip $q_0$ and $q_1$ via $\epsilon$, loop $c$ at $q_2$.
- **Definition**: An **$\epsilon$-NFA** is an NFA that allows $\epsilon$-transitions (moving from one state to another without consuming any input symbol). The only structural difference from a standard NFA is that $\epsilon$-transitions are permitted.

### 3. Formal Transition Functions ($\delta$)
The three models differ in the domain and codomain of their transition function $\delta$:
- **DFA**:
  $$\delta: Q \times \Sigma \to Q$$
  Takes a state and an input symbol; returns a single state.
- **NFA**:
  $$\delta: Q \times \Sigma \to 2^Q$$
  Takes a state and an input symbol; returns a subset of states from the power set $2^Q$.
- **$\epsilon$-NFA**:
  $$\delta: Q \times (\Sigma \cup \{\epsilon\}) \to 2^Q$$
  Extends the input parameter to include the empty symbol $\epsilon$; returns a subset of states from $2^Q$.

### 4. $\epsilon$-Closure vs. $\epsilon$-NFA Transition Table
- **$\epsilon$-Closure ($\epsilon^*(q)$)**:
  - The $\epsilon$-closure of a state $q$ is the set of all states reachable from $q$ by reading only $\epsilon$ (zero or more $\epsilon$-transitions), either directly or indirectly through intermediate states.
  - Every state is always in its own $\epsilon$-closure (staying at the current position without reading input).
  - For the $a^* b^* c^*$ example ($q_0 \xrightarrow{\epsilon} q_1 \xrightarrow{\epsilon} q_2$):
    - $\epsilon^*(q_0) = \{q_0, q_1, q_2\}$ (stays at $q_0$, directly reaches $q_1$, indirectly reaches $q_2$ via $q_1$)
    - $\epsilon^*(q_1) = \{q_1, q_2\}$
    - $\epsilon^*(q_2) = \{q_2\}$
- **Transition Table Entries**:
  - **DFA**: Each cell holds a single state.
  - **NFA**: Each cell holds a set of states.
  - **$\epsilon$-NFA**: Adds an $\epsilon$ column to the input columns (e.g., $a, b, c, \epsilon$).
  - **Crucial Distinction**: The $\epsilon$ column of the transition table records **only explicit (direct) $\epsilon$-labeled arcs**, not self-loops or indirect jumps:
    - For $a^* b^* c^*$: $\delta(q_0, \epsilon) = \{q_1\}$, $\delta(q_1, \epsilon) = \{q_2\}$, and $\delta(q_2, \epsilon) = \emptyset$.

### 5. Additional $\epsilon$-NFA Examples
The teacher walked through slide examples showing string parsing (both valid and invalid traces) and common $\epsilon$-NFA constructions:
- **$a^* + b^*$ (union)**: Two parallel branches ($a^*$ and $b^*$) connected from a shared start state using $\epsilon$-transitions, allowing either branch (or $\epsilon$ alone) to reach a final state.
- **$0^* 1^*$**: Same chained loop structure as $a^* b^* c^*$, reduced to two loops connected by $\epsilon$.
- **Ends with $01$ or ends with $10$**: Two separate NFAs (top branch for "ends with $01$", bottom branch for "ends with $10$") joined at a new start state via $\epsilon$-transitions into each branch. (The teacher noted that union, concatenation, and Kleene star constructions will be covered more formally under Regular Expressions to $\epsilon$-NFA later.)

### 6. NFA-to-DFA Conversion (Subset Construction)
Because NFAs cannot be implemented directly, we convert an NFA to its equivalent DFA using **Subset Generation** (Subset Construction).

#### Worked Example: NFA for "Ends with $01$"
Original NFA ($Q = \{q_0, q_1, q_2\}$, start = $q_0$, final = $q_2$):

| State | $0$ | $1$ |
| :--- | :--- | :--- |
| $\to q_0$ | $\{q_0, q_1\}$ | $\{q_0\}$ |
| $q_1$ | $\emptyset$ | $\{q_2\}$ |
| $*q_2$ | $\emptyset$ | $\emptyset$ |

#### Method 1: Full Subset Generation
1. **Enumerate all $2^3 = 8$ subsets of $Q$** and compute transitions using the union rule:
   $$\delta_{\text{DFA}}(S, x) = \bigcup_{q \in S} \delta_{\text{NFA}}(q, x)$$
   For instance, $\delta_{\text{DFA}}(\{q_0, q_1\}, 0) = \delta(q_0, 0) \cup \delta(q_1, 0) = \{q_0, q_1\} \cup \emptyset = \{q_0, q_1\}$.
2. **Identify final states**: Any subset containing at least one final state of the NFA ($q_2$) becomes a final state in the DFA.
3. **Rename subsets** ($A$ through $H$) for a clean transition table:

| Renamed | Subset | $0$ | $1$ | Final? |
| :--- | :--- | :--- | :--- | :--- |
| $A$ | $\emptyset$ | $A$ ($\emptyset$) | $A$ ($\emptyset$) | No |
| $\to B$ | $\{q_0\}$ | $E$ ($\{q_0, q_1\}$) | $B$ ($\{q_0\}$) | No |
| $C$ | $\{q_1\}$ | $A$ ($\emptyset$) | $D$ ($\{q_2\}$) | No |
| $*D$ | $\{q_2\}$ | $A$ ($\emptyset$) | $A$ ($\emptyset$) | Yes |
| $E$ | $\{q_0, q_1\}$ | $E$ ($\{q_0, q_1\}$) | $F$ ($\{q_0, q_2\}$) | No |
| $*F$ | $\{q_0, q_2\}$ | $E$ ($\{q_0, q_1\}$) | $B$ ($\{q_0\}$) | Yes |
| $*G$ | $\{q_1, q_2\}$ | $A$ ($\emptyset$) | $D$ ($\{q_2\}$) | Yes |
| $*H$ | $\{q_0, q_1, q_2\}$ | $E$ ($\{q_0, q_1\}$) | $F$ ($\{q_0, q_2\}$) | Yes |

4. **Draw the DFA starting from start state $B$ ($\{q_0\}$)**:
   - $B \xrightarrow{0} E$, $B \xrightarrow{1} B$
   - $E \xrightarrow{0} E$, $E \xrightarrow{1} F$
   - $F \xrightarrow{0} E$, $F \xrightarrow{1} B$
   - Only states $B, E, F$ are reachable (with $F$ final), reproducing the standard 3-state DFA for "ends with $01$". States $A, C, D, G, H$ are never reached.

#### Complexity and Method 2: Optimized (Reachable-Only) Subset Construction
- **Limitation of Full Subset Generation**: Enumerating all subsets has time/space complexity $O(2^n)$ for an $n$-state NFA. For $n = 15$, generating $2^{15}$ rows is completely impractical, even though most subsets may be unreachable.
- **Optimized Approach**: Start only with the start state $\{q_0\}$, compute its transitions, and add a new row only when a **new** subset appears as a target. Stop when no new subsets are discovered.
- Applying this to "ends with $01$" requires only **3 rows**:

| State | $0$ | $1$ |
| :--- | :--- | :--- |
| $\to \{q_0\}$ | $\{q_0, q_1\}$ | $\{q_0\}$ |
| $\{q_0, q_1\}$ | $\{q_0, q_1\}$ | $\{q_0, q_2\}$ |
| $*\{q_0, q_2\}$ | $\{q_0, q_1\}$ | $\{q_0\}$ |

No new states appear after $\{q_0, q_2\}$, so the algorithm terminates immediately.

## Exam / Important Points
- **Differentiating NFA and DFA on exams**: Present the comparison in **tabular form** rather than paragraphs; the teacher specifically recommended this as a wise decision that makes answers clear to read and grade.
- **$\epsilon$-closure vs. $\epsilon$-transition table**: Remember that the $\epsilon$-transition table column lists **only direct $\epsilon$-arcs** (not the state itself and not multi-step $\epsilon$ paths), whereas $\epsilon^*(q)$ includes the state itself and all states reachable via zero or more $\epsilon$-transitions.
- **Identifying DFA final states in subset construction**: A subset state is final if it contains **at least one** final state from the original NFA (not all of them).
- **Use the optimized subset construction**: In exams or large problems, avoid generating all $2^n$ subsets; only explore reachable subsets starting from $\{q_0\}$.

## Announcements & Logistics
- Practice problem: An additional NFA-to-DFA conversion example shown on the slide was assigned for home practice.
- Next class: Converting $\epsilon$-NFA to NFA, and converting $\epsilon$-NFA to DFA.

## Open Questions / Unclear Parts
- 21:40 - 24:50: The teacher referenced slide diagrams for string parsing traces on an $\epsilon$-NFA and an extra practice NFA-to-DFA example at 38:45; the specific state labels and transitions on those slides are not read aloud in full.
