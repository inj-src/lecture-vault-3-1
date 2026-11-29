---
course: "CSE 3103: Theory of Computation (TOC)"
class: "TOC - 3"
duration: "44:04"
---
# TOC - 3: DFA Design Patterns, Complement Construction, and Transition Tables

## Overview
Subject check: TOC (confidence: high; the lecture covers Deterministic Finite Automata design patterns, dead states, state transition tables, extended transition functions, and DFA complement constructions)

Continuity: Direct follow-up to TOC - 2. It recaps TOC - 2's examples, covers the announced "begins or ends with 01" topic, and stops just as binary numbers divisible by 3 are introduced (deferred to next class).

This lecture focuses on practical techniques for designing Deterministic Finite Automata (DFAs) over $\Sigma = \{0,1\}$ and $\Sigma = \{a,b\}$, bridging basic examples to systematic design strategies. After reviewing early DFA patterns and dead states, the teacher demonstrates how to combine two DFAs into an inclusive-OR machine, how to use complementation (designing the opposite language and flipping accepting states) for negative or bounded-count constraints, and how to represent a DFA as a state transition table.

## Topic Map
- Recap of Previous DFA Examples and Dead States (01:04 - 07:03)
  - Odd number of 0s and odd number of 1s (4 parity states: A, B, C, final)
  - Role of dead / trap states in DFAs
  - Length exactly 2 over $\{0,1\}$
  - Strings starting with `01` (with trace of `0100001`)
- Strings Ending with `01` (07:03 - 15:10)
  - General DFA design convention (minimum-length skeleton first, then fill missing transitions)
  - Handling loops and resets on `0` and `1`
  - Worked traces (`11101101101` accepted, `011011` rejected)
  - Compiler analogy and brief preview of NFA vs. DFA
- Combined Pattern: Starts / Ends with `01` (15:10 - 25:30)
  - $L_1$: starts AND ends with `01` (homework)
  - $L_2$: starts OR ends with `01`, exclusive OR / not both (homework)
  - $L_3$: starts OR ends with `01`, inclusive OR / or both (worked in class)
  - Multiple final states in a DFA
- Complement Construction Technique (25:30 - 43:35)
  - Strings NOT containing `aabb` as a substring over $\{a,b\}$
    - Designing the complement $L^c$ ("must contain `aabb`")
    - Avoiding odd/even `a`-count traps on $q_2$
    - Flipping final and non-final states
  - State transition table representation and transition vs. extended transition function
  - At most one `b` over $\{a,b\}$ (via complement: at least two `b`s)
  - No two equal adjacent neighbors over $\{a,b\}$ (via complement: contains `aa` or `bb`)
- Next Topic Preview and Wrap-up (43:35 - 44:04)
  - Binary numbers divisible by 3 (deferred to next class)

## Detailed Notes

### 1. Recap: Odd 0s / Odd 1s, Dead States, Length 2, and Starts with `01` (01:04 - 07:03)
- **Odd 0s and Odd 1s (4-state parity DFA):**
  - The teacher reviewed the four states from the previous class and noted that choosing a different state as final yields three related languages:
    - `A` (start state): even number of 0s, even number of 1s.
    - `B`: odd number of 1s, even number of 0s.
    - `C`: odd number of 0s, even number of 1s.
    - 4th state (final state): odd number of 0s, odd number of 1s.
  - No matter how many times you loop around the graph, reaching `B`, `C`, or `A` guarantees those exact parity counts.
- **Dead / Trap States:**
  - Because a DFA must define a transition for every input symbol in $\Sigma$ from every state (including final states), non-accepting **dead states** (or **trap states**) are used when an input violates language membership. Once a string enters a dead state, it stays there and is rejected.
- **Length Exactly 2 over $\{0,1\}$:**
  - Accepts only the 4 strings $\{00, 01, 10, 11\}$.
  - Transitions: $A \xrightarrow{0,1} B \xrightarrow{0,1} C$ (final).
  - Strings of length 0 or 1 fail to reach $C$; any string of length $\ge 3$ (e.g., `011`) transitions from $C$ on `0` or `1` to dead state $D$, which self-loops on `0, 1`.
