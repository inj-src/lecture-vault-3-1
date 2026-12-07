---
course: "CSE 3107: Computer Architecture (CA)"
class: "CA - 5"
duration: "34:49"
---
# CA - 5: Sequential Circuits in Verilog (D Flip-Flops, Registers, and Counters)

## Overview
Subject check: CA (high; continues directly from combinational circuits in Verilog HDL to sequential circuits, D flip-flops, synchronous design methodology, registers, and counters).

Continuity: Reviews combinational circuits, `always @(...)` sensitivity lists, and blocking vs. non-blocking assignments from the previous class; announces ALU design for the next class (Saturday), Logisim evaluation in the next lab's second half, and an upcoming first class test.

This lecture introduces sequential circuit design in Verilog HDL, building on the previous class's combinational circuits and `always` blocks. It covers edge-triggered vs. level-triggered clocking, synchronous design methodology, progressive D flip-flop implementations (basic, asynchronous reset, and synchronous enable), scaling to a 7-bit register, and combining a register with combinational next-state logic to build a 7-bit up-counter.

## Topic Map
- Clock Triggering & Sequential Basics
  - `always @(...)` sensitivity lists for clock, edge, enable, and reset
  - Positive-edge triggered (`posedge`) vs. level-triggered clocks
  - D flip-flop memory behavior and control signals (`clk`, `d`, `reset`, `en`)
- Synchronous Design Methodology
  - Three-part architecture: State Register, Next-State Logic, Output Logic
  - 2:1 MUX intuition inside Next-State Logic (hold vs. load external input)
  - Shared (common) clock across multi-bit flip-flops
- Verilog Implementations & Testbenches
  - Basic positive-edge D flip-flop (`d_ff`) and `wire` vs. `reg` declarations
  - Blocking (`=`) vs. non-blocking (`<=`) assignments
  - Testbench structure (`timescale`, clock toggling, `$monitor`, stimulus timing)
  - D flip-flop with asynchronous reset
  - D flip-flop with asynchronous reset and synchronous enable
- Multi-Bit Registers & Counters
  - 7-bit register (`[6:0]` vectors and underscore bit-grouping `7'b0000_000`)
  - 7-bit up-counter (`register` + `add_one` feedback loop)
  - Down-counter and ring counter concepts for exams

## Detailed Notes

### Clock Triggering: Edge-Triggered vs. Level-Triggered
- Sequential circuits use `always @(...)` blocks whose sensitivity lists specify the control signals or edges (such as `posedge`, `clk`, `enable`, or `reset`) that trigger updates.
- **Counter example**: A counter's job is to count incoming clock pulses.
- **Positive-edge triggered (`posedge`)**: The circuit triggers as soon as the clock voltage begins rising from ground ($0$) toward the positive level. Ideally this transition takes time $t \to 0$, though in physical hardware there is a nanosecond-scale transition delay.
- **Level-triggered**: The circuit triggers only after the clock voltage reaches its saturated high (or low) level; during the rising transition itself, the counter holds its previous state.

### D Flip-Flop Behavior and Control Signals
- A D flip-flop acts as a 1-bit memory element: when triggered by a clock edge, output $Q$ takes the value of input $D$; otherwise, $Q$ retains its previous state.
- Key external control signals:
  - **Clock (`clk`)**: Controls when the state updates. If $D$ changes while `clk` stays `0`, $Q$ holds its previous state until a positive clock edge arrives.
  - **Reset (`reset`)**: Forces $Q$ to `0` regardless of $D$ or the current state.
  - **Enable (`en`)**: Controls whether the flip-flop accepts the external input $D$ or keeps its current stored value.
- State notation: $Q(t+1)$ represents the next state after a trigger, while $Q(t)$ represents the current (previous) state when held ($T=0$ holds $Q(t)$; $T=1$ updates $Q(t+1)$).

### Synchronous Design Methodology
Synchronous sequential circuits follow a three-block architecture:

