---
course: "CSE 3103: Theory of Computation (TOC)"
class: "TOC - 7"
duration: "33:27"
---
# TOC - 7: Conversion from Epsilon-NFA to NFA

## Overview
Subject check: TOC (confidence: high; the lecture recaps NFA-to-DFA subset construction and $\epsilon$-NFA motivation, and teaches $\epsilon$-NFA to NFA conversion using $\epsilon$-closures).

Continuity: Recaps last class's NFA-to-DFA conversion (subset generation method) and $\epsilon$-NFA motivation ($a^* b^* c^*$); no specific topic was announced for next class because time ran out while solving a second $\epsilon$-NFA to NFA example on the board.

This lecture transitions from motivating $\epsilon$-NFAs to systematically removing $\epsilon$-transitions to obtain an equivalent NFA. After reviewing why NFAs and $\epsilon$-NFAs are easy to design but cannot be implemented directly without converting to an equivalent DFA (or first to an NFA and then to a DFA), the teacher derives the formal transition formula for $\epsilon$-NFA to NFA conversion using $\epsilon$-closures. The method is demonstrated end-to-end on the $a^* b^* c^*$ $\epsilon$-NFA and then practiced interactively on a second $\{0, 1\}$ $\epsilon$-NFA on the board.

## Topic Map
- Recap: NFA-to-DFA Conversion and $\epsilon$-NFA Motivation
  - Design ease vs. physical implementation of NFA and $\epsilon$-NFA
  - Subset generation method ($2^n$ subsets vs. reachable newcomer states)
  - Motivation for $\epsilon$-NFA using $L = a^* b^* c^*$
- $\epsilon$-NFA to NFA Conversion: Core Idea and Formula
  - Eliminating $\epsilon$-transitions while preserving the language
  - Direct $\epsilon$-transitions (table) vs. $\epsilon$-closure (direct + indirect, including self)
  - Transition formula: $\delta_{\text{NFA}}(q, a) = \epsilon\text{-closure}\big(\delta_{\epsilon\text{-NFA}}(\epsilon\text{-closure}(q), a)\big)$
  - Final state rule: states whose $\epsilon$-closure contains an original final state
- Worked Example 1: Converting the $a^* b^* c^*$ $\epsilon$-NFA to an NFA
  - $\epsilon$-NFA transition table
  - $\epsilon$-closure computation for $q_0, q_1, q_2$
  - Resulting NFA transition table and final states
  - Resulting NFA diagram and string-acceptance verification ($\epsilon$, $c$, $caa$)
- Worked Example 2: Binary Alphabet $\{0, 1\}$ $\epsilon$-NFA (Interactive Board Exercise)
  - 4-state $\epsilon$-NFA ($q_0, q_1, q_2, q_3$) over $\{0, 1\}$
  - $\epsilon$-closure computation for all four states
  - Computing $\delta_{\text{NFA}}(q_0, 0)$ on the board

## Detailed Notes

