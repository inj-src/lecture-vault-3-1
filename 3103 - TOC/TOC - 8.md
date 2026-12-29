---
course: "CSE 3103: Theory of Computation (TOC)"
class: "TOC - 8"
duration: "38:50"
---
# TOC - 8: Epsilon-NFA to DFA Conversion and DFA Minimization (Partitioning Method)

## Overview
Subject check: TOC (confidence: high; covers epsilon-NFA to DFA conversion and DFA minimization via the state partitioning method).

Continuity: Recaps epsilon-NFA to NFA conversion from the previous class (same start state and closure-move-closure transitions) and transitions directly into epsilon-NFA to DFA conversion on the $a^*b^*c^*$ example (leaving conversion of the earlier examples to DFA as an exercise); then introduces DFA minimization using the partitioning (equivalence check) method and announces the table-filling algorithm (Myhill-Nerode theorem) for next class.

This lecture covers the final conversion step in finite automata (converting an $\epsilon$-NFA directly into an equivalent DFA) and explains why converted or hand-designed DFAs often contain unnecessary states. It then presents DFA minimization by first eliminating unreachable states and then iteratively partitioning states into equivalence classes based on their transition behavior.

## Topic Map
- $\epsilon$-NFA to DFA Conversion
  - Comparison with $\epsilon$-NFA to NFA conversion (start state, transition function, state count)
  - Worked example: $a^*b^*c^*$ $\epsilon$-NFA to DFA (subset construction with $\epsilon$-closures, dead state, renaming, verification)
- DFA Minimization: Motivation and Concepts
  - Redundant (equivalent) states and merging
  - Unreachable states and elimination
  - Two minimization methods: Partitioning (Equivalence Check) vs. Table-Filling (Myhill-Nerode theorem)
- Partitioning (Equivalence Check) Method
  - Step-by-step algorithm ($P_0$ final vs. non-final split, iterative $P_k$ refinement until $P_k = P_{k-1}$)
  - Worked example 1: 5-state DFA diagram ($A, B, C, D, E$) minimized to 4 states
  - Worked example 2: 8-state transition table ($q_0$ through $q_7$, removing unreachable $q_3$)
  - Brief slide example: 7-state DFA with multiple accepting states ($B, C, G$) minimized to 4 states

## Detailed Notes

### 1. $\epsilon$-NFA to DFA Conversion

#### Comparison: $\epsilon$-NFA to NFA vs. $\epsilon$-NFA to DFA
The teacher contrasted the two conversions side by side to avoid confusion between their transition formulas:

1. **Start State**:
   - **$\epsilon$-NFA $\to$ NFA**: Same start state as the $\epsilon$-NFA ($q_0$).
   - **$\epsilon$-NFA $\to$ DFA**: The entire $\epsilon$-closure of the $\epsilon$-NFA's start state, i.e., $\epsilon\text{-closure}(q_0)$, treated as a single composite (conjugated) state.
2. **Transition Function**:
   - **$\epsilon$-NFA $\to$ NFA**: Apply $\epsilon$-closure first, then the move on input $a$, then $\epsilon$-closure again:
     $$\delta_{\text{NFA}}(q, a) = \epsilon\text{-closure}\big(\delta_{\epsilon\text{-NFA}}(\epsilon\text{-closure}(q), a)\big)$$
   - **$\epsilon$-NFA $\to$ DFA**: No initial $\epsilon$-closure step is needed because each DFA state $S$ is already a closed set of states. Directly apply $\delta_{\epsilon\text{-NFA}}$ on input $a$ to every $q \in S$, take the union, and then take the $\epsilon$-closure of the result:
     $$\delta_{\text{DFA}}(S, a) = \epsilon\text{-closure}\left(\bigcup_{q \in S} \delta_{\epsilon\text{-NFA}}(q, a)\right)$$
3. **Number of States**:
   - **$\epsilon$-NFA $\to$ NFA**: Same number of states as the $\epsilon$-NFA (e.g., 3 states remain 3 states).
   - **$\epsilon$-NFA $\to$ DFA**: Can produce more states than the $\epsilon$-NFA because DFA states are subsets of the original states (analogous to subset construction for NFA $\to$ DFA).
4. **Final States**:
   - Any DFA state set $S$ containing at least one accepting state of the $\epsilon$-NFA becomes an accepting state in the DFA.