```
External Input ---> [ Next-State Logic ] ---> D  [ State Register ]  Q ---> [ Output Logic ] ---> Output
                           ^                     (D Flip-Flops)     |              ^
                           |                            ^           |              |
                           |                           clk          |              |
                           +----------------------------------------+--------------+
```

1. **State Register**: A collection of D flip-flops controlled by the same (common) clock signal.
   - Multi-bit sequential circuits (such as a 7-bit up/down counter counting from $0$ to $2^7 - 1$) require all flip-flops to update simultaneously on every clock edge, which is why they must share a common clock.
2. **Next-State Logic**: A combinational logic circuit that takes the external input and the current internal state $Q$ to determine the next value $D$ for the state register.
   - **2:1 Multiplexer intuition**: Think of Next-State Logic as containing a 2:1 MUX with select line `sel`:
     - When `sel = 0`: Selects current output $Q$ (input 0) and feeds it back to $D$, preserving the stored value into the next cycle.
     - When `sel = 1`: Selects the external input (input 1) and feeds it to $D$, loading new data into memory.
3. **Output Logic**: A combinational logic circuit that generates the final output signals from the state (and/or inputs).

### Simple Positive-Edge D Flip-Flop in Verilog
- **Module and port types**:
  - `clk` and `d` are declared as `input wire` because they are external input wires entering the circuit.
  - `q` is declared as `output reg` because the D flip-flop acts as memory, and memory data is stored in a register (`reg`).
- **Verilog code**:
  ```verilog
  module d_ff(clk, d, q);
    input wire clk, d;
    output reg q;

    always @(posedge clk)
    begin
      q <= d;
    end
  endmodule
  ```
- **Blocking (`=`) vs. Non-Blocking (`<=`) Assignment**:
  - Blocking (`=`): Executes strictly line by line; the left-hand side of line 1 must finish updating before line 2 executes.
  - Non-blocking (`<=`): Does not block subsequent lines for sequential step-by-step evaluation; it is the standard assignment used inside clocked `always` blocks for sequential circuits.

### Testbench for the D Flip-Flop
- **Timescale**: `` `timescale 1ns/1ps `` sets the time step/display unit to $1\text{ ns}$ and simulation precision to $1\text{ ps}$.
- **Variable mapping**: Inputs to the device under test (`clk`, `d`) are declared as `reg` in the testbench, while the output (`q`) is declared as `wire`.
- **Positional instantiation**: `d_ff circuit1(clk, d, q);` connects signals in the exact port order of the module (alternatively, named port mapping like `.clk(clk)` can be used).
- **Clock generation**:
  ```verilog
  always
  begin
    #10 clk = ~clk;
  end
  ```
  Starting from `clk = 0`, toggling every $10\text{ ns}$ gives a half-period of $10\text{ ns}$ and a full clock period of $20\text{ ns}$.
- **Stimulus and monitoring**:
  - Waveform dumping (`test.vcd` for GTKWave) and `$monitor` observe `clk`, `d`, and `q`.
  - Test sequence example: initialize `clk = 0; d = 0;`, wait `#20` ($20\text{ ns}$), then set `d = 1;` and wait `#20` ($20\text{ ns}$).

### D Flip-Flop with Asynchronous Reset
- Adds `input wire reset;` to the module ports.
- **Sensitivity list**: `always @(posedge clk, posedge reset)` triggers immediately on the positive edge of either `clk` or `reset` (hence asynchronous to the clock).
- **Priority logic**:
  ```verilog
  always @(posedge clk, posedge reset)
  begin
    if (reset)
      q <= 1'b0;
    else
      q <= d;
  end
  ```
- When `reset` goes high (`posedge reset`), `q` is flushed to `0` regardless of `d`. Otherwise, on `posedge clk`, `q` receives `d`.
- In the testbench, `reset` is initially set to `1` to verify the flush, and later set to `0` so normal `d` to `q` behavior can be observed.

