---
course: "CSE 3107: Computer Architecture (CA)"
class: "CA - 4"
duration: "53:02"
---
# CA - 4: Combinational Circuit Design in Verilog HDL

## Overview
Subject check: CA (confidence: high; covers Verilog HDL programming for combinational circuits, testbenches, decoders, priority encoders, multiplexers, and demultiplexers, directly following FPGA).

Continuity: At the start of the lecture, the teacher asked whether the previous class ended with FPGA and recapped the VLSI design lifecycle, combinational module structure, testbenches, compilation, and VCD/GTKWave; for practice, the teacher assigned five combinational circuits (3:8 decoder, 2:4 decoder, 4:2 priority encoder, 4:1 MUX, and 1:4 DEMUX) to implement using `assign`, `if-else`, and `case`.

This lecture introduces Hardware Description Language (HDL) programming in Verilog, starting with combinational circuits. It explains how to design combinational logic from truth tables, write synthesizable modules and testbenches, use bit-vectors and Verilog operators, and implement standard building blocks (decoders, priority encoders, multiplexers, and demultiplexers) using dataflow (`assign`) and behavioral (`always`, `if-else`, `case`) constructs.

## Topic Map
- Digital Circuit Categories
  - Combinational vs. Sequential Circuits (SR flip-flop recall)
- Combinational Circuit Design Workflow
  - VLSI Design Flow Recap (system definition, architecture, logic/circuit design)
  - Truth Table, Simplification, and Hardware Cost
  - Verilog Module Structure (`.v` extension, `module`/`endmodule`, ports, `assign`)
- Testbench, Compilation, and Simulation
  - `` `timescale 1ns/1ps ``
  - `reg` inputs, `wire` outputs, UUT instantiation
  - `initial begin ... end`, `#` delays, `$monitor`
  - Compilation and simulation (`iverilog`, `vvp`, `.vcd` for GTKWave)
- Operators and Bit-Vectors
  - Arithmetic, bitwise, logical, shift, relational, and equality operators
  - Operator precedence and 4-bit vector arrays (`[3:0]`)
- 2:4 Decoder Implementation Styles
  - Dataflow (`assign` with `E`, `A[1:0]`, `Y[3:0]`)
  - Behavioral: `always @(*)` block, blocking (`=`) vs. non-blocking (`<=`) assignments
  - `if-else` implementation
  - `case` implementation with concatenation (`{E, A}`)
- Encoders and Priority Encoders
  - Standard 4:2 Encoder vs. 4:2 Priority Encoder
  - Truth table, priority order, and Boolean equations
- Multiplexers and Demultiplexers
  - 4:1 Multiplexer (logic, switching analogy, telephone exchange PSTN example)
  - 1:4 Demultiplexer (opposite data distribution)
- Practice Exercises

## Detailed Notes

### 1. Combinational vs. Sequential Circuits
Before writing HDL programs, digital circuits are divided into two categories:
- **Combinational Circuit**: A digital circuit whose output level depends solely on the **current input levels**. Whenever the current inputs match a condition, the output fires directly from those inputs.
- **Sequential Circuit**: A digital circuit whose output depends on **both** the **previous state** (stored previous output logic) and the **current inputs**.
  - *Recap from Digital Electronics*: In an **SR Flip-Flop**, input combinations include set, reset, and a "no change" state where the output holds its previous value.
- This lecture focuses first on **combinational circuits**; sequential circuits will follow later.

### 2. Combinational Design Workflow and Basic Verilog Module
Recapping the VLSI design lifecycle from the previous class:
1. Fix system goals / system definition (decide the number of input lines and output lines).
2. Architecture design.
3. Circuit and logic design (and functional verification).

