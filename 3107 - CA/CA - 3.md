---
course: "CSE 3107: Computer Architecture (CA)"
class: "CA - 3"
duration: "77:17"
---
# CA - 3: CMOS Logic Design, VLSI Design Flow, FPGA, and Verilog HDL Basics

## Overview
Subject check: CA (confidence: high; recaps BJT vs. FET, then teaches CMOS logic gates, VLSI design flow, IC packaging, FPGA architecture, and Verilog HDL simulation).

Continuity: Teacher recaps last class's coverage of building universal gates and inverters with BJT and introducing MOSFETs (power dissipation, current- vs. voltage-controlled circuits, impedance, and an NMOS inverter with a load resistor). Announces that next class will begin HDL programming in detail (combinational circuits first, then sequential circuits).

This lecture transitions from single-type MOSFET switches to Complementary MOS (CMOS) circuit design, explaining how replacing space-consuming load resistors with P-type MOSFETs enables dense digital logic gates and arbitrary Boolean functions. It then covers the 8-stage VLSI chip design lifecycle, IC packaging styles, FPGA architecture as a programmable hardware alternative, and a complete Verilog HDL example (1-bit comparator design, testbench, `iverilog` compilation, and GTKWave simulation).

## Topic Map
- Recap: BJT vs. FET (MOSFET)
  - Power dissipation, current- vs. voltage-controlled operation, impedance
  - NMOS switch and resistor-load inverter
- CMOS Logic Design
  - Why single-type FET (NMOS vs. PMOS) and load resistors fail at chip scale
  - High-impedance PMOS pull-up replacing the load resistor
  - CMOS Inverter
  - CMOS NOR and NAND gates (series/parallel duality rule)
  - Implementing arbitrary Boolean functions (e.g., $F = \overline{AB + CD}$, and non-complemented outputs via an extra inverter)
- VLSI Design Flow and IC Packaging
  - Motivation: from discrete breadboard circuits to VLSI/ULSI
  - 8-step lifecycle: System Specification, Architectural Design, Functional & Logic Design, Circuit Design, Physical Design, Physical Verification & Signoff, Fabrication, Packaging & Testing
  - Packaging formats: DIP, PGA, BGA
- FPGA (Field-Programmable Gate Array)
  - Comparison with PROM/EPROM and Raspberry Pi deployment analogy
  - Configurable logic blocks (4:1 Multiplexers / LUTs + D flip-flops)
  - Deploying high-level applications (e.g., face recognition model) via HDL to bitstream
- Verilog HDL and Simulation
  - 1-bit comparator design module ($\bar{x}\bar{y} + xy$)
  - Testbench structure (`timescale`, `reg` vs. `wire`, UUT port mapping, `#20` delays, `$monitor`)
  - Simulation workflow: `iverilog`, `vvp`, VCD dump (`$dumpfile`, `$dumpvars`), and `gtkwave`

## Detailed Notes

### 1. Recap: BJT vs. FET (MOSFET)
The teacher recapped the previous lecture's transition from BJT-based logic gates (universal gates and inverters) to Field-Effect Transistors (MOSFETs):
- **Power dissipation**: BJTs dissipate much more power as heat (drawing excessive electricity relative to useful work), which is unsuitable for dense computer chips. FETs have low power dissipation.
- **Control mechanism**:
  - **BJT is current-controlled**: the output depends not only on input voltage, but also requires sufficient input current for electrons to cross the depletion layer.
  - **FET is voltage-controlled**: providing sufficient input voltage alone initiates electron flow.
- **Circuit impedance**: BJTs have low impedance, whereas FETs have high impedance (a property crucial for building CMOS gates without resistors).
- **Resistor-load NMOS inverter**: In the basic NMOS inverter shown last class, the NMOS transistor acts purely as an open/closed switch, while an external resistor acts as the load across which the output voltage drop is measured.