#### Worked Example: Converting the $a^*b^*c^*$ $\epsilon$-NFA to a DFA
- **Given $\epsilon$-NFA** (3 states: $q_0$ start, $q_1$, $q_2$ final):
  - $q_0 \xrightarrow{a} q_0$, $q_0 \xrightarrow{\epsilon} q_1$
  - $q_1 \xrightarrow{b} q_1$, $q_1 \xrightarrow{\epsilon} q_2$
  - $q_2 \xrightarrow{c} q_2$
- **Step 1: Start State**:
  - $\epsilon\text{-closure}(q_0) = \{q_0, q_1, q_2\}$.
- **Step 2: Compute Transitions for Reachable Sets**:
  - From $\{q_0, q_1, q_2\}$:
    - On $a$: $\epsilon\text{-closure}(\{q_0\}) = \{q_0, q_1, q_2\}$
    - On $b$: $\epsilon\text{-closure}(\{q_1\}) = \{q_1, q_2\}$ (new state)
    - On $c$: $\epsilon\text{-closure}(\{q_2\}) = \{q_2\}$ (new state)
  - From $\{q_1, q_2\}$:
    - On $a$: $\epsilon\text{-closure}(\emptyset) = \emptyset$ (dead state; must be included in a DFA to handle invalid inputs)
    - On $b$: $\epsilon\text{-closure}(\{q_1\}) = \{q_1, q_2\}$
    - On $c$: $\epsilon\text{-closure}(\{q_2\}) = \{q_2\}$
  - From $\{q_2\}$:
    - On $a$: $\emptyset$
    - On $b$: $\emptyset$
    - On $c$: $\epsilon\text{-closure}(\{q_2\}) = \{q_2\}$
  - From $\emptyset$ (dead state):
    - On $a, b, c$: $\emptyset$
- **Step 3: Rename and Identify Final States**:
  - Let $A = \{q_0, q_1, q_2\}$ (start, final), $B = \{q_1, q_2\}$ (final), $C = \{q_2\}$ (final), and $D = \emptyset$ (non-final dead state).
  - All three states $A, B, C$ are accepting because each contains $q_2$.
  - Final DFA transitions:
    - $A \xrightarrow{a} A$, $A \xrightarrow{b} B$, $A \xrightarrow{c} C$
    - $B \xrightarrow{a} D$, $B \xrightarrow{b} B$, $B \xrightarrow{c} C$
    - $C \xrightarrow{a, b} D$, $C \xrightarrow{c} C$
    - $D \xrightarrow{a, b, c} D$
- **Verification & Intuition**: Every state ($A, B, C, D$) has exactly one transition for every input symbol ($a, b, c$), satisfying the DFA definition. Designing the DFA for $a^*b^*c^*$ directly is tricky, whereas designing the $\epsilon$-NFA and converting it systematically is straightforward.

---

### 2. DFA Minimization: Motivation and Concepts
A DFA obtained via conversion or manual design is not always minimal. Extra states increase design and implementation complexity. Two kinds of unnecessary states exist:

1. **Redundant (Equivalent) States**:
   - States that behave identically for all input sequences.
   - Example shown by the teacher: if both $q_0$ and $q_1$ stay on themselves on input $0$ and transition to $q_2$ on input $1$ (with the same acceptance status), they are equivalent and can be merged into a single state.
2. **Unreachable States**:
   - States that cannot be reached from the start state via any input string (no incoming transitions from reachable states; self-loops or outgoing arcs from the state itself do not make it reachable).
   - Example shown by the teacher: adding a state $q_3$ with outgoing transitions on $0$ and $1$ (and starting from a separate $q_{\text{start}}$ that never reaches $q_3$) leaves $q_3$ unreachable, so it can be removed.

**Goal of DFA Minimization**:
1. Eliminate all unreachable states.
2. Merge all equivalent (redundant) states.

**Two Minimization Approaches**:
1. **Equivalence Check / Partitioning Method** (covered in this lecture).
2. **Table-Filling Algorithm / Myhill-Nerode Theorem** (named after its two founders; deferred to the next class).

---

### 3. Partitioning (Equivalence Check) Method

#### General Algorithm
1. **Remove Unreachable States**: Inspect the transition diagram or table and discard any state not reachable from the start state.
2. **Initial Partition ($P_0$, 0-equivalence)**: Split the remaining states into two groups:
   - Non-final (non-accepting) states.
   - Final (accepting) states.