### D Flip-Flop with Asynchronous Reset and Synchronous Enable
- **Hardware intuition**: A flip-flop is not a human brain that "remembers" on its own; it holds a bit by trapping a voltage level (e.g., $5\text{ V}$ or $0\text{ V}$) in a feedback loop from output $Q$ back to input $D$.
  - When `en = 0`: External input $D$ is ignored; the current output $Q$ loops back into the input on every clock pulse (a cascading feedback loop holding the value).
  - When `en = 1`: External input $D$ is accepted and written to $Q$ on the next `posedge clk`.
- **Verilog implementation**:
  - Add `input wire en;`.
  - `reset` has the highest priority, followed by `en`:
    ```verilog
    always @(posedge clk, posedge reset)
    begin
      if (reset)
        q <= 1'b0;
      else if (en)
        q <= d;
    end
    ```
  - If `reset` is `0` and `en` is `0`, `q` keeps its previous value automatically (an explicit `else q <= q;` is unnecessary).

### 7-Bit Register (Multi-Bit D Flip-Flop)
- To scale from a 1-bit flip-flop to a 7-bit register, convert `d` and `q` from scalar 1-bit signals to 7-bit vectors (`[6:0]`).
- All 7 bits share the same `clk`, `reset`, and `en` signals.
- On `reset`, clear all 7 bits to zero: `q <= 7'b0000_000;` (the underscore `_` is an optional visual separator to help count bits cleanly without mistakes, such as grouping 4 and 3 bits or 4 and 4 bits).

### 7-Bit Up-Counter (and Counter Variants)
- Built by wrapping the 7-bit `register` module with a combinational `add_one` module that feeds back into the register's input:
  1. On `reset`, the 7-bit register clears `q` to `7'b0000000` ($0$).
  2. Internal wire `q_temp` carries the current count to the `add_one` module, which outputs `d_temp = q_temp + 1` (so initially $0 + 1 = 1$).
  3. On the next `posedge clk`, the register loads `d_temp`, updating `q_temp` to $1$ (`7'b0000001`).
  4. `q_temp = 1` immediately feeds back into `add_one`, producing `d_temp = 2` for the following clock edge, creating a continuous counting loop.
  5. `assign q = q_temp;` drives the module's output.
- **Down-counter**: Replace the `+ 1` logic in the combinational adder with `- 1`.
- **Ring counter**: Mentioned as an important digital logic counter variant (e.g., a 4-bit ring counter) to review from earlier Digital Logic Design coursework.

## Exam / Important Points
- **Blocking (`=`) vs. Non-blocking (`<=`)**: Always use non-blocking (`<=`) inside clocked `always @(posedge ...)` sequential blocks; know the execution difference from blocking (`=`).
- **Priority in `always` blocks**: `reset` has higher priority than `en` (`if (reset)` comes before `else if (en)`).
- **Underscore in binary literals**: Using `_` (e.g., `7'b0000_000`) is helpful to avoid bit-count typos that cause compilation errors.
- **Exam counter variations**: Direct up-counters or down-counters may appear in a class test, while semester final exams are likely to ask for variations such as a **4-bit ring counter**.
- **Bit width in written exams**: While 7-bit counters were demonstrated in class, written exams will likely use **4-bit** counters because 7-bit values are cumbersome to trace by hand.

## Announcements & Logistics
- **Next theory class (Saturday)**: Will begin **ALU design**.
- **Upcoming Class Test**: First class test will be taken by the co-instructor (Madam), on either Saturday or Sunday (students should coordinate and confirm the schedule with her).
- **Next lab (second 30 minutes)**: **Logisim evaluation** (`second 30`).
- **Following lab (first 30 minutes)**: Implementation of all combinational and sequential circuit exercises and examples from this and the previous lecture (example code can be copied and run to verify behavior; exercises and lab manual tasks must be written by students).

## Open Questions / Unclear Parts
- **26:20 - 28:15**: The teacher left the classroom briefly for a meeting phone call; background student chatter is audible and no lecture material was presented during this interval.
- **33:05 - 33:25**: The exact argument passed for the `en` port when instantiating the 7-bit `register` module inside the up-counter wrapper (whether tied to `1'b1` or omitted) is slightly unclear from audio alone.
