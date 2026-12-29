---
course: "CSE 3107: Computer Architecture (CA)"
class: "CA - 8"
duration: "29:58"
---
# CA - 8: Booth's Multiplication (Type 2) and Booth Multiplier Hardware Circuit

## Overview
Subject check: CA (confidence: high; continues Booth's multiplication from CA - 7 with Type 2 Booth's algorithm and designs the Booth multiplier circuit using B-cells and C-cells, before division in the ALU unit)

Continuity: Directly follows CA - 7 (which covered Booth's algorithm Type 1 with a 4-bit trace); this lecture covers Booth's multiplication Type 2 and the hardware circuit implementation of Booth's multiplier (B-block and C-block), and notes that the divider circuit remains to finish the ALU unit in the next class.

This lecture first presents an alternative formulation of Booth's multiplication ("Type 2"), in which the multiplicand is sign-extended and shifted left at each step while the product register stays stationary. It then motivates and derives the combinational hardware circuit for Booth's multiplier by designing a controllable adder/subtractor/pass-through cell (the B-block) and a control cell (the C-block), and cascading them into a 2x2 (and general n x n) array multiplier.

## Topic Map
- Booth's Multiplication (Type 2)
  - Setup: multiplicand $Y$ (sign-extended), multiplier $X$ with $x_{-1}=0$, 8-bit product $P=0$
  - Step-by-step rules (`00`/`11` no-op, `01` add, `10` subtract; left-shift $Y$)
  - Worked 4-bit example: $Y = 1011$ ($-5$) $\times$ $X = 1101$ ($-3$) $= +15$
- Hardware Motivation for Booth's Multiplier
  - Why unsigned multipliers only need adders, while signed Booth multipliers need add, subtract, and no-op
- B-Block (Controlled Adder/Subtractor/Pass-Through Cell)
  - Inputs ($A, B, C_{in}, H, D$) and outputs ($Z, C_{out}$, propagated $H, D$)
  - Operating modes defined by $(H, D)$
  - Boolean equations for $Z$ and $C_{out}$
- C-Block (Control Logic Cell)
  - Truth table mapping $(x_i, x_{i-1})$ to operation and $(H, D)$
  - Boolean equations for $H$ and $D$
- Array Architecture & Scaling
  - 2x2 Booth multiplier layout (2 rows $\times$ 4 columns of B-blocks, 2 C-blocks)
  - Extending to 3x3 (3 rows $\times$ 6 columns) and 4x4 (4 rows $\times$ 8 columns)
  - Lab workflow (design one B-block, test, and cascade)

## Detailed Notes

### 1. Booth's Multiplication (Type 2)
In the previous class, Type 1 shifted the product/accumulator right; Type 2 achieves the same result with a hardware-friendly variation where the product $P$ is stationary and the multiplicand $Y$ shifts left.

- **Setup (for 4-bit inputs):**
  - $Y$ = multiplicand (4-bit signed two's complement), sign-extended to 8 bits by replicating its sign bit (MSB).
  - $X$ = multiplier (4-bit signed two's complement), with an extra bit $x_{-1} = 0$ appended to the right.
  - $P$ = 8-bit product register, initialized to `0000 0000` (not initialized with $X$ or multiplied by 0/1; $P$ starts at zero).
- **Algorithm (repeat $n$ times for $n$-bit numbers, scanning $(x_i, x_{i-1})$ from right to left):**
  1. Inspect the bit pair $(x_i, x_{i-1})$:
     - `00` or `11`: No arithmetic change to $P$.
     - `01`: $P = P + Y$ (using the current shifted $Y$).
     - `10`: $P = P - Y$ (using the current shifted $Y$).
  2. Shift $Y$ left by 1 bit (`Shift Y to left`), filling the rightmost empty position with `0` and discarding any bit shifted past the 8-bit boundary on the left.
  3. Advance to the next pair $(x_{i+1}, x_i)$ to the left.

#### Worked Example: $Y = 1011$ ($-5$) $\times$ $X = 1101$ ($-3$)
- **Initial state:**
  - $P = 0000\,0000$
  - $Y = 1111\,1011$ (sign-extended with `1`)
  - $X$ with $x_{-1}$: `11010`
- **Step 1:** Pair $(x_0, x_{-1}) = 10$
  - `10` $\implies P = P - Y = 0000\,0000 - 1111\,1011 = 0000\,0101$ ($+5$).
  - Shift $Y$ left by 1 bit: $1111\,1011 \to 1111\,0110$.
- **Step 2:** Pair $(x_1, x_0) = 01$ (using updated $Y = 1111\,0110$)
  - `01` $\implies P = P + Y = 0000\,0101 + 1111\,0110 = 1111\,1011$ ($-5$).
  - Shift $Y$ left by 1 bit: $1111\,0110 \to 1110\,1100$ (leftmost overflow bit drops off; `0` enters on the right).
- **Step 3:** Pair $(x_2, x_1) = 10$ (using updated $Y = 1110\,1100$)
  - `10` $\implies P = P - Y = 1111\,1011 - 1110\,1100 = 0000\,1111$ ($+15$).
  - Shift $Y$ left by 1 bit: $1110\,1100 \to 1101\,1000$.
- **Step 4:** Pair $(x_3, x_2) = 11$
  - `11` $\implies$ No addition or subtraction ($P$ stays $0000\,1111$); shift $Y$ left by 1 bit $\to 1011\,0000$.
- **Result:** $P = 0000\,1111 = +15$, matching $(-3) \times (-5) = +15$. (Note: the teacher traces the arithmetic and verifies the final $+15$ on the board; the intermediate binary values of $P$ shown above reflect the exact arithmetic described at each step.)

### 2. Why Booth's Multiplier Needs a Combined Adder/Subtractor Cell
- In standard unsigned multiplication (e.g., $5 \times 3$, adding $5$ three times), multiplication is purely repeated addition, so an array of adders is enough.
- In signed multiplication using Booth's algorithm, each step requires either addition, subtraction, or no operation depending on $(x_i, x_{i-1})$.
- Therefore, the basic multiplier cell must be able to switch dynamically between no-operation (pass-through), addition, and subtraction.

### 3. Design of the B-Block (Controlled Adder/Subtractor/Pass-Through Unit)
Each unit cell in the multiplier array is called a **B-block**.

- **Signals:**
  - Data inputs: $A$, $B$, and $C_{in}$ (previous carry/borrow in).
  - Control inputs: $H$ and $D$ (received from the row's C-block and propagated horizontally to the next B-block).
  - Outputs: $Z$ (result bit: Sum during add, Difference during subtract, or $A$ unchanged during no-op) and $C_{out}$ (Carry out during add, or Borrow out during subtract), plus pass-through copies of $H$ and $D$.
- **Control modes of $(H, D)$:**
  - $H = 0, D = 0$: No operation ($Z = A$).
  - $H = 0, D = 1$: No operation ($Z = A$).
  - $H = 1, D = 0$: Adder ($Z = \text{Sum}$, $C_{out} = \text{Carry out}$).
  - $H = 1, D = 1$: Subtractor ($Z = \text{Difference}$, $C_{out} = \text{Borrow out}$).
- **Boolean Equations:**
  - **Result output $Z$:** Compared to a standard full adder/subtractor ($S = A \oplus B \oplus C_{in}$), $A$ remains independent while $B$ and $C_{in}$ are gated with $H$:
    $$Z = A \oplus (B \cdot H) \oplus (C_{in} \cdot H)$$
    When $H = 0$, both $(B \cdot H)$ and $(C_{in} \cdot H)$ become $0$, so $Z = A$. When $H = 1$, $Z = A \oplus B \oplus C_{in}$.
  - **Carry/Borrow output $C_{out}$:**
    $$C_{out} = (A \oplus D)(B + C_{in}) + B \cdot C_{in}$$
    - When $D = 0$ (addition): $A \oplus 0 = A$, giving the full-adder carry $A(B + C_{in}) + BC_{in}$.
    - When $D = 1$ (subtraction): $A \oplus 1 = \overline{A}$, giving the full-subtractor borrow $\overline{A}(B + C_{in}) + BC_{in}$.

### 4. Design of the C-Block (Control Logic Cell)
The **C-block** takes a multiplier bit pair $(x_i, x_{i-1})$ and produces the control signals $H$ and $D$ for that row of B-blocks.

| $x_i$ | $x_{i-1}$ | Operation | $H$ | $D$ |
| :---: | :---: | :--- | :---: | :---: |
| 0 | 0 | No operation | 0 | $X$ (don't care) |
| 0 | 1 | Add | 1 | 0 |
| 1 | 0 | Subtract | 1 | 1 |
| 1 | 1 | No operation | 0 | $X$ (don't care) |

- **Derived Logic Equations:**
  - $H$ is high (`1`) for `(0, 1)` and `(1, 0)`:
    $$H = x_i \oplus x_{i-1}$$
  - $D$ is high (`1`) only for `(1, 0)` (ignoring don't-care rows):
    $$D = x_i \cdot \overline{x_{i-1}}$$

### 5. Array Architecture: 2x2 Booth Multiplier and Scaling
To multiply two $n$-bit numbers, the output is $2n$ bits wide, requiring **$n$ rows $\times$ $2n$ columns** of B-blocks and **$n$ C-blocks** (one per row).

- **Dimensions by input size:**
  - **2x2 multiplier:** 2 rows vertically $\times$ 4 columns horizontally (8 B-blocks total, 4-bit output).
  - **3x3 multiplier:** 3 rows vertically $\times$ 6 columns horizontally (18 B-blocks total, 6-bit output).
  - **4x4 multiplier:** 4 rows vertically $\times$ 8 columns horizontally (32 B-blocks total, 8-bit output).
- **Wiring of the 2x2 Booth Multiplier:**
  - **Row 0 (bottom/first bit pair):**
    - C-block #1 receives $x_0$ and ground (`0` for $x_{-1}$), and outputs $H, D$ across all 4 B-blocks in the row.
    - All $A$ inputs in Row 0 are connected to ground (`0`), representing the initial product $P = 0$.
    - $B$ inputs receive sign-extended $Y$: $y_1, y_1, y_1, y_0$.
    - The rightmost B-block has $C_{in}$ grounded (`0`); each $C_{out}$ feeds the $C_{in}$ of the B-block immediately to its left.
  - **Row 1 (second bit pair):**
    - C-block #2 receives $x_1$ and $x_0$, and outputs $H, D$ across the row.
    - $A$ inputs receive the $Z$ outputs from Row 0 (the partial product propagates down).
    - $B$ inputs receive $Y$ shifted left by 1 bit (sign-extended).
  - The $Z$ outputs of the final row give the 4-bit signed product.

```
         Y (sign-extended)         x0   0 (GND)
               |                   |    |
               v                   v    v
GND (0) -> [B-row 0 (4 cells)] <-- [ C-block 0 ]  (H, D shared across row)
               | (Z partial product)
               v                   x1   x0
     Y<<1 -> [B-row 1 (4 cells)] <-- [ C-block 1 ]  (H, D shared across row)
               |
               v
        4-bit Product Z
```

## Exam / Important Points
- **Booth Type 2 vs. Type 1:** If an exam question specifies "Type 2", you must use the Type 2 method (sign-extend $Y$, initialize $P = 0$, left-shift $Y$ each step); otherwise use the normal method.
- **Showing all intermediate steps:** In exam problems like "Calculate multiplication of two numbers using Booth's algorithm when $X = \dots, Y = \dots$", show every step explicitly, not just the final answer.
- **"Design a Booth multiplier circuit unit":** Means design the B-block and C-block: draw the B-block, write the logic equations for $Z$ and $C_{out}$, and write the logic equations (and ideally circuits) for $H$ and $D$ from $(x_i, x_{i-1})$.
- **2x2 vs. 3x3 array questions:**
  - Exams typically ask for a 2x2 Booth multiplier (4-bit output) rather than 4x4 (which requires 8 columns per row). A 3x3 multiplier (3 rows $\times$ 6 columns) may also be asked.
  - A 4-mark question may ask just for the B-block/C-block design and array diagram; higher-mark questions may ask to trace specific inputs (e.g., $X = 11$, $Y = 10$).
- **Common exam mistake when tracing the circuit:** In circuit simulations, outputs appear as lit/unlit LEDs, so some students jump straight from inputs to final output without writing intermediate values. On paper, you cannot draw lights; you must explicitly write `1` (lit) and `0` (unlit) at every intermediate node/state.
- **Lab tip:** Build and verify a single B-block first (similar to the full-subtractor lab), then copy and cascade it to build the 2x2 array.

## Announcements & Logistics
- **Class Test (CT):** Students and the teacher discussed a scheduled CT (the students noted it is tomorrow / Tuesday, though there was banter about whether it would be held or postponed if students did not attend).
- **Syllabus / Pace:** The divider circuit (small topic) remains to complete the ALU unit. The teacher noted that if divider had been covered today, the ALU unit would have finished in the next class, and warned that he will not take extra classes at the end of the semester to finish the syllabus.

## Open Questions / Unclear Parts
- `00:00` to `00:10`: Recording begins mid-sentence as the teacher finishes referring to "Type 1" and introduces "Booth's multiplication Type 2".
- `18:30` to `18:42`: When stating the equation for $D$, the teacher initially misspoke "$x_{not}$" before specifying $x_i$ and $x_{i-1}$ complement ($D = x_i \cdot \overline{x_{i-1}}$), which matches the truth table shown on his slide.
- `19:40` to `24:30`: The teacher points to a 2x2 Booth multiplier schematic on the screen/board; exact bit-line connections for the second row's $B$ inputs and unused carry-out of the MSB cell are inferred from the Type 2 left-shift pattern and standard array structure where not verbally itemized.
