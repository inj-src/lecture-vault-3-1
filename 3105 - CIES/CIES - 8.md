---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 8"
duration: "35:58"
---
# CIES - 8: ADC Math, Potentiometer Interfacing, and Serial Communication Basics

## Overview
Subject check: CIES (confidence: high; covers STM32 Blue Pill ADC pins, forbidden voltage region, ADC resolution math, potentiometer voltage-divider interfacing, and USART/UART baud rate).

Continuity: Recaps PWM, ADC conversion rules, and GPIO input modes (floating, pull-up, pull-down) from earlier classes; introduces the potentiometer for the next lab and introduces serial communication (USART/UART and baud rate) ahead of the co-instructor's deferred Serial setup/lab.

This lecture bridges the previous analog I/O unit (PWM and ADC) with upcoming lab work on analog input hardware and serial communication on the STM32 Blue Pill. After reviewing why PWM is a digital approximation of analog output, how digital pins handle intermediate voltages (forbidden region), and how to convert between voltages and ADC readings, the teacher explains how a potentiometer works as a manual voltage divider and how to read it in code. In the final third of the class, while waiting for the co-instructor, the teacher introduces asynchronous serial communication (UART) and distinguishes baud rate from bit rate.

## Topic Map
- Recap: PWM and CPU to Real World Interfacing
  - PWM as a digital signal (high/low, period, duty cycle, fast switching illusion)
  - Real-world (analog) vs. processor (digital) communication: DAC vs. ADC
  - Why STM32 uses PWM (no built-in DAC, but has ADC)
- STM32 Blue Pill Pins and the Forbidden Region
  - Pin categories: Power pins (fixed) vs. GPIO pins (multi-purpose)
  - 10 ADC-supported pins: PA0 to PA7, PB0, PB1
  - Feeding analog voltages to digital-only GPIO pins (e.g., PC13)
  - Logic thresholds and the forbidden region (~1.3 V to ~1.5 V)
- ADC Resolution and Conversion Math
  - 12-bit maximum on STM32; 10-bit mapping ($0$ to $1023$)
  - General proportion formula
  - Worked example 1: 10-bit STM32 reading ($563$) to voltage
  - Worked example 2: 3-bit, $5\text{ V}$ ADC diagram ($4\text{ V}$) to integer reading (ceiling to $6$)
- Potentiometer Interfacing (Next Lab)
  - Physical construction: resistive track, knob/wiper, 3 terminals
  - Voltage divider circuit and derivation ($V_{R_2} = \frac{R_2}{R_1 + R_2} V$)
  - Wiring to STM32 Blue Pill ($3.3\text{ V}$, GND, ADC pin)
  - Code: `analogRead()`, `analogReadResolution()`, default `INPUT` (floating) mode
- Serial Communication Basics (USART/UART and Baud Rate)
  - USART vs. UART (synchronous vs. asynchronous)
  - Clock pulse synchronization vs. pre-agreed rate (bit synchronization)
  - Data elements vs. signal elements
  - Bit rate vs. baud rate (with multi-level and transition-coding examples)

## Detailed Notes

### 1. Recap: PWM and CPU to Real World Interfacing
- **Pulse Width Modulation (PWM)**:
  - PWM does **not** produce a true analog output; it is a **digital signal** with only two voltage levels (High and Low).
  - One High interval plus one Low interval makes one **period**.
  - **Duty cycle**: The percentage of a full period during which the signal stays High.
  - Because switching between High and Low occurs very rapidly, neither the human eye nor connected hardware detects the individual transitions, making it *simulate* or behave like an analog signal.
- **Processor vs. Real World**:
  - Processors/CPUs operate on digital data, while the real world is analog.
  - Two converters bridge this gap:
    - **DAC (Digital-to-Analog Converter)**: Sends data from the CPU to the real world.
    - **ADC (Analog-to-Digital Converter)**: Reads data from the real world into the CPU.
  - The STM32 Blue Pill lacks a built-in DAC (which is why PWM is used to simulate analog output), but it **does** have an ADC.

### 2. STM32 Blue Pill Pins and the Forbidden Region
- **Pin Categories**:
  - **Power pins**: Fixed purpose; cannot be reassigned.
  - **GPIO (General Purpose Input/Output) pins**: General purpose; besides digital I/O, certain pins support alternate functions such as ADC.
- **ADC-Supported Pins on STM32 Blue Pill**:
  - Total of **10 pins** support ADC: **PA0 through PA7** (8 pins) and **PB0, PB1** (2 pins).
  - Only these 10 pins can measure true analog voltages.