### 2. Motivation for CMOS (Space, Speed, and Impedance)
Two primary factors govern microchip design: **space (silicon area)** and **power dissipation**.
- **NMOS vs. PMOS speed**: If an entire circuit is built using only one FET type, **N-type is faster** than P-type because electrons (N-type majority carriers) move faster than holes (P-type majority carriers). (Note: the teacher briefly slipped verbally and said P-type is faster right after explaining that electrons are faster than holes.) Even a difference between $0.5\text{ ns}$ and $1\text{ ns}$ response time is critical in digital circuits, making N-type preferable for switching speed.
- **The resistor area problem**: A single resistor occupies roughly **300 to 400 times** the physical area (diameter) of a transistor. On a microchip where area is severely limited and the goal is to pack maximum transistors per unit area, placing a resistor in every logic gate is impossible.
- **The CMOS solution**: P-type MOSFETs have **higher impedance** than N-type MOSFETs. By replacing the load resistor with a P-type MOSFET, the circuit still develops the required output voltage drop across the high-impedance PMOS when conducting, while keeping every component transistor-sized. Using both N-type and P-type MOSFETs together yields **CMOS** (Complementary Metal-Oxide-Semiconductor Field-Effect Transistor).

### 3. CMOS Logic Gates and Boolean Function Implementation
- **Schematic convention**: If a transistor has no label, it is N-type by default; P-type transistors are labeled `P` or drawn with a small circle (bubble) at the gate terminal.
- **CMOS Inverter**:
  - T1 (NMOS) sits at the bottom (connected to Ground, acting as the pull-down switch).
  - T2 (PMOS) sits at the top (connected to $V_{DD} = 5\text{ V}$, acting as the high-impedance pull-up load).
  - **Input = 0**: NMOS is OFF (open circuit); PMOS is ON (closed), so $5\text{ V}$ passes through the high-impedance PMOS to the output (Logic 1).
  - **Input = 1**: NMOS is ON (closed, shorting output to Ground); PMOS is OFF (open), so output drops to $0\text{ V}$ (Logic 0).
- **CMOS NOR Gate**:
  - **Pull-down (NMOS)**: Inputs $A$ and $B$ are connected in **parallel**. If $(A, B) = (0, 0)$, both are open; if either is $1$, the output shorts to Ground ($\approx 0\text{ V}$, with only a tiny residual voltage due to internal impedance).
  - **Pull-up (PMOS)**: Complementary to the NMOS network, so $A$ and $B$ are connected in **series** between $V_{DD}$ and the output.
  - **Verification**: Only when $(A, B) = (0, 0)$ are both PMOS transistors ON and both NMOS transistors OFF, yielding output $= 1$. Whenever $A = 1$ or $B = 1$, at least one PMOS opens (breaking the $V_{DD}$ path) and at least one NMOS closes (connecting output to Ground), yielding output $= 0$.
- **CMOS NAND Gate**:
  - **Pull-down (NMOS)**: $A$ and $B$ are connected in **series**.
  - **Pull-up (PMOS)**: Complementary to NMOS, so $A$ and $B$ are connected in **parallel**.
- **General CMOS Construction Rule**:
  - CMOS gates inherently produce complemented (inverted) outputs (like NOT, NAND, NOR).
  - Given a complemented Boolean function such as:
    $$F = \overline{(A \cdot B) + (C \cdot D)}$$
  - **Step 1 (Build NMOS pull-down network from the expression under the bar)**:
    - AND ($\cdot$) becomes **series**; OR ($+$) becomes **parallel**.
    - Connect $A$ and $B$ in series (branch 1), $C$ and $D$ in series (branch 2), and place branch 1 and branch 2 in parallel between the output node and Ground.
  - **Step 2 (Build PMOS pull-up network as the dual/complement of NMOS)**:
    - Reverse every connection topology: series pairs become parallel, and parallel branches become series.
    - Connect $A$ and $B$ in parallel (block 1), $C$ and $D$ in parallel (block 2), and place block 1 and block 2 in series between $V_{DD}$ and the output node.
  - **Uncomplemented functions (no outer bar)**: If the required expression has no outer inversion (e.g., $F = AB + CD$), first build the complemented circuit $\overline{AB + CD}$, then append a **CMOS inverter** at its output.

