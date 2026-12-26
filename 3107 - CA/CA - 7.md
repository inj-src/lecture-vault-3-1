---
course: "CSE 3107: Computer Architecture (CA)"
class: "CA - 7"
duration: "32:51"
---
# CA - 7: Binary Multiplication Circuits and Booth's Algorithm

## Overview
Subject check: CA (confidence: high; continues the ALU arithmetic circuit design sequence after adder-subtractor by covering unsigned array multipliers and signed multiplication with Booth's algorithm)

Continuity: The teacher recaps that adder and subtractor circuits were covered previously and states that the class will now design the remaining arithmetic circuits starting with multiplication (unsigned array multipliers, then signed multiplication and Booth's algorithm); nothing specific is announced for the next class.

This lecture continues the ALU design unit by introducing hardware circuits for binary multiplication, divided into unsigned and signed multiplication. For unsigned numbers, the teacher derives a modular multiplier cell ($M$) combining an AND gate with a Full Adder, builds and traces a $2 \times 2$ array multiplier, and generalizes the cascading rules to $4 \times 4$ multipliers. For signed two's-complement numbers, the teacher explains why naive unsigned multiplication and sign-extension multipliers are unsuitable or hardware-expensive, and presents Booth's multiplication algorithm along with a full 4-bit worked trace.

## Topic Map
- Arithmetic Circuit Design Continuation (Multiplication)
  - Unsigned vs. Signed Multiplication Overview
  - Unsigned Binary Multiplication Fundamentals
    - Paper-and-pencil shift-and-add example ($11 \times 13$)
    - Bitwise AND + partial-product addition + carry shift left
  - Hardware Design for Unsigned Array Multiplier
    - Single Multiplier Cell ($M$): AND gate + Full Adder + pass-through lines
    - 2-bit $\times$ 2-bit Array Multiplier
      - Manual partial-product alignment
      - Circuit interconnections and grounding rules
      - Worked trace: $11_2 \times 11_2 = 1001_2$ ($3 \times 3 = 9$)
    - Scaling to 4-bit $\times$ 4-bit Array Multiplier ($16$ cells, $8$-bit product)
  - Signed Binary Multiplication
    - Failure of naive unsigned multiplication ($1011_2 \times 1101_2$)
    - Sign-extension workaround and hardware explosion ($64$ cells vs. $16$ cells)
    - Booth's Multiplication Algorithm
      - Registers: $M$, $Q$, $A$, $Q_{-1}$, $\text{Count}$
      - Decision logic on $(Q_0, Q_{-1})$: add, subtract, or no-op
      - Arithmetic Shift Right (ARS) on $(A, Q, Q_{-1})$
      - Worked trace: $(-5) \times (-3) = +15$ ($1011_2 \times 1101_2 = 0000\,1111_2$)

## Detailed Notes

### Unsigned Binary Multiplication Fundamentals
- Multiplying two $n$-bit unsigned numbers (assumed non-negative) produces a $2n$-bit unsigned product. For example, multiplying two 4-bit unsigned numbers always fits within 8 bits.
- **Worked paper-and-pencil example** (multiplicand $= +11_{10} = 1011_2$, multiplier $= +13_{10} = 1101_2$):
  - Start from the rightmost bit (LSB) of the multiplier. Multiply the entire multiplicand by that single bit.
  - For each subsequent multiplier bit moving left, shift the partial product one position to the left.
  - Because the operands are unsigned, any empty leading bit positions in the 8-bit width are zero-extended (filled with `0`s). (By contrast, signed numbers would be extended with their sign bit, the MSB.)
  - Sum all partial products to obtain the final 8-bit product.
- **Key hardware insight**:
  - Single-bit multiplication is simply a logical **AND** operation: $0 \cdot 0 = 0$, $0 \cdot 1 = 0$, $1 \cdot 0 = 0$, $1 \cdot 1 = 1$.
  - At each bit position, we compute the AND of one multiplicand bit and one multiplier bit, add it to the corresponding bit from the previous partial product (the row above) plus any carry-in from the right, and propagate any carry-out to the left.
  - This matches the behavior of a **Full Adder**.

### Multiplier Cell ($M$) and 2-bit x 2-bit Array Multiplier
- **Basic Multiplier Module ($M$)** combines a 2-input AND gate with a Full Adder:
  - **Inputs**:
    - $x$: multiplicand bit (passed straight down as a copy to the cell below).
    - $y$: multiplier bit (shared horizontally across the row).
    - $B$: partial product bit from the previous row above (connected to Full Adder input $B$).
    - $C_{\text{in}}$: carry-in from the adjacent cell on the right (connected to Full Adder $C_{\text{in}}$).
  - **Internal connection**: $x \cdot y$ (from the AND gate) feeds into Full Adder input $A$.
  - **Outputs**:
    - $\text{Sum}$ ($S$): passed down as a partial product input $B$ to the next row (or taken directly as a final product bit $P_i$).
    - $C_{\text{out}}$: passed left to the $C_{\text{in}}$ of the cell to the left (or, for the leftmost cell in a row, passed down into the $B$ input of the leftmost cell in the next row).

```text
          x (down)        B (from row above)
          |               |
          +---+           v
     y ---| & |--->(A) [ Full ] <--- C_in (from right)
   (across) +---+      [ Adder] ---> C_out (to left / next row's leftmost B)
          |               |
          v               v
       x (copy)          Sum (P_i or next row's B)
```

- **2-bit $\times$ 2-bit multiplication layout**:
  - Multiplicand $X = x_1 x_0$, Multiplier $Y = y_1 y_0$.
  - Row 0 (using $y_0$): $x_1 y_0$, $x_0 y_0$.
  - Row 1 (using $y_1$, shifted left by 1): $x_1 y_1$, $x_0 y_1$.
- **2-bit $\times$ 2-bit circuit wiring** (4 $M$-cells in a $2 \times 2$ grid):
  - **Top row** (shares $y_0$):
    - Top-right cell $(x_0, y_0)$: $B = 0$ (ground), $C_{\text{in}} = 0$ (ground). Sum output $= P_0$. $C_{\text{out}}$ connects to top-left cell's $C_{\text{in}}$. Copy of $x_0$ passes down to bottom-right cell.
    - Top-left cell $(x_1, y_0)$: $B = 0$ (ground), $C_{\text{in}} =$ top-right $C_{\text{out}}$. Sum output passes down to bottom-right cell's $B$ input. $C_{\text{out}}$ passes down to bottom-left cell's $B$ input. Copy of $x_1$ passes down to bottom-left cell.
  - **Bottom row** (shares $y_1$, no downward $x$ copies needed):
    - Bottom-right cell $(x_0, y_1)$: $B =$ top-left Sum, $C_{\text{in}} = 0$ (ground). Sum output $= P_1$. $C_{\text{out}}$ connects to bottom-left cell's $C_{\text{in}}$.
    - Bottom-left cell $(x_1, y_1)$: $B =$ top-left $C_{\text{out}}$, $C_{\text{in}} =$ bottom-right $C_{\text{out}}$. Sum output $= P_2$, and $C_{\text{out}} = P_3$ (the MSB of the product).
- **Worked simulation trace**: $X = 11_2$ ($3_{10}$), $Y = 11_2$ ($3_{10}$), expected product $9_{10} = 1001_2$:
  1. Top-right ($x_0=1, y_0=1$): $x_0 \cdot y_0 = 1$, $B=0$, $C_{\text{in}}=0 \implies S = 1$ ($P_0 = 1$), $C_{\text{out}} = 0$.
  2. Top-left ($x_1=1, y_0=1$): $x_1 \cdot y_0 = 1$, $B=0$, $C_{\text{in}}=0 \implies S = 1$, $C_{\text{out}} = 0$.
  3. Bottom-right ($x_0=1, y_1=1$): $x_0 \cdot y_1 = 1$, $B=1$ (from top-left $S$), $C_{\text{in}}=0 \implies 1+1+0 = 10_2 \implies S = 0$ ($P_1 = 0$), $C_{\text{out}} = 1$.
  4. Bottom-left ($x_1=1, y_1=1$): $x_1 \cdot y_1 = 1$, $B=0$ (from top-left $C_{\text{out}}$), $C_{\text{in}}=1$ (from bottom-right $C_{\text{out}}$) $\implies 1+0+1 = 10_2 \implies S = 0$ ($P_2 = 0$), $C_{\text{out}} = 1$ ($P_3 = 1$).
  - Final output: $P_3 P_2 P_1 P_0 = 1001_2 = 9_{10}$.

### Scaling to 4-bit x 4-bit Array Multiplier
- The exact same $M$-cell cascading pattern scales to larger bit widths ($n \times n$ cells for $n$-bit operands):
  - A 4-bit $\times$ 4-bit unsigned multiplier uses $4 \times 4 = 16$ $M$-cells and produces an 8-bit product ($P_7 P_6 P_5 P_4 P_3 P_2 P_1 P_0$). (An 8-bit $\times$ 8-bit multiplier would need $64$ cells for a 16-bit product.)
- **Consistent wiring rules for any $n$-bit array multiplier**:
  - Every row's rightmost $C_{\text{in}}$ is tied to ground (`0`).
  - All $B$ inputs in the top row are tied to ground (`0`).
  - Within each row, $C_{\text{out}}$ of cell $j$ feeds into $C_{\text{in}}$ of cell $j+1$ (to its left).
  - For rows above the bottom row, the leftmost cell's $C_{\text{out}}$ feeds into the leftmost cell's $B$ input in the row immediately below.
  - The Sum output of the rightmost cell in row $i$ gives $P_i$ directly ($P_0, P_1, P_2$ from the first three rows in a 4-bit multiplier).
  - The bottom row outputs $P_3, P_4, P_5, P_6$ from its four Sum lines, and its leftmost $C_{\text{out}}$ gives $P_7$.

### Signed Multiplication and Limitations of Sign Extension
- **Why naive unsigned multiplication fails for signed numbers**:
  - Example: $1011_2$ ($-5$ in 4-bit two's complement) $\times$ $1101_2$ ($-3$ in 4-bit two's complement).
  - Treating the bits as unsigned in the unsigned multiplier yields `10001111`, which in 8-bit signed two's complement represents $-113_{10}$ instead of $+15_{10}$.
- **Sign-extension workaround**:
  - One can reuse the unsigned multiplier by sign-extending both $n$-bit operands to $2n$ bits (replicating the MSB sign bit into the upper bits):
    - $-5 = 1011_2 \to 1111\,1011_2$
    - $-3 = 1101_2 \to 1111\,1101_2$
  - Multiplying these 8-bit numbers as unsigned and taking only the lower 8 bits (LSB 8 bits) of the 16-bit result gives `00001111` $= +15_{10}$.
- **Why sign extension is undesirable in hardware**:
  - Doubling the input width quadruples the number of multiplier cells: for 4-bit signed numbers, an $8 \times 8$ array requires $64$ cells instead of $16$ cells ($4\times$ hardware overhead, scaling quadratically as $(2n)^2 = 4n^2$).
  - To avoid this circuit complexity, **Booth's Multiplication Algorithm** is used for signed two's-complement multiplication.

### Booth's Multiplication Algorithm
- Booth's algorithm handles signed numbers directly in $n$-bit width using addition, subtraction, arithmetic right shifting, and bit-pair decision logic. (Although control logic per step is more complex than an $M$-cell's pure AND+Add, it avoids the $4\times$ array blowup.)
- **Registers / Setup** (for $n$-bit operands, e.g., $n = 4$):
  - $M$: $n$-bit multiplicand.
  - $Q$: $n$-bit multiplier ($Q_{n-1} \dots Q_0$).
  - $A$: $n$-bit accumulator, initialized to $0$ (`0000`).
  - $Q_{-1}$: 1-bit register appended to the right of $Q_0$, initialized to `0`.
  - $\text{Count}$: loop counter initialized to $n$ (number of bits).
- **Algorithm steps** (repeat while $\text{Count} \neq 0$):
  1. Check the two-bit pair $(Q_0, Q_{-1})$:
     - $(Q_0, Q_{-1}) = 01 \implies A \leftarrow A + M$
     - $(Q_0, Q_{-1}) = 10 \implies A \leftarrow A - M$
     - $(Q_0, Q_{-1}) = 00$ or $11 \implies$ no arithmetic operation on $A$.
  2. Perform **Arithmetic Right Shift (ARS)** by 1 bit on the concatenated registers $(A, Q, Q_{-1})$:
     - The sign bit (MSB of $A$) remains unchanged (is preserved/replicated in place) while all bits shift one position to the right: LSB of $A$ enters MSB of $Q$, and $Q_0$ enters $Q_{-1}$.
  3. Decrement $\text{Count} \leftarrow \text{Count} - 1$.
  4. If $\text{Count} = 0$, terminate (break); otherwise repeat from Step 1.
- When finished, the $2n$-bit signed product resides in $(A, Q)$.

### Worked Example of Booth's Algorithm (-5 x -3)
- **Inputs**: $M = 1011_2$ ($-5$), $Q = 1101_2$ ($-3$), so $-M = 0101_2$ ($+5$).
- **Initial state**: $A = 0000$, $Q = 1101$, $Q_{-1} = 0$, $\text{Count} = 4$.

| Step / Cycle | Operation | $A$ | $Q$ | $Q_{-1}$ | $\text{Count}$ |
| :--- | :--- | :---: | :---: | :---: | :---: |
| Initial | Initialize $A=0, Q_{-1}=0$ | `0000` | `1101` | `0` | 4 |
| Cycle 1 | $(Q_0, Q_{-1}) = 10 \implies A \leftarrow A - M$ ($0000 + 0101$) | `0101` | `1101` | `0` | 4 |
| | Arithmetic Right Shift $(A, Q, Q_{-1})$ | `0010` | `1110` | `1` | 3 |
| Cycle 2 | $(Q_0, Q_{-1}) = 01 \implies A \leftarrow A + M$ ($0010 + 1011$) | `1101` | `1110` | `1` | 3 |
| | Arithmetic Right Shift $(A, Q, Q_{-1})$ | `1110` | `1111` | `0` | 2 |
| Cycle 3 | $(Q_0, Q_{-1}) = 10 \implies A \leftarrow A - M$ ($1110 + 0101$) | `0011` | `1111` | `0` | 2 |
| | Arithmetic Right Shift $(A, Q, Q_{-1})$ | `0001` | `1111` | `1` | 1 |
| Cycle 4 | $(Q_0, Q_{-1}) = 11 \implies$ No change to $A$ | `0001` | `1111` | `1` | 1 |
| | Arithmetic Right Shift $(A, Q, Q_{-1})$ | `0000` | `1111` | `1` | 0 |

- Since $\text{Count} = 0$, the loop terminates.
- **Final product** in $(A, Q)$: `0000 1111`$_2 = +15_{10}$, matching $(-5) \times (-3) = +15$.

## Exam / Important Points
- **Array multiplier questions**: 3-bit $\times$ 3-bit array multipliers commonly appear on exams (4-bit $\times$ 4-bit is slightly tedious to draw cleanly under time pressure, though straightforward if you keep the wiring tidy).
- **Key array multiplier wiring rules to memorize**:
  - Rightmost $C_{\text{in}}$ in every row is grounded (`0`).
  - All $B$ inputs in the top row are grounded (`0`).
  - Leftmost $C_{\text{out}}$ of an upper row connects to the $B$ input of the leftmost cell in the row immediately below.
- **Booth's algorithm exam format**: You will typically be given $M$ and $Q$ and asked to trace every step of Booth's algorithm to compute the final product.
- **Crucial warning on showing steps**: Do not fake or scribble random intermediate steps just to jump to the known decimal product. If intermediate steps are skipped or fabricated to force the final answer, **zero marks** are awarded. Partial credit is only given when the algorithm steps are genuinely carried out (e.g., if a minor binary addition/subtraction error occurs along the way).

## Announcements & Logistics
None mentioned.

## Open Questions / Unclear Parts
- **00:00-00:33**: Informal classroom conversation before the lecture begins.
- **16:50**: The teacher refers to an additional practice problem shown on the slide for the unsigned multiplier, whose specific operand values are not read aloud.
- **30:55-31:04**: In Cycle 4 of the Booth's algorithm trace, the teacher verbally says "1 1 means no change" twice while explaining the final step before the Arithmetic Right Shift; the state transition itself follows standard Booth's rules with $(Q_0, Q_{-1}) = (1, 1)$ once, yielding $(A, Q) = 0000\,1111_2$.