3. **Iterative Refinement ($P_k$ from $P_{k-1}$)**:
   - Examine pairs of states within each group of $P_{k-1}$.
   - Two states $u$ and $v$ remain in the same group in $P_k$ if and only if, for **every** input symbol $a \in \Sigma$, $\delta(u, a)$ and $\delta(v, a)$ fall into the **same** group in $P_{k-1}$.
   - If they transition to different groups in $P_{k-1}$ for even one input symbol, they are distinguishable and must be separated. A separated state must be checked against other existing compatible groups (non-final with non-final, or final with final) before creating a new singleton group.
4. **Termination**: Stop when two consecutive partitions are identical ($P_k = P_{k-1}$).
5. **Construct Minimized DFA**: Each group in the final partition becomes a single state in the minimized DFA.

#### Worked Example 1: 5-State DFA Diagram ($A, B, C, D, E$)
- **Given DFA** (alphabet $\{0, 1\}$, start state $A$, final state $E$, all states reachable):
  - $A$: $0 \to B$, $1 \to C$
  - $B$: $0 \to B$, $1 \to D$
  - $C$: $0 \to B$, $1 \to C$
  - $D$: $0 \to B$, $1 \to E$
  - $E$: $0 \to B$, $1 \to C$
- **Partition $P_0$** (non-final vs. final):
  $$P_0 = \{\{A, B, C, D\}, \{E\}\}$$
- **Partition $P_1$** (check transitions against $P_0$):
  - $(A, B)$: on $0 \to (B, B)$ (same set); on $1 \to (C, D)$ (same set in $P_0$). Stay together.
  - $(B, C)$: on $0 \to (B, B)$ (same set); on $1 \to (D, C)$ (same set in $P_0$). $C$ stays with $A, B$.
  - $(B, D)$: on $0 \to (B, B)$ (same set); on $1 \to (D, E)$ ($D$ and $E$ are in **different** sets in $P_0$). $D$ separates into its own group (cannot merge with $E$ since $E$ is final).
  $$P_1 = \{\{A, B, C\}, \{D\}, \{E\}\}$$
- **Partition $P_2$** (check transitions against $P_1$):
  - $(A, B)$: on $0 \to (B, B)$; on $1 \to (C, D)$. In $P_1$, $C$ and $D$ are in **different** sets, so $B$ separates from $A$.
  - $(A, C)$: on $0 \to (B, B)$; on $1 \to (C, C)$. Same sets in $P_1$, so $\{A, C\}$ stay together.
  - Check if $B$ can merge with $\{D\}$: on $0 \to (B, B)$; on $1 \to (D, E)$, which are in **different** sets in $P_1$. Thus $B$ forms $\{B\}$.
  $$P_2 = \{\{A, C\}, \{B\}, \{D\}, \{E\}\}$$
- **Partition $P_3$** (check transitions against $P_2$):
  - $(A, C)$: on $0 \to (B, B)$ (same set); on $1 \to (C, C)$ (same set). No changes occur.
  $$P_3 = \{\{A, C\}, \{B\}, \{D\}, \{E\}\}$$
- Since $P_3 = P_2$, stop.
- **Minimized DFA** (4 states, merging $A$ and $C$):
  - $\{A, C\}$ (start): $0 \to B$, $1 \to \{A, C\}$
  - $B$: $0 \to B$, $1 \to D$
  - $D$: $0 \to B$, $1 \to E$
  - $E$ (final): $0 \to B$, $1 \to \{A, C\}$

#### Worked Example 2: 8-State Transition Table ($q_0$ to $q_7$)
- **Unreachable State Detection from a Transition Table**:
  - Instead of redrawing the diagram, scan the $0$ and $1$ next-state columns. Any non-start state that never appears as a destination in either column is unreachable.
  - Here, **$q_3$** does not appear anywhere in the $0$ or $1$ transition columns, so $q_3$ is unreachable and eliminated upfront. (Note: keeping an unreachable state during partitioning does not change the equivalence classes of reachable states, but creates unnecessary comparisons.)
- **Remaining States**: $q_0$ (start), $q_1, q_2$ (final), $q_4, q_5, q_6, q_7$.
- **Partition $P_0$** (non-final vs. final):
  $$P_0 = \{\{q_0, q_1, q_4, q_5, q_6, q_7\}, \{q_2\}\}$$