- **What Happens on a Digital-Only Pin (e.g., PC13)**:
  - **PC13** (connected to the onboard LED) is a GPIO pin without ADC support.
  - Applying an analog voltage (within safe limits) to PC13 does not damage the board, but it produces thresholded/unexpected behavior:
    - **$0\text{ V}$ to ~$1.3\text{ V}$**: Always treated as **logic 0** (100% deterministic).
    - **~$1.5\text{ V}$ to $3.3\text{ V}$**: Always treated as **logic 1** (100% deterministic).
    - **~$1.3\text{ V}$ to ~$1.5\text{ V}$ (Forbidden Region / Voltage Barrier)**: Produces garbage / unpredictable results (the pin may flick toward either 0 or 1).
- **Why the Forbidden Region Exists**:
  - Transistors inside logic gates require a certain voltage range to forward-bias and switch on/off.
  - Logic gates are intentionally designed with a voltage gap between the logic-low and logic-high bands so the two logic states never overlap.

### 3. ADC Resolution and Conversion Math
- **Resolution Basics**:
  - STM32 supports up to **12-bit** ADC resolution (and can also be configured to lower widths such as 10-bit).
  - With an $n$-bit ADC, incoming analog voltages are mapped to integers from $0$ to $2^n - 1$ (a total of $2^n$ discrete levels).
  - For example, a **10-bit** ADC maps voltages to **$0$ to $1023$** ($2^{10} = 1024$ levels).
- **Conversion Formula (Unitary Proportion)**:
  $$\frac{\text{ADC Resolution (max integer)}}{V_{\text{ref}}} = \frac{\text{ADC Reading}}{V_{\text{in}}}$$
- **Worked Example 1 (Reading to Voltage)**:
  - Given: **10-bit ADC** on STM32 ($V_{\text{ref}} = 3.3\text{ V}$, max integer $= 1023$), and ADC reading $= 563$.
  - Find the input voltage $x$:
    $$\frac{1023}{3.3} = \frac{563}{x}$$
  - Solving this equation yields $x$ (just above half of $3.3\text{ V}$; the teacher sets up the equation for students to compute).
- **Worked Example 2 (Voltage to Reading on a 3-Bit ADC)**:
  - Given: A slide diagram showing a **3-bit ADC** ($8$ logic levels: $0$ to $7$, so max integer $= 7$) with $V_{\text{ref}} = 5\text{ V}$. Find the ADC reading when $V_{\text{in}} = 4\text{ V}$.
  - Setup:
    $$\frac{7}{5} = \frac{x}{4} \implies x = \frac{28}{5} = 5.6$$
  - Because digital ADC readings must be discrete **integers** (flat quantized levels on the digital graph, with no fractional levels in between), $5.6$ is rounded up via **ceiling** directly to **$6$**.

### 4. Potentiometer Interfacing (Next Lab)
- **What Is a Potentiometer?**
  - A **potentiometer** is a manual variable resistor / **voltage divider** (not a sensor; it provides **manual analog input** when you turn its knob).
  - Inside, a circular **resistive track** connects the two outer pins, while a sliding middle contact (wiper) attached to the knob splits the track into two series resistances, $R_1$ and $R_2$.
  - Rotating the knob moves the middle point along the track, changing the ratio between $R_1$ and $R_2$.
- **Voltage Divider Derivation**:
  - Connect one outer pin to supply voltage $V$ (e.g., $3.3\text{ V}$) and the other outer pin to $\text{GND}$ ($0\text{ V}$). Because a resistor is symmetric, either outer pin can go to $V$ and the other to $\text{GND}$.
  - Series current through the whole track:
    $$I = \frac{V}{R_1 + R_2}$$
  - Voltage at the middle pin (across $R_2$):
    $$V_{R_2} = I \cdot R_2 = \frac{R_2}{R_1 + R_2} \cdot V$$
  - While the STM32 Blue Pill itself only provides fixed digital voltages ($3.3\text{ V}$ and $0\text{ V}$, plus $5\text{ V}$ power), turning the potentiometer knob lets us feed any continuous voltage between $0\text{ V}$ and $3.3\text{ V}$ (such as $0.6\text{ V}$, $1.1\text{ V}$, or $2.2\text{ V}$).
- **Wiring to STM32 Blue Pill**:
  - Outer pin 1 $\rightarrow$ $3.3\text{ V}$
  - Outer pin 2 $\rightarrow$ $\text{GND}$
  - Middle pin $\rightarrow$ an ADC-supported pin (e.g., `PA0`)
