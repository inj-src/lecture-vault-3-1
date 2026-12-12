---
course: "CSE 3107: Computer Architecture (CA)"
class: "CA - 6"
duration: "31:03"
---
# CA - 6: 4-Bit Computer Roadmap and ALU Design (Adders, Unified Adder-Subtractor, and Carry Look-Ahead)

## Overview
Subject check: CA (confidence: high; covers 4-bit CPU/ALU roadmap, parallel adders, two's-complement subtraction, unified 4-bit adder-subtractor, and carry look-ahead tradeoffs)

Continuity: Recaps earlier coverage through digital electronics (BJT/MOS gates), FPGA, and HDL/Verilog programming, and launches a roughly 10-to-11 lecture sequence to design a complete 4-bit computer from scratch starting with the ALU; no specific topic was named for the next class.

This lecture marks the transition from basic logic/HDL building blocks to designing a full 4-bit computer under the Von Neumann architecture (CPU with ALU and Control Unit, Memory, and I/O). Focusing on the first part of a two-week ALU design unit, it lists the 12 core arithmetic, logic, and shift operations and builds the arithmetic hardware step by step: from 1-bit half/full adders and a 4-bit ripple-carry parallel adder, to a 4-bit unified adder-subtractor using XOR-controlled two's complement, and finally the speed-versus-complexity tradeoff of carry look-ahead (CLA) adders.

## Topic Map
- Course Roadmap: Designing a 4-Bit Computer from Scratch
  - Progression from Gates/MOS/FPGA/HDL to CPU, Memory, and I/O
  - Von Neumann Blocks and 4-Bit Word Definition
  - 12-Operation ALU Specification (Arithmetic, Logic, Shift)
- Binary Addition Hardware
  - Half Adder and 1-Bit Full Adder ($S, C_{\text{out}}$ Equations)
  - 4-Bit Parallel (Ripple-Carry) Adder and Modular Scaling (e.g., 32-Bit)
  - Propagation Delay Limitation
- Binary Subtraction and Unified Adder-Subtractor
  - Half Subtractor and Full Subtractor ($D$ Matches $S$; Borrow Differs)
  - Subtraction via Two's Complement ($A - B = A + \bar{B} + 1$)
  - Unified 4-Bit Adder-Subtractor with Mode Select Line $M$ and XOR Gates
- Carry Look-Ahead (CLA) Logic
  - Generate ($G_n$) and Propagate ($P_n$) Terms
  - Tradeoff: Lower Time/Delay vs. Exponential Circuit Complexity

## Detailed Notes

### 1. Course Roadmap: Designing a 4-Bit Computer from Scratch
- **Where We Are:** Previous topics covered how logic gates are built with BJTs and MOS technology, FPGAs, and HDL (Verilog) programming. The next 10 to 11 lectures will use those building blocks to construct a complete **4-bit computer** from scratch.
- **4-Bit Meaning:** A 4-bit computer processes 4-bit data words per instruction/clock cycle and communicates 4 bits at a time across its registers and datapath. Scaling to 32 bits follows the exact same architecture, only widening the datapath and instruction size.
- **Von Neumann Structure:**
  - **CPU:** **ALU** (Arithmetic Logic Unit) + **Control Unit** (ALU design will take roughly two weeks, starting today).
  - **Memory**
  - **I/O Unit:** Deferred to the end of the sequence, as students are concurrently taking an interfacing course.
- **12 Core ALU Operations:**
  - **Arithmetic (4 operations combined into 3 circuits):** Addition, Subtraction (combined with addition in one circuit), Multiplication, Division.
  - **Logic (6 operations):** NOT, AND, OR, XOR, NAND, NOR.
  - **Shift (3 operations):** Logical Left Shift, Logical Right Shift, Arithmetic Right Shift.
  - *(Combining addition and subtraction into one unit brings 13 operations down to 12 distinct ALU operations.)*

### 2. Binary Addition Hardware
- **Half Adder (Recap):** Adds 2 input bits $X, Y$ and produces 2 outputs: Sum ($S$) and Carry ($C$):
  - $0 + 0 \rightarrow S = 0, C = 0$
  - $0 + 1 \rightarrow S = 1, C = 0$
  - $1 + 1 \rightarrow S = 0, C = 1$
  - Cannot accept a carry-in from a less significant bit, so it is insufficient for multi-bit cascading.
- **1-Bit Full Adder:**
  Takes 3 inputs ($X, Y, C_{\text{in}}$) and produces 2 outputs ($S, C_{\text{out}}$). Simplifying the truth table via K-map yields:
  $$S = X \oplus Y \oplus C_{\text{in}}$$
  $$C_{\text{out}} = XY + C_{\text{in}}(X \oplus Y)$$
- **4-Bit Parallel (Ripple-Carry) Adder:**
  - Cascade 4 copies of the 1-bit full adder block for operands $A = A_3A_2A_1A_0$ and $B = B_3B_2B_1B_0$.
  - Initial carry-in $C_{\text{in},0}$ enters the LSB stage ($A_0, B_0$).
  - Each stage's $C_{\text{out},i}$ connects to the next stage's $C_{\text{in},i+1}$, up to the MSB stage ($A_3, B_3$) producing the final $C_{\text{out}}$ and sum bits $S_3S_2S_1S_0$.
  - **Modular Scaling:** Wrapping the 4-bit (or 8-bit) adder into a reusable block allows larger adders (e.g., chaining four 8-bit or eight 4-bit blocks to build a 32-bit adder).
- **Propagation Delay Limitation:**
  - Although structurally the simplest circuit, carries must **ripple** sequentially from LSB to MSB.
  - Bit $i$ cannot produce its final sum and carry until the carry from bit $i-1$ arrives, so a 4-bit ripple-carry adder requires 4 sequential stage delays before the MSB output stabilizes.

### 3. Binary Subtraction and Unified Adder-Subtractor
- **Half and Full Subtractors:**
  - **Half Subtractor:** Difference $D = A \oplus B$, Borrow $B_{\text{out}} = \bar{A}B$.
  - **Full Subtractor:** Takes $A, B, B_{\text{in}}$ and gives:
    $$D = A \oplus B \oplus B_{\text{in}}$$
    The difference logic $D$ is identical to the full adder's sum logic $S$, while the borrow-out logic differs from carry-out.
  - Building a separate 4-bit parallel subtractor duplicates hardware unnecessarily.
- **Two's-Complement Arithmetic Insight:**
  All basic arithmetic can be built around addition: subtraction is addition of a negated operand, multiplication is repeated addition, and division combines multiplication/shifts with subtraction.
  $$A - B = A + (-B) = A + (\text{two's complement of } B) = A + \bar{B} + 1$$
  where $\bar{B}$ is the one's complement (bitwise inversion of $B$) and $+1$ is injected through the LSB carry-in $C_{\text{in},0} = 1$.
  - Passing every $B_i$ through a NOT gate and setting $C_{\text{in},0} = 1$ converts a 4-bit adder directly into a dedicated 4-bit subtractor.
- **Unified 4-Bit Adder-Subtractor Circuit:**
  Instead of fixed NOT gates, place a 2-input **XOR gate** on each $B_i$ input, controlled by a shared mode-select line $M$ that also drives $C_{\text{in},0}$:
  - Input to bit $i$ of the adder becomes $B_i' = M \oplus B_i$, and $C_{\text{in},0} = M$.
  - **XOR Control Truth Table:**
    | Mode $M$ | Input $B_i$ | $M \oplus B_i$ | Effect on $B_i$ |
    |---|---|---|---|
    | $0$ | $0$ | $0$ | Unchanged ($B_i$) |
    | $0$ | $1$ | $1$ | Unchanged ($B_i$) |
    | $1$ | $0$ | $1$ | Inverted ($\bar{B}_i$) |
    | $1$ | $1$ | $0$ | Inverted ($\bar{B}_i$) |
  - **Operating Modes:**
    - **$M = 0$ (Addition):** $B_i' = B_i$ and $C_{\text{in},0} = 0$, so the circuit computes $A + B$.
    - **$M = 1$ (Subtraction):** $B_i' = \bar{B}_i$ and $C_{\text{in},0} = 1$, so the circuit computes $A + \bar{B} + 1 = A - B$.
  - This single circuit executes both addition and subtraction, cutting hardware complexity roughly in half.

### 4. Carry Look-Ahead (CLA) Logic
- **Motivation:** Eliminate the ripple-carry propagation delay where stage $n$ waits for stage $n-1$'s carry.
- **Mechanism:**
  Express the carry logic directly in terms of inputs using **carry generate** ($G_n$) and **carry propagate** ($P_n$) signals:
  $$G_n = A_n B_n, \qquad P_n = A_n \oplus B_n$$
  $$C_{\text{out},n} = G_n + P_n C_{\text{in},n}$$
  By expanding $C_{\text{in},n}$ recursively down to $C_{\text{in},0}$ in a dedicated combinational look-ahead circuit, each bit position receives its carry directly in parallel rather than waiting sequentially.
- **Limitation / Tradeoff:**
  - **Advantage:** Significantly reduces propagation delay / buffering time.
  - **Disadvantage:** **Hardware (circuit) complexity grows exponentially** as the bit width increases (moving from 1-bit to 2-bit, 4-bit, or 16-bit requires rapidly expanding multi-input gate trees).

## Exam / Important Points
- **Variable-width adder/subtractor questions:** Exam problems may ask for a 3-bit, 5-bit, or 7-bit parallel adder or unified adder-subtractor instead of 4-bit; the cascading pattern is identical.
- **Ripple-carry vs. CLA tradeoff (frequent exam question):**
  - Ripple-carry parallel adder: simplest circuit complexity, but suffers from sequential carry propagation delay.
  - Carry Look-Ahead (CLA) adder: minimizes time/propagation delay, **but** its limitation is that **circuit complexity grows exponentially** with bit width.
- **Why XOR gates are used in the unified adder-subtractor:** $0 \oplus B_i = B_i$ (passes $B$ unchanged for addition when $M=0, C_{\text{in},0}=0$) and $1 \oplus B_i = \bar{B}_i$ (inverts $B$ for two's-complement subtraction when $M=1, C_{\text{in},0}=1$).

## Announcements & Logistics
None mentioned.

## Open Questions / Unclear Parts
- **19:20--19:55:** Brief classroom background noise/side conversation while the teacher set up the board for the 4-bit unified adder-subtractor derivation; all technical points after resumption were clear.