### 4. VLSI Design Flow and IC Packaging
- **Why VLSI**: Building full processor components (adders, subtractors, shifters, ALUs, control units) with discrete transistors and wires on breadboards would fill an entire building (as early computers did). Scaling down transistors led to **VLSI** (Very Large Scale Integration) and **ULSI** (Ultra Large Scale Integration), managed systematically rather than by hand.
- **The 8-Stage VLSI Lifecycle**:
  1. **System Specification**: Define the holistic, high-level goal of the system (inputs, outputs, overall requirements) without worrying about internal details yet. Example: a comparator that takes two students' ages and outputs who is older or "same age"; or specifying "a duplex house with a rooftop pool."
  2. **Architectural Design**: Decide the hardware architecture needed to satisfy the specification (CPU core count, GPU usage, signal processing design, cache levels L1/L2 or none, supply voltage and output levels).
  3. **Functional and Logic Design**:
     - *Functional design*: Specify each module's behavior and how multiple modules interconnect.
     - *Logic design*: Write the logical behavior of each module using a **Hardware Description Language (HDL)** such as **Verilog** or **VHDL** (from VHSIC HDL, where VHSIC = Very High Speed Integrated Circuit).
  4. **Circuit Design**: Test and verify the HDL logic (via console output and waveform viewers like GTKWave), then map the verified logic into a transistor-level circuit (analogous to 3D printing a CAD object, except realized using transistors).
  5. **Physical Design**: Lay out the physical transistors and wires onto silicon. Includes partitioning, planning/floorplanning, placement, clock tree synthesis, signal routing, and timing closure. Optimization algorithms minimize area while guaranteeing that no wires cross or short.
  6. **Physical Verification and Signoff**: Verify that the combined multi-module physical layout still meets all functional and timing constraints before manufacturing.
  7. **Fabrication**: Mass-produce the chip in a semiconductor foundry ("fab lab").
  8. **Packaging and Testing**: Encapsulate the silicon die into a pin-out package and test it.
- **IC Packaging Types** (shown via web images):
  - **DIP (Dual In-line Package)**: Rectangular body with two parallel rows of pins on opposite sides (note: teacher verbally said "Dual Input In-line", standard term is Dual In-line Package).
  - **PGA (Pin Grid Array)**: Square package with a grid of metal pins covering the bottom surface.
  - **BGA (Ball Grid Array)**: Square package with tiny solder balls in a grid underneath instead of pins.

### 5. FPGA (Field-Programmable Gate Array)
- **Concept and Analogy**: Just as PROM/EPROM made ROM programmable in the field after manufacturing, an **FPGA** provides programmable hardware logic after fabrication (in contrast to fixed-function ASICs). The teacher also told an anecdote about using a Raspberry Pi with a portable hard drive and lightweight Ubuntu (versions 8/9/10/11) as a functional emergency PC to illustrate compact self-contained hardware deployment.
- **Internal Architecture**:
  - Instead of fixed AND, NAND, or NOR gates, an FPGA contains programmable logic blocks (Look-Up Tables / LUTs) built from **4:1 Multiplexers** (size varies by vendor) paired with **D flip-flops** acting as 1-bit memory elements.
- **Real-World Deployment Example (Real-Time Face Recognition)**:
  1. Train a deep learning model on a computer using ~5-6 angle photos per student across ~600 students.
  2. Instead of keeping a bulky workstation/supercomputer running for inference, convert/compile the trained model into **HDL (Verilog)**.
  3. Simplify and assemble the Verilog code into a **bitstream** (a binary `0`/`1` configuration tailored to the FPGA's LUTs/MUXes, analogous to how an assembler translates assembly code into machine code for a CPU's ISA).
  4. Load the bitstream onto the FPGA: the multiplications (AND circuits) and additions (adder circuits) of the neural network map onto the 4:1 MUXes and D flip-flops.
  - *Trade-off*: An FPGA is not a general-purpose computer; it only runs the specific hardware logic defined by its loaded bitstream until reprogrammed.

### 6. Verilog HDL and Simulation Workflow
- **Example Problem: 1-Bit Comparator**:
  - Specification: Inputs $x, y$; output $z = 1$ when $x = y$, and $z = 0$ when $x \neq y$ (note: the teacher referred to this as exclusive OR in speech, though the equation $\bar{x}\bar{y} + xy$ is XNOR).
  - Boolean expression:
    $$z = \bar{x}\bar{y} + xy$$
  - Gate schematic: Two NOT gates produce $\bar{x}$ and $\bar{y}$; two AND gates compute $xy$ and $\bar{x}\bar{y}$; one OR gate combines them to output $z$.