- **Starts with `01`:**
  - Skeleton: $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$ (final, self-loops on `0, 1`).
  - Dead state $q_3$ (self-loops on `0, 1`): $q_0 \xrightarrow{1} q_3$ (starts with `1`) and $q_1 \xrightarrow{0} q_3$ (starts with `00`, e.g., `001`).
  - Trace of `0100001`: $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$, then all remaining symbols keep the machine in $q_2$ (accepted).

### 2. Strings Ending with `01` (07:03 - 15:10)
- **Language:** $L = \{w \in \{0,1\}^* \mid w \text{ ends with } 01\}$.
- **General DFA Design Convention:**
  1. Identify the minimum-length string in the language (here `01`) and build its backbone path: $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$ (with $q_2$ final).
  2. Fill in every missing transition for all states so that both the DFA requirement (complete transitions for every symbol) and the language definition hold.
- **Filling Missing Transitions:**
  - From $q_0$ on `1`: self-loop to $q_0$ (leading `1`s do not contribute toward `01`, e.g., `11101`).
  - From $q_1$ on `0`: self-loop to $q_1$ (extra consecutive `0`s preserve the most recent symbol as `0`, so a subsequent `1` still completes `01`).
  - From $q_2$ on `0`: go back to $q_1$ (we ended in `01`, then saw `0`; only one `1` is now needed to end in `01` again).
  - From $q_2$ on `1`: go back to $q_0$ (a `1` after `01` gives `...011`, so we must wait for a fresh `0` then `1`).
- **Worked Traces:**
  - `11101101101`: $q_0 \xrightarrow{1,1,1} q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{1} q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{1} q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$ $\to$ ends in final state $q_2$ (valid/accepted).
  - `011011`: $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{1} q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2 \xrightarrow{1} q_0$ $\to$ ends in non-final state $q_0$ (rejected).
- **Teacher's Analogy (Compilers & NFA Preview):**
  - Every DFA acts like a tiny compiler for a small language: it allows all valid programs (infinitely many variations) to pass and blocks all invalid ones (syntax errors). Larger programming-language compilers (taught in the 4-1 Compiler Design course) work on the same principle at a much larger scale.
  - Briefly previews **NFA** (Non-deterministic Finite Automata, next major topic): NFAs allow ambiguity or missing transitions (only modeling accepting cases), whereas physical implementations must be deterministic, so NFAs ultimately map back to DFAs.

### 3. Starts / Ends with `01` Variants (15:10 - 25:30)
The teacher contrasted three languages over $\Sigma = \{0,1\}$:
1. $L_1 = \{w \in \{0,1\}^* \mid w \text{ starts and ends with } 01\}$ (both conditions must hold; complementary). Assigned as homework.
2. $L_2 = \{w \in \{0,1\}^* \mid w \text{ starts or ends with } 01 \text{ (exclusive OR, not both)}\}$ (i.e., $L_3 \setminus L_1$: strings that both start and end with `01` must be rejected). Assigned as homework.
3. $L_3 = \{w \in \{0,1\}^* \mid w \text{ starts with } 01, \text{ ends with } 01, \text{ or both}\}$ (inclusive OR). Solved in class.

- **DFA Construction for $L_3$:**
  - Build two sub-DFAs and link them via the missing transitions on $q_0$ and $q_1$:
    - **Starts-with-`01` branch (also covers "both"):** $q_0 \xrightarrow{0} q_1 \xrightarrow{1} q_2$ (final, self-loops on `0, 1`, because once a string begins with `01`, anything following it keeps it in $L_3$, including `0101`).
    - **Ends-with-`01` branch:** $q_3 \xrightarrow{0} q_4 \xrightarrow{1} q_5$ (final), with $q_3 \xrightarrow{1} q_3$, $q_4 \xrightarrow{0} q_4$, $q_5 \xrightarrow{0} q_4$, and $q_5 \xrightarrow{1} q_3$.
    - **Connecting transitions:**
      - $q_0 \xrightarrow{1} q_3$: starting with `1` rules out "starts with `01`", so the machine moves to $q_3$ to enforce "ends with `01`".
      - $q_1 \xrightarrow{0} q_4$: starting with `00` rules out "starts with `01`", and since the latest symbol is `0`, it moves to $q_4$ (needing only a `1` to end with `01`).
  - Note: $L_3$ uses two final states ($q_2$ and $q_5$). A DFA has a single start state ($q_0$) but may have a set of multiple final states ($F$).