### Recap: NFA-to-DFA Conversion and Epsilon-NFA Motivation
- **Why convert NFA to DFA:** NFAs are easier to design than DFAs, but NFAs cannot be directly brought into physical/hardware implementation. Therefore, we find an equivalent DFA using the **subset generation method**.
- **Subset generation optimization:** If an NFA has $n$ states, its power set has $2^n$ subsets (e.g., $3 \text{ states} \to 8$, $4 \text{ states} \to 16$, $5 \text{ states} \to 32$). Instead of examining all $2^n$ subsets, start from the start state and compute transitions only for newly discovered ("newcomer") subset states. The resulting DFA's states form a subset of the power set of NFA states.
- **Why $\epsilon$-NFA is needed:** For a language like $a^* b^* c^*$, designing a plain NFA directly is not immediately obvious, whereas an $\epsilon$-NFA is natural:
  - $q_0$ (start state): self-loop on $a$ (zero or more $a$'s), $\epsilon$-transition to $q_1$.
  - $q_1$: self-loop on $b$ (zero or more $b$'s), $\epsilon$-transition to $q_2$.
  - $q_2$ (final state): self-loop on $c$ (zero or more $c$'s).
  - Strings such as a single $a$, a single $b$, or the empty string ("nothing", $\epsilon$) belong to $a^* b^* c^*$, so there must be a path from $q_0$ to the accepting state $q_2$ without reading additional symbols.
- **Need for conversion:** Just like an NFA, an $\epsilon$-NFA cannot be directly implemented physically. We must find an equivalent DFA, or at least an equivalent NFA first (from which we can then convert to a DFA; or we can convert directly from $\epsilon$-NFA to DFA using a similar closure concept).

### Epsilon-NFA to NFA Conversion: Core Idea and Formula
- **Difference between $\epsilon$-NFA and NFA:** The only structural difference is the presence of $\epsilon$-transitions. To convert an $\epsilon$-NFA to an NFA, we eliminate all $\epsilon$-transitions while preserving the exact language accepted by the machine (they cannot be removed arbitrarily).
- **Direct $\epsilon$-transitions vs. $\epsilon$-closure:**
  - In the $\epsilon$-NFA transition table, the $\epsilon$ column lists only **direct** $\epsilon$-transitions from each state.
  - The $\epsilon$-closure of a state $q$, denoted $\epsilon\text{-closure}(q)$, contains $q$ itself plus all states reachable from $q$ via **direct or indirect** $\epsilon$-transitions (zero or more $\epsilon$-steps).
- **NFA Transition Formula:** For any state $q$ and any input symbol $a \in \Sigma$ (where $a$ is a variable standing for any alphabet symbol such as $a, b, c$ or $0, 1$):
  $$\delta_{\text{NFA}}(q, a) = \epsilon\text{-closure}\big(\delta_{\epsilon\text{-NFA}}(\epsilon\text{-closure}(q), a)\big)$$
  Step-by-step evaluation:
  1. Compute $\epsilon\text{-closure}(q)$ (returns a set of states).
  2. Using the $\epsilon$-NFA transition table $\delta_{\epsilon\text{-NFA}}$, find all states reachable on symbol $a$ from every state in $\epsilon\text{-closure}(q)$ and take their union.
  3. Take the $\epsilon$-closure of the resulting set of states. (Note: the $\epsilon$-closure of the empty set $\emptyset$ is $\emptyset$.)
- **Final (Accepting) States Rule:** A state $q$ is a final state in the converted NFA if and only if $\epsilon\text{-closure}(q)$ contains at least one final state of the original $\epsilon$-NFA.

### Worked Example 1: Converting the a*b*c* Epsilon-NFA to an NFA
1. **$\epsilon$-NFA Transition Table ($\delta_{\epsilon\text{-NFA}}$):**
   - Start state: $q_0$; Final state: $q_2$.

   | State | $a$ | $b$ | $c$ | $\epsilon$ |
   | :--- | :--- | :--- | :--- | :--- |
   | $\to q_0$ | $\{q_0\}$ | $\emptyset$ | $\emptyset$ | $\{q_1\}$ |
   | $q_1$ | $\emptyset$ | $\{q_1\}$ | $\emptyset$ | $\{q_2\}$ |
   | $*q_2$ | $\emptyset$ | $\emptyset$ | $\{q_2\}$ | $\emptyset$ |

2. **Compute $\epsilon$-closures:**
   - $\epsilon\text{-closure}(q_0) = \{q_0, q_1, q_2\}$ (stays at $q_0$, reaches $q_1$ directly, and reaches $q_2$ indirectly via $q_1$)
   - $\epsilon\text{-closure}(q_1) = \{q_1, q_2\}$
   - $\epsilon\text{-closure}(q_2) = \{q_2\}$

3. **Compute NFA Transitions ($\delta_{\text{NFA}}$):**
   - **From $q_0$** ($\epsilon\text{-closure}(q_0) = \{q_0, q_1, q_2\}$):
     - On $a$: $\{q_0, q_1, q_2\} \xrightarrow{a} \{q_0\}$, and $\epsilon\text{-closure}(\{q_0\}) = \{q_0, q_1, q_2\}$.
     - On $b$: $\{q_0, q_1, q_2\} \xrightarrow{b} \{q_1\}$, and $\epsilon\text{-closure}(\{q_1\}) = \{q_1, q_2\}$.
     - On $c$: $\{q_0, q_1, q_2\} \xrightarrow{c} \{q_2\}$, and $\epsilon\text{-closure}(\{q_2\}) = \{q_2\}$.
   - **From $q_1$** ($\epsilon\text{-closure}(q_1) = \{q_1, q_2\}$):
     - On $a$: $\{q_1, q_2\} \xrightarrow{a} \emptyset$, and $\epsilon\text{-closure}(\emptyset) = \emptyset$.
     - On $b$: $\{q_1, q_2\} \xrightarrow{b} \{q_1\}$, and $\epsilon\text{-closure}(\{q_1\}) = \{q_1, q_2\}$.
     - On $c$: $\{q_1, q_2\} \xrightarrow{c} \{q_2\}$, and $\epsilon\text{-closure}(\{q_2\}) = \{q_2\}$.
   - **From $q_2$** ($\epsilon\text{-closure}(q_2) = \{q_2\}$):
     - On $a$: $\{q_2\} \xrightarrow{a} \emptyset \implies \emptyset$.
     - On $b$: $\{q_2\} \xrightarrow{b} \emptyset \implies \emptyset$.
     - On $c$: $\{q_2\} \xrightarrow{c} \{q_2\} \implies \epsilon\text{-closure}(\{q_2\}) = \{q_2\}$.

4. **Determine Final States of the NFA:**
   - Since $q_2$ is the original final state and $q_2$ appears in $\epsilon\text{-closure}(q_0)$, $\epsilon\text{-closure}(q_1)$, and $\epsilon\text{-closure}(q_2)$, **all three states** ($q_0, q_1, q_2$) become final states.

5. **Resulting NFA Transition Table and Diagram:**

   | State | $a$ | $b$ | $c$ |
   | :--- | :--- | :--- | :--- |
   | $\to *q_0$ | $\{q_0, q_1, q_2\}$ | $\{q_1, q_2\}$ | $\{q_2\}$ |
   | $*q_1$ | $\emptyset$ | $\{q_1, q_2\}$ | $\{q_2\}$ |
   | $*q_2$ | $\emptyset$ | $\emptyset$ | $\{q_2\}$ |

   ```mermaid
   flowchart LR
     start(( )) --> q0((("q0")))
     q0 -->|a| q0
     q0 -->|a, b| q1((("q1")))
     q0 -->|a, b, c| q2((("q2")))
     q1 -->|b| q1
     q1 -->|b, c| q2
     q2 -->|c| q2
   ```

6. **Verification with Example Strings:**
   - $\epsilon$ (empty string): accepted because the start state $q_0$ is itself a final state.
   - $c$: from $q_0$ on $c$ goes to $q_2$ (final), accepted ($a^0 b^0 c^1$).
   - $caa$: from $q_0$ on $c$ goes to $q_2$, which has no transition on $a$, so the string cannot finish consuming the input and is rejected.
   - **Acceptance condition reminder:** A string is accepted only when two conditions both hold: (1) the machine ends in a final state, and (2) the input tape (whatever structure feeds the input, such as a queue or stack) is completely empty.

### Worked Example 2: Binary Alphabet {0, 1} Epsilon-NFA (Board Exercise)
- After briefly showing a slide summary of the algorithm steps and a slide example over $\{0, 1\}$, the teacher drew a 4-state $\epsilon$-NFA on the board ($q_0, q_1, q_2, q_3$ over alphabet $\{0, 1\}$, with $q_0$ as start state and $q_3$ as final state) and asked students to solve it step by step on the board.
- **Verified $\epsilon$-closures** (checked orally with the class):
  - $\epsilon\text{-closure}(q_0) = \{q_0, q_1, q_3\}$
  - $\epsilon\text{-closure}(q_1) = \{q_1, q_3\}$
  - $\epsilon\text{-closure}(q_2) = \{q_2\}$
  - $\epsilon\text{-closure}(q_3) = \{q_3\}$
- **Computing $\delta_{\text{NFA}}(q_0, 0)$:**
  - Starting from $\epsilon\text{-closure}(q_0) = \{q_0, q_1, q_3\}$, check where those states go on input $0$ in the $\epsilon$-NFA, then take the $\epsilon$-closure of that set. (The teacher confirmed the board result at the end of class before time ran out; the remaining transitions in the table were left unfinished due to time.)

## Exam / Important Points
- Remember the difference between the $\epsilon$ column of an $\epsilon$-NFA transition table (only **direct** $\epsilon$-transitions) and the **$\epsilon$-closure** of a state (includes the state itself plus both **direct and indirect** $\epsilon$-transitions).
- Memorize and correctly apply the conversion formula:
  $$\delta_{\text{NFA}}(q, a) = \epsilon\text{-closure}\big(\delta_{\epsilon\text{-NFA}}(\epsilon\text{-closure}(q), a)\big)$$
- Do not forget the final-state rule: any state whose $\epsilon$-closure contains at least one original final state becomes a final state in the converted NFA.
- Remember the two conditions for string acceptance: ending in a final state AND completely exhausting the input tape.
- The teacher warned students to pay attention in class and practice $\epsilon$-closure and transition table steps rather than sitting inattentively at the back.

## Announcements & Logistics
None mentioned.

## Open Questions / Unclear Parts
- **19:22-20:11:** The teacher briefly referred to a slide summarizing the algorithm steps and showing a worked $\{0, 1\}$ example on the projector without reading the full transitions aloud.
- **20:38-21:18 and 23:55-25:18:** In Worked Example 2, the teacher drew the 4-state $\{0, 1\}$ $\epsilon$-NFA on the board and a student filled in the $\epsilon$-NFA transition table silently. Only parts of the diagram were spoken aloud ($q_0$ start, $q_3$ final, $q_0 \xrightarrow{0} q_0$, $q_0 \xrightarrow{\epsilon} q_1$, and the $\epsilon$-closures $\{q_0, q_1, q_3\}$, $\{q_1, q_3\}$, $\{q_2\}$, $\{q_3\}$), so the exact $0$ and $1$ edges involving $q_1, q_2, q_3$ are not fully recoverable from audio alone.
- **30:40-33:04:** A student computed $\delta_{\text{NFA}}(q_0, 0)$ silently on the board; in the oral check (31:44-33:03), $q_2$ is mentioned as a $0$-transition target from $\{q_0, q_1, q_3\}$, while the teacher confirms "$q_0, q_1, q_3$" at 32:56-33:02 without reading the full board entry cleanly.