- **Partition $P_1$** (walked through on the table against $P_0$):
  - $(q_0, q_1)$: $q_0 \xrightarrow{0} q_1, q_0 \xrightarrow{1} q_5$; $q_1 \xrightarrow{0} q_6, q_1 \xrightarrow{1} q_2$. Since $q_5$ (non-final) and $q_2$ (final) are in different sets in $P_0$, $q_1$ separates from $q_0$.
  - $(q_0, q_4)$: $q_4 \xrightarrow{0} q_7, q_4 \xrightarrow{1} q_5$. Both $(q_1, q_7)$ and $(q_5, q_5)$ are in the same set in $P_0$, so $q_4$ stays with $q_0$.
  - $(q_4, q_5)$: on $0$, $q_4 \to q_7$ and $q_5 \to q_2$ ($q_7$ non-final, $q_2$ final), so $q_5$ fails against $q_4$. Checking $q_5$ against $q_1$: on $0$, $q_1 \to q_6$ and $q_5 \to q_2$ (different sets in $P_0$), so $q_5$ separates into its own group $\{q_5\}$.
  - $(q_4, q_6)$: on $0$ they go to $(q_7, q_6)$ and on $1$ to $(q_5, q_4)$ (or $(q_4, q_5)$), which are in the same non-final set of $P_0$, so $q_6$ stays in $\{q_0, q_4, q_6\}$.
  - $(q_6, q_7)$: fails because one transitions to $q_4$ (non-final) and the other to $q_2$ (final), so $q_7$ cannot join $\{q_0, q_4, q_6\}$.
  - $(q_1, q_7)$: both transition to $q_6$ on $0$ and $q_2$ on $1$, so $q_7$ joins $\{q_1, q_7\}$.
  $$P_1 = \{\{q_0, q_4, q_6\}, \{q_1, q_7\}, \{q_5\}, \{q_2\}\}$$
- **Subsequent Partitions ($P_2, \dots$)**:
  - The teacher explained how refinement continues using $P_1$ (e.g., re-checking $\{q_0, q_4, q_6\}$ and $\{q_1, q_7\}$ based on the 4 groups of $P_1$, noting that $q_6$ separates in the next step and $q_1, q_7$ must also be re-verified) until two consecutive partitions become identical.

#### Brief Slide Example: Multiple Final States
- The teacher showed one more slide example with 7 states and multiple accepting states ($B, C, G$).
- Highlighted point: when there are multiple accepting states, they start together in $P_0$ and must also be tested against each other in $P_1, P_2, \dots$. In this example, final states $B$ and $C$ stayed merged while $G$ separated, and the 7 states minimized down to 4 states.

## Exam / Important Points
- **Do not mix up the transition formulas**:
  - $\epsilon$-NFA $\to$ NFA: $\epsilon$-closure, then move on $a$, then $\epsilon$-closure. Number of states stays the same.
  - $\epsilon$-NFA $\to$ DFA: move on $a$ (across the union of states in the set), then $\epsilon$-closure. Start state is $\epsilon\text{-closure}(q_0)$, and the number of states can grow.
- **Include the dead state ($\emptyset$) in DFAs**: A DFA must have exactly one outgoing transition from every state for every input symbol in $\Sigma$, including invalid/rejected symbols.
- **Always reference the immediately preceding partition ($P_{k-1}$)** when forming $P_k$; do not look back at $P_0$.
- **Finding unreachable states in a transition table**: Check the next-state columns for every input symbol; any non-start state missing from all transition columns is unreachable.
- **Multiple final states must be checked too**: Final states are not automatically equivalent to each other; they can split during refinement just like non-final states.
- **Stopping criterion**: Stop only when two consecutive partitions are completely unchanged ($P_k = P_{k-1}$).
- **Exam format note**: Questions may provide the DFA either as a state transition diagram or as a transition table.

## Announcements & Logistics
- **Homework / Exercise**: Convert the $\epsilon$-NFA examples from the earlier $\epsilon$-NFA-to-NFA lecture into DFAs using the $\epsilon$-NFA-to-DFA conversion method.
- **Slides**: The teacher will share the lecture slides after making a few corrections.
- **Next Class**: Table-filling algorithm (Myhill-Nerode theorem) for DFA minimization.

## Open Questions / Unclear Parts
- **32:44 - 34:36**: In the 8-state transition table example ($q_0$ to $q_7$), the slide itself was not visible in the audio, so only the transitions read aloud by the teacher ($q_0, q_1, q_4$, partial $q_5, q_6, q_7$) and partitions $P_0$ and $P_1$ are fully documented; $P_2$ onward was summarized verbally rather than worked line by line.
- **36:40 - 37:15**: In the 7-state multiple-final-state slide example, the exact grouping of non-final states ($D, E, F$) was spoken very briefly and fast (final states $B, C, G$ split into $\{B, C\}$ and $\{G\}$, $A$ stayed singleton, total 7 states reduced to 4).