```mermaid
flowchart LR
    start(( )) --> q0((q0))
    q0 -->|0| q1((q1))
    q1 -->|1| q2(((q2)))
    q2 -->|0,1| q2

    q0 -->|1| q3((q3))
    q1 -->|0| q4((q4))

    q3 -->|1| q3
    q3 -->|0| q4
    q4 -->|0| q4
    q4 -->|1| q5(((q5)))
    q5 -->|0| q4
    q5 -->|1| q3
```

### 4. Complement Construction: Strings Not Containing `aabb` (25:30 - 33:25)
- **Language:** $L = \{w \in \{a,b\}^* \mid w \text{ does not contain } aabb \text{ as a substring}\}$.
- **Why Use the Complement:** Direct construction is difficult because there is no unique minimum-length string (e.g., $\varepsilon$, $a$, $b$, and many variants are all valid, with no single skeleton). Instead, design the DFA for the complement language $L^c$ ("must contain `aabb` as a substring"), where the minimum skeleton is clear, and then flip final and non-final states.
- **DFA for $L^c$ (must contain `aabb`):**
  - Skeleton: $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_2 \xrightarrow{b} q_3 \xrightarrow{b} q_4$ (final).
  - Remaining transitions:
    - $q_0 \xrightarrow{b} q_0$ (leading `b`s are ignored).
    - $q_1 \xrightarrow{b} q_0$ (`ab` resets progress toward `aabb`).
    - $q_2 \xrightarrow{a} q_2$ (self-loop on `a` at $q_2$: if you instead sent `a` back to $q_1$, only even counts of `a` before `bb` would work and odd-count prefixes like `aaabb` would fail to reach $q_4$; staying at $q_2$ ensures two or more `a`s followed by `bb` always works).
    - $q_3 \xrightarrow{a} q_1$ (`aab` followed by `a` restarts at $q_1$, using that `a` as the first `a` of a potential `aabb`).
    - $q_4 \xrightarrow{a,b} q_4$ (once `aabb` has been seen, any suffix remains in $L^c$).
- **Worked Traces on $L^c$:**
  - `abababba`: cycles between $q_0$ and $q_1$ (`q1 -> q0 -> q1 -> q0 -> q1 -> q0 -> q0 -> q1`), never reaching $q_4$ (rejected in $L^c$, so accepted in $L$).
  - `abaabbaa`: $q_0 \xrightarrow{a} q_1 \xrightarrow{b} q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_2 \xrightarrow{b} q_3 \xrightarrow{b} q_4 \xrightarrow{a,a} q_4$ (accepted in $L^c$, so rejected in $L$).
- **Flipping for $L$ (does not contain `aabb`):**
  - Final states of $L$: $\{q_0, q_1, q_2, q_3\}$.
  - Non-final state of $L$: $\{q_4\}$.

### 5. State Transition Table & Extended Transition Function (33:25 - 37:15)
- The teacher converted the flipped DFA for $L$ ("does not contain `aabb`") into a **state transition table**:
  - `->` marks the start state ($q_0$); `*` marks final states ($q_0, q_1, q_2, q_3$). Notice $q_0$ carries both `->` and `*`.

| State | `a` | `b` |
| :--- | :--- | :--- |
| `-> * q0` | `q1` | `q0` |
| `* q1` | `q2` | `q0` |
| `* q2` | `q2` | `q3` |
| `* q3` | `q1` | `q4` |
| `q4` | `q4` | `q4` |

- **Transition Function vs. Extended Transition Function:**
  - **Transition function ($\delta$):** takes a single state and a single input symbol (`a` or `b`) and returns the next state.
  - **Extended transition function ($\hat{\delta}$ / $\delta^*$):** takes a state (such as the start state) and an entire string (e.g., `aabba`) and returns the final state reached after processing the whole string, used to test string membership in the language.