#### From Problem Statement to Simplified Equation
- Exam problems may present a circuit in three ways:
  1. **Direct truth table**: Inputs and expected outputs are given explicitly.
  2. **Named circuit**: A standard circuit is named; you may implement its logic directly without drawing a truth table.
  3. **Descriptive scenario**: A real-world behavior is described in words; you must identify inputs/outputs, build the truth table (setting unspecified cases to don't-care or `0` as instructed), and derive the logic equation.
- **Why simplify logic?**
  - Consider a 3-input (`D, X, A`), 1-output (`L`) combinational example (`comb1`) that has `L = 1` in 5 minterms.
  - Implementing 5 unsimplified 3-input minterms directly requires 4 OR gates, 5 three-input AND gates, and several NOT gates.
  - Simplifying the Boolean expression (e.g., down to 2 terms) reduces gate count, which reduces transistor count and minimizes chip area usage.

#### Verilog Module Syntax
- Verilog source files must use the `.v` extension (analogous to `.c` for C, `.cpp` for C++, `.java` for Java).
- Basic structure:
  - Begins with `module <module_name>(...);` and ends with `endmodule`.
  - Input and output ports are declared individually (each terminated with `;`; unlike C `int a, b, c;`, the teacher's example declares each port on its own line, and missing semicolons cause syntax errors).
  - In the `D, X, A` -> `L` example, the logic equation is implemented continuously with `assign`:
    - Bitwise/logical operators in the expression: `~` (NOT), `&` (AND), `|` (OR).
    - Example pattern: `assign L = (~D & ~X & A) | ... ;` (using `=` for continuous assignment, distinct from equality comparison `==`).

### 3. Testbenches, Compilation, and Simulation
While the `module` alone is sufficient to synthesize the actual hardware logic on a chip, a separate **testbench** Verilog file is written to verify logical correctness before fabrication.

#### Testbench Anatomy (`comb1_tb`)
- **Naming convention**: `<module_name>_tb` (a helpful rule of thumb, though any valid identifier works).
- **Timescale**: `` `timescale 1ns/1ps ``
  - `1ns` (time unit): Simulation timeline and delays are displayed/specified in nanoseconds.
  - `1ps` (time precision): Internal calculations evaluate at picosecond resolution.
- **Signal declarations**:
  - Inputs to the circuit under test are declared as `reg` (`D, X, A`) because the testbench stores input stimulus values like memory. (The teacher noted this role reverses in sequential circuits, which will be covered later.)
  - Outputs from the circuit under test are declared as `wire` (`L`).
- **Instantiation**: Instantiate the design module (e.g., `cmb1 uut(...)`) and map testbench signals to the module's ports (e.g., `.D(D)`).
- **Stimulus (`initial begin ... end`)**:
  - Assign initial values (`D = 0; X = 0; A = 0;`), triggering `$monitor` for the initial state.
  - Wait `#20;` (20 ns), then update signals (e.g., `A = 1; #20; ... D = 1; ... A = 0; #20;`).
  - Each `#20` holds the current input combination for 20 ns while `$monitor` prints updated values whenever signals change.
  - For 3 inputs, $2^3 = 8$ combinations exist; testing all combinations is ideal, though the worked example stepped through selected transitions.

#### Compiling and Running Simulation
- Compile with Icarus Verilog: `iverilog -o out.vvp <design.v> <testbench.v>`
  - *(Note: In the audio, the teacher verbally said `out.vpp` / `vpp` and stated that omitting `-o` automatically creates a default file of that name; in standard Icarus Verilog, the runtime tool/extension is `vvp` and the default output filename without `-o` is `a.out`.)*
- Execute the compiled simulation file using `vvp out.vvp` to print monitored outputs to the console.
- To inspect waveforms visually in **GTKWave**, dump the simulation data into a **`.vcd`** (Value Change Dump) file.

### 4. Operators, Precedence, and Bit-Vectors (Arrays)
- Verilog supports C-style operators: arithmetic, bitwise, logical, shift, relational, and equality operators, following standard operator precedence rules.
- **Bit-Vectors**:
  - Ports have no separate `int` or `float` types; signals are binary bits by default.
  - A multi-bit vector (referred to as an array by the teacher) is declared using bit bounds: e.g., `input [3:0] A, B, C, D;` defines four 4-bit binary inputs indexed from `0` (LSB) to `3` (MSB).
- **Multi-operator demonstration**:
  - The teacher showed an example with four 4-bit inputs (`A, B, C, D`) and multiple output vectors computing arithmetic, shift, relational, and equality expressions via `assign`, confirming with a testbench that all standard operators function inside Verilog.

### 5. 2:4 Decoder (Three Implementation Styles)
A **2:4 Decoder** converts a 2-bit binary input into one of four active-high output lines when enabled.
- **Ports**:
  - `input [1:0] A;` (2-bit input `A1, A0`; using a vector is preferable to separate bits because binary inputs arrive together)
  - `input E;` (Enable pin: acts like power/VDD activation; when `E = 0`, all outputs remain `0`)
  - `output [3:0] Y;` (4-bit output `Y3, Y2, Y1, Y0`)
- **Truth Table Behavior**:
  - `E = 0`: `Y = 4'b0000` (regardless of `A`)
  - `E = 1, A = 2'b00`: `Y0 = 1` (`Y = 4'b0001`)
  - `E = 1, A = 2'b01`: `Y1 = 1` (`Y = 4'b0010`)
  - `E = 1, A = 2'b10`: `Y2 = 1` (`Y = 4'b0100`)
  - `E = 1, A = 2'b11`: `Y3 = 1` (`Y = 4'b1000`)

#### Style 1: Dataflow (`assign`)
Using Boolean equations derived from the truth table:
- $Y_0 = E \cdot \overline{A_1} \cdot \overline{A_0}$
- $Y_1 = E \cdot \overline{A_1} \cdot A_0$
- $Y_2 = E \cdot A_1 \cdot \overline{A_0}$
- $Y_3 = E \cdot A_1 \cdot A_0$

Each bit (`Y[0]` through `Y[3]`) is assigned continuously with `assign`.

#### Procedural Blocks: `always @(...)` and Assignment Types
Before writing `if-else` or `case` decoders, the teacher introduced the `always` block:
- **`always @(sensitivity_list) begin ... end`**:
  - Re-executes whenever signals in the sensitivity list trigger (e.g., `posedge clk`, `negedge clk`, level triggers, or enable/reset signals).
  - For combinational logic where output should react to *any* input change without waiting for a specific edge, use **`always @(*)`** (wildcard sensitivity list).
- **Blocking (`=`) vs. Non-Blocking (`<=`) Assignments**:
  - **Blocking (`=`)**: Executes sequentially top-to-bottom; line 1 must finish before line 2 executes. Used in combinational `always` blocks.
  - **Non-blocking (`<=`)**: Does not block subsequent lines from evaluating/updating in parallel. Essential in sequential circuits where next states depend on previous states and update on a clock edge (covered in later classes).

#### Style 2: Behavioral (`if-else` inside `always @(*)`)
- Checks enable first, then input `A`:
  - `if (E == 1'b0)` -> `Y = 4'b0000;`
  - `else if (A == 2'b00)` -> `Y = 4'b0001;`
  - `else if (A == 2'b01)` -> `Y = 4'b0010;`
  - `else if (A == 2'b10)` -> `Y = 4'b0100;`
  - `else` -> `Y = 4'b1000;` (covers `A == 2'b11`)
- Notice there are only 5 valid output patterns across the entire circuit. The testbench remains unchanged.

#### Style 3: Behavioral (`case` inside `always @(*)`)
- `case` matches discrete integer/binary states (not fractional/floating values).
- Use **concatenation** `{E, A}` to combine 1-bit `E` (MSB) and 2-bit `A` (`A1, A0`) into a 3-bit selector:
  - `3'b100`: `Y = 4'b0001;`
  - `3'b101`: `Y = 4'b0010;`
  - `3'b110`: `Y = 4'b0100;`
  - `3'b111`: `Y = 4'b1000;`
  - `default`: `Y = 4'b0000;` (handles all `E = 0` combinations)
- Signal order inside `{...}` can be arranged in any order (e.g., `{A, E}`) as long as the case bit patterns match that order.

### 6. Encoders and Priority Encoders
- **4:2 Encoder**:
  - 4 inputs (`Y[3:0]`), 2 outputs (`A[1:0]`). Assumes only one input is `1` at a time and outputs its 2-bit binary index.
- **4:2 Priority Encoder**:
  - Resolves ambiguity when multiple inputs are `1` simultaneously (e.g., both `Y3` and `Y0` are high).
  - Priority direction is a design decision (highest-index priority `Y3 > Y2 > Y1 > Y0` vs. lowest-index priority). Using **highest-index (bottom-to-top) priority**:

| $Y_3$ | $Y_2$ | $Y_1$ | $Y_0$ | $A_1$ | $A_0$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | 0 | 0 | 0 / 1 | 0 | 0 |
| 0 | 0 | 1 | X | 0 | 1 |
| 0 | 1 | X | X | 1 | 0 |
| 1 | X | X | X | 1 | 1 |

- **Boolean Equations**:
  - $A_1 = \overline{Y_3} \cdot Y_2 + Y_3$ (simplifies to $Y_2 + Y_3$)
  - $A_0 = \overline{Y_3} \cdot \overline{Y_2} \cdot Y_1 + Y_3$ (simplifies to $\overline{Y_2} \cdot Y_1 + Y_3$)
  - *(Note: When reading $A_0$ aloud, the teacher verbally said `or Y2` at the end instead of `or Y3`; from the truth table constructed on the board, the second high term corresponds to $Y_3 = 1$.)*

### 7. Multiplexers and Demultiplexers
#### 4:1 Multiplexer (MUX)
- A $2^n : 1$ multiplexer has $n$ select lines, $2^n$ data inputs, and 1 output.
- For **4:1 MUX**:
  - Select lines: $S_1, S_0$ (`S[1:0]`)
  - Data inputs: $I_0, I_1, I_2, I_3$ (`I[3:0]`)
  - Output: $Y$
- Acts like a programmable virtual switch: connects only the selected input line to $Y$ (`00` -> $I_0$, `01` -> $I_1$, `10` -> $I_2$, `11` -> $I_3$).
- **Logic Equation**:
  $$Y = (\overline{S_1} \cdot \overline{S_0} \cdot I_0) + (\overline{S_1} \cdot S_0 \cdot I_1) + (S_1 \cdot \overline{S_0} \cdot I_2) + (S_1 \cdot S_0 \cdot I_3)$$
- **Teacher's Analogies & Applications**:
  - *Room/Gate analogy*: Four people waiting in four separate rooms; select lines open the gate for exactly one person at a time.
  - *PSTN / Landline Telephone Switching*: When dialing a landline (2-digit area code + 6-digit subscriber number, where the first 2 digits indicate sub-area/exchange and the last 4 digits `0000`–`9999` identify up to 10,000 subscribers), telephone exchange hardware uses switching/multiplexing to establish a dedicated physical/virtual path between caller and receiver within 1–2 seconds. (This dedicated line routing is also how exchanges can tap/record calls; mobile systems use wireless radio channels instead of physical wires.)

#### 1:4 Demultiplexer (DEMUX)
- Exact reverse of a 4:1 MUX: 1 data input, 2 select lines, and 4 output lines. The select lines route the single input to one chosen output line.

## Exam / Important Points
- **Follow the requested coding style strictly**: If an exam question specifies implementing a circuit using `case` or `if-else` (e.g., "implement a priority encoder using `case`"), implementing it with `assign` or the wrong control construct will result in zero or partial marks.
- **Syntax details**:
  - Use `.v` for Verilog files.
  - End every statement and port declaration with a semicolon `;` to avoid syntax errors.
  - Distinguish `=` (assignment / blocking assignment) from `==` (equality comparison).
- **Simplification matters**: Always simplify Boolean equations before hardware implementation when deriving from a truth table, to minimize gates, transistors, and chip area.
- **Testbench vs. Module**: Remember that module inputs become `reg` and module outputs become `wire` inside a combinational testbench.
- **Practice Exercises** (to implement each in **three ways**: `assign`, `if-else`, and `case`):
  1. 3:8 Decoder
  2. 2:4 Decoder
  3. 4:2 Priority Encoder
  4. 4:1 Multiplexer
  5. 1:4 Demultiplexer

## Announcements & Logistics
- Practice exercises assigned (3:8 decoder, 2:4 decoder, 4:2 priority encoder, 4:1 MUX, 1:4 DEMUX, each using `assign`, `if-else`, and `case`).
- At the start of class (~05:35–06:15), the teacher briefly discussed a scheduling/correction adjustment involving another instructor who could not attend that day; no class tests or submission deadlines were announced.

## Open Questions / Unclear Parts
- **05:35–06:15**: Discussion between the teacher and class representative regarding another instructor's class/correction schedule was partly muffled and unclear.
- **07:30–08:30**: Initial words while starting the lecture ("Hardware... HDL programming") were quiet due to board-writing pauses.
- **25:55–27:50**: Teacher verbally referred to `out.vpp` / `vpp` (clarified as `.vvp` / `vvp` in Detailed Notes).
- **49:00**: Teacher verbally said `or Y2` instead of `or Y3` while reading $A_0$ for the 4:2 priority encoder (clarified in Detailed Notes).