- **Design Module (`comparator`)**:
  - Keywords `module` and `endmodule` delimit the circuit (like `class` in OOP).
  - Port list declares `input x`, `input y`, `output z`.
  - Intermediate connections that do not hold state are declared with `wire` (`x_`, `y_`, `p`, `q`).
  - Gate primitives take destination (output) first, then sources (inputs): `not (x_, x);`, `not (y_, y);`, `and (p, x, y);`, `and (q, x_, y_);`, `or (z, p, q);`.
  - Sequence matters so dependencies flow in order (alternatively, continuous assignment `assign z = ~(x ^ y);` can express the whole logic directly in one line).
- **Testbench Module**:
  - Begins with `` `timescale 1ns/1ps ``: simulation time step/display scale is $1\text{ ns}$ while internal precision is $1\text{ ps}$.
  - Main module inputs are declared as `reg` (memory elements holding test values); main module outputs are declared as `wire`.
  - Instantiate the comparator as `uut` (Unit Under Test) and map ports explicitly (e.g., `.x(x), .y(y), .z(z)`). Positional mapping without dots also works if the port sequence matches the design module exactly.
  - **Stimulus block (`initial begin ... end`)**: Initialize `x = 0; y = 0;`, then use `#20` (wait $20\text{ ns}$) between input changes (`x = 1`, `y = 1`, `y = 0`, etc.).
  - **Monitor block (`initial begin ... end`)**: Use `$monitor("x=%d, y=%d, z=%d \n", x, y, z);` (acts like `printf`; `%d` = decimal, `%b` = binary, `%o` = octal, `%h` = hexadecimal).
- **Running in Terminal (Icarus Verilog + GTKWave)**:
  1. Navigate (`cd`) in the VS Code terminal to the working directory containing the `.v` files.
  2. Compile both files: `iverilog -o out.vvp comparator.v testbench.v`
  3. Run console simulation: `vvp out.vvp`
  4. For waveform visualization, include `$dumpfile("test.vcd");` and `$dumpvars(0, ...);` in the testbench, recompile/run to generate `test.vcd`, then open with `gtkwave test.vcd`.
  5. In GTKWave: expand the testbench hierarchy on the left, select the signals, click **Append**, and click **Zoom Fit** to view the complete timing diagram.

## Exam / Important Points
- **Interview / CT / Exam questions highlighted**:
  - Why FET (MOSFET) replaced BJT (power dissipation, voltage-controlled vs. current-controlled, high impedance).
  - Why N-type MOSFET is faster than P-type MOSFET (electron mobility vs. hole mobility).
  - Why CMOS uses P-type MOSFETs instead of resistors (resistors take ~300-400x transistor area; high-impedance PMOS creates the needed voltage drop in transistor-sized area).
  - CMOS gate construction rules: NMOS pull-down uses series for AND and parallel for OR; PMOS pull-up uses the exact dual (complement) topology; add a CMOS inverter at the output if the Boolean expression has no outer bar.
  - **Given a truth table or word specification**, expect exam/CT/assignment problems asking you to derive the Boolean function $F$ and implement it as a CMOS circuit.
  - **Verilog exercises**: The teacher specifically warned that the exercise circuits at the end of the slides must be practiced, as similar problems will appear on the semester final exam.
  - **Common mistake in Verilog labs**: Running `iverilog` from the default root directory instead of `cd`-ing into the working directory where the source files are saved, causing path/file-not-found errors. Also keep statement sequencing correct when connecting intermediate wires.

## Announcements & Logistics
- **Class discipline**: Starting next class, students may enter freely only *before* the teacher arrives; entering late after the teacher has arrived will not be permitted.
- **Schedule change**: Saturday's class will be held on Wednesday for the next two weeks; once the 22nd batch's classes finish, it will revert to the original Saturday time slot.
- **Next class**: Will begin HDL programming in detail, starting with combinational circuits and then moving to sequential circuits.
- **Practice**: Solve all exercise problems at the end of the lecture slides (relevant for the semester final exam).

## Open Questions / Unclear Parts
- **12:30-14:45**: Brief humorous digression about a student's neat lecture notes being preserved in the Rajshahi University library museum alongside Dr. Muhammad Shahidullah's and Jibanananda Das's manuscripts; partially muffled laughter.
- **47:15-47:30**: Brief pause while the teacher searched Google Images for PGA/BGA IC packages.
- **61:50-62:50**: Brief ambient whispering/discussion in the back while students watched the slides; core lecture audio remained audible.