### 6. Complement Construction Example 2: At Most One `b` (37:15 - 40:10)
- **Language:** $L = \{w \in \{a,b\}^* \mid w \text{ contains at most one } b\}$ (0 or 1 `b`).
- **Complement $L^c$:** strings containing **at least two `b`s** ($\ge 2$ `b`s).
- **DFA for $L^c$:**
  - $q_0 \xrightarrow{b} q_1 \xrightarrow{b} q_2$ (final).
  - Self-loops on `a` at $q_0$, $q_1$, and $q_2$.
  - Self-loop on `b` at $q_2$ (any extra `b`s still satisfy "at least two `b`s").
- **Flipping for $L$ (at most one `b`):**
  - Final states: $\{q_0, q_1\}$ (strings with 0 `b`s or 1 `b`).
  - Non-final state: $\{q_2\}$ (strings with 2 or more `b`s).

### 7. Complement Construction Example 3: No Two Equal Neighbors (40:10 - 43:35)
- **Language:** strings over $\{a,b\}$ with **no two equal neighbors** (neither `aa` nor `bb` appears consecutively anywhere in the string).
- **Complement $L^c$:** contains at least one pair of equal adjacent symbols (`aa` or `bb`).
- **DFA for $L^c$:**
  - Two branches from $q_0$ to a shared final state $q_2$:
    - $q_0 \xrightarrow{a} q_1 \xrightarrow{a} q_2$ (final)
    - $q_0 \xrightarrow{b} q_3 \xrightarrow{b} q_2$ (final)
  - Cross-transitions for alternating symbols:
    - $q_1 \xrightarrow{b} q_3$ (saw `a` then `b`; last symbol is `b`, so another `b` completes `bb`).
    - $q_3 \xrightarrow{a} q_1$ (saw `b` then `a`; last symbol is `a`, so another `a` completes `aa`).
  - Final self-loop: $q_2 \xrightarrow{a,b} q_2$.
- **Flipping for $L$ (no two equal neighbors):**
  - Final states: $\{q_0, q_1, q_3\}$.
  - Non-final state: $\{q_2\}$.

### 8. Preview of Next Topic: Binary Numbers Divisible by 3 (43:35 - 44:04)
- Introduced the next problem: designing a DFA that accepts binary strings representing numbers divisible by 3 and rejects all others. Stopped due to end of class time; deferred to the next lecture.

## Exam / Important Points
- **DFA completeness:** Every state (including every final state) must have outgoing transitions for every symbol in $\Sigma$. Use a non-accepting dead/trap state whenever an input breaks validity permanently.
- **Design workflow:** Build the minimum-length string skeleton first, then complete all missing transitions while preserving both DFA determinism and language semantics.
- **Watch out for parity/length bugs when looping back:** In the `aabb` DFA, looping `a` from $q_2$ back to $q_1$ would mistakenly reject odd-count prefixes like `aaabb`; keeping $q_2 \xrightarrow{a} q_2$ handles two or more consecutive `a`s.
- **Multiple final states:** A DFA can have multiple final states ($F$ is a set of states), though it has only one start state.
- **Complementation trick:** When a language specifies an exclusion ("does not contain", "no two equal neighbors") or an upper bound ("at most $k$"), design the DFA for its complement ("must contain", "at least $k+1$") first, then flip final and non-final states.
- **Terminology:** Know the difference between the single-symbol transition function and the string-level extended transition function, and the standard transition table markers (`->` for start state, `*` for final states).

## Announcements & Logistics
- **Homework:** Design DFAs for $L_1$ (starts *and* ends with `01`) and $L_2$ (starts *or* ends with `01`, exclusive OR / not both).
- **Next class:** Binary numbers divisible by 3 (and upcoming NFA topic).
- **Course reference:** Mentioned that the 4th-year 1st-semester (`4-1`) Compiler Design course expands on this automaton-based language recognition.

## Open Questions / Unclear Parts
- **01:28:** The exact label of the 4th state (the final state for odd 0s and odd 1s) was not spoken aloud in the recap (only `A`, `B`, and `C` were named explicitly).
- **16:08, 29:00 - 29:15:** Faint student responses during Q&A were slightly muffled, though the teacher repeated the correct state names (`q1`, `q3`, `q4`) immediately afterward.
- **32:07:** When tracing the accepting example on the `aabb` DFA (`abaabb...`), the trailing characters after `abaabb` were spoken rapidly (the self-loop behavior at `q4` on both `a` and `b` was clear).