- **Code Concepts**:
  - `analogRead(PA0)`: Reads the analog voltage on `PA0` and returns the quantized ADC value. Placed inside `loop()` for continuous reading.
  - **Default resolution**: `analogRead()` defaults to **10-bit** resolution ($0$ to $1023$).
  - `analogReadResolution(bits)`: Called once in `setup()` to change the ADC bit width (e.g., to `12`).
  - `pinMode(PA0, INPUT)`: Optional here, because STM32 pins default to **floating input** mode (recalling the three input modes: input float, input pull-up, and input pull-down).
  - The slide's example uses `Serial.begin(...)` to print readings to the computer screen; this will be demonstrated and explained in an upcoming lab.

### 5. Serial Communication Basics (USART/UART and Baud Rate)
- **USART vs. UART**:
  - STM32 provides pins for **USART** (**Universal Synchronous/Asynchronous Receiver-Transmitter**), which can operate in either synchronous or asynchronous mode.
  - Default serial printing uses **asynchronous** mode (**UART**, Universal Asynchronous Receiver-Transmitter).
- **Synchronous vs. Asynchronous Data Transfer**:
  - **Synchronous**: Uses a shared **clock pulse**. The clock tells the receiver when transmission begins and how bits are grouped (e.g., if 10 bits are expected per clock pulse and 12 arrive, 10 are read in the current pulse and the extra 2 are carried into the next pulse).
  - **Asynchronous**: Has **no clock pulse**.
    - Without a clock, sender and receiver face **bit synchronization** risk: if one operates faster or slower than the other, bits are lost.
    - Therefore, both sender and receiver must **independently configure the same rate** in advance. In UART, this configured parameter is the **baud rate**.
- **Data Elements vs. Signal Elements**:
  - Logical bits ($0$ and $1$) cannot travel directly on a wire; we transmit physical voltage levels (**signal elements**). The signal carries the data.
  - In basic $5\text{ V} / 0\text{ V}$ signaling (e.g., sending `1010`), 1 signal element carries 1 data bit.
  - However, signal elements and data elements do not always have a 1:1 relationship:
    - **Case A (Multiple bits per signal element)**: In an 8-level signaling scheme (like the 3-bit example earlier), each single voltage level represents **3 data bits** (ratio $= 3$ data elements per signal element).
    - **Case B (Multiple signal elements per bit)**: In a transition-based encoding where `0` is a High-to-Low transition and `1` is a Low-to-High transition (e.g., encoding `10110`), each data bit requires **2 signal levels** (1 data element per 2 signal elements, ratio $= 1/2$).
- **Bit Rate vs. Baud Rate**:
  - **Bit rate**: Number of **data elements (bits)** transmitted per second.
  - **Baud rate**: Number of **signal elements** transmitted per second.
  - Because physical wires transmit voltage signals (with signal periods) rather than abstract bits, asynchronous communication specifies the **baud rate**.

## Exam / Important Points
- Know the **10 ADC-capable pins** on the STM32 Blue Pill: **PA0 to PA7** and **PB0, PB1**.
- Understand what happens when an analog voltage is connected to a non-ADC GPIO pin like **PC13**, including the **forbidden region** (~$1.3\text{ V}$ to ~$1.5\text{ V}$).
- Remember that **STM32 pins default to floating input mode**, and `analogRead()` defaults to **10-bit resolution** ($0$ to $1023$) even though STM32 hardware supports up to **12-bit**.
- Be careful with ADC conversion math: always check both the **ADC bit width** (max integer $= 2^n - 1$, e.g., $7$ for 3-bit, $1023$ for 10-bit) and the **reference voltage** ($V_{\text{ref}}$, e.g., $3.3\text{ V}$ on STM32 vs. $5\text{ V}$ in the 3-bit diagram), and remember ADC readings are integers.
- Understand the **potentiometer** as a voltage divider ($V_{R_2} = \frac{R_2}{R_1 + R_2} V$), not a sensor.
- Distinguish **bit rate** (data elements/sec) from **baud rate** (signal elements/sec), and why UART needs a pre-agreed baud rate (no clock pulse for bit synchronization).

## Announcements & Logistics
- **Next / Upcoming Labs**:
  - Potentiometer interfacing will be done in the next lab.
  - Printing values from STM32 to the computer screen via serial communication (`Serial.begin`, etc.) will be covered in an upcoming lab.
- **Co-instructor transition**: The teacher noted the co-instructor was expected to arrive during/after this session and filled the waiting time with the serial communication introduction.

## Open Questions / Unclear Parts
- `01:02 - 01:15`: Soft background conversation among students about previous classes/attendance before the teacher starts the formal review.
- `10:00 - 11:24`: In Worked Example 1 ($\frac{1023}{3.3} = \frac{563}{x}$), the teacher writes the proportion on the board and leaves the final arithmetic ($x \approx 1.82\text{ V}$) for the students rather than computing it aloud.
- `35:25 - 35:58`: End of recording consists of quiet student side-talk after the teacher stops lecturing.
