---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 3"
duration: "45:08"
---
# CIES - 3: STM32F103C8T6 (Blue Pill) Microcontroller, Pinout, and Clock Sources

## Overview
Subject check: CIES (confidence: high; the lecture introduces the STM32F103C8T6 "Blue Pill" microcontroller board used in the course lab, covering its architecture, pinout, voltage limits, clock sources, and RTC backup power).

Continuity: Follows CIES - 2, which ended by saying the STM32F103 would be studied later in the course; this class starts that hardware deep dive (no explicit recap of CIES - 2). Announced for next class: the Micro-USB port, the 4 front programming pins, and the boot-mode jumpers.

This lecture breaks down the hardware components of the STM32 "Blue Pill" development board and separates the PCB itself from the `STM32F103C8T6` microcontroller chip at its center. It explains the chip's part-number encoding, the organization and voltage limits of its 40 exposed header pins, and why the board relies on both internal RC clocks and external quartz crystal oscillators (including the `32,768 Hz` Real-Time Clock backed up by `VBAT`).

## Topic Map
- Blue Pill PCB vs. `STM32F103C8T6` Microcontroller
  - What a microcontroller is (CPU + RAM + on-chip peripherals vs. separate PC components)
  - On-chip peripherals (timers, serial interfaces like USART) vs. external PCB parts (built-in LED)
- Decoding `STM32F103C8T6`
  - `ST` (STMicroelectronics)
  - `32` (32-bit ARM Cortex-M3 CPU: 32-bit ALU and registers)
  - `103` (series/model line)
  - `C` (48-pin package code; LQFP)
  - `8` (64 KB Flash memory code)
- Blue Pill Pinout & Pin Categories
  - 48 IC pins vs. 40 exposed header pins ($2 \times 20$ rows)
  - Physical IC pin numbering (counterclockwise from corner dot) vs. board labels (`PAx`, `PBx`)
  - General Purpose Input/Output (GPIO) pins & multiplexed alternate functions (`ADC`, timer channels)
  - Fixed-purpose pins (`5V`, `3.3V`, `GND`/`G`, `R` / `RESET` button, `VBAT`, Micro-USB, 4 front pins)
- Operating Voltage & 5V Tolerance
  - Core operating range (`2.0V` to `3.6V`; nominal `3.3V` safe baseline)
  - Why `5V` pin exists alongside `3.3V`
  - 5V-tolerant (`FT`) GPIO pins (internal voltage division/pull-down protection for 5V sensors)
- Clock Sources & Synchronization
  - Why CPUs need a clock (D flip-flop registers, edge-triggering vs. latches, propagation delay)
  - Internal clocks (RC oscillators, unreliable): `HSI` (`8 MHz`) and `LSI` (`40 kHz`); used only for startup kickstart
  - External clocks (Quartz crystals on Blue Pill, reliable): `HSE` (`8 MHz`) and `LSE` (`32,768 Hz`)
  - Prescaler / frequency division: $32,768\text{ Hz} / 2^{15} = 1\text{ Hz}$ for Real-Time Clock (RTC)
- Backup Power (`VBAT`) & RTC
  - Analogy with PC motherboard CMOS chip and backup battery
  - Connecting a battery to `VBAT` and `GND` to keep RTC ticking when main power is unplugged

## Detailed Notes

### Blue Pill PCB vs. STM32F103C8T6 Microcontroller
- **Blue Pill** is the informal name of the Printed Circuit Board (PCB), named simply because it is built on a blue PCB.
- Saying "we will use STM32 in the lab" does **not** mean the whole board is called STM32; **STM32F103C8T6** is specifically the black microcontroller IC soldered in the center of the board.
- **Microcontroller vs. Personal Computer**:
  - In a standard PC, the **CPU**, **RAM**, and **I/O devices** are separate physical units (a CPU contains cache and registers, not main RAM).
  - A **microcontroller** integrates the **CPU**, **RAM**, and **I/O peripherals** onto a single chip. Because all subsystems are packed onto one silicon die, it is much less powerful than a PC processor and is intended for lightweight embedded control tasks.
- **What "Peripherals" Means Here**:
  - Not a display, keyboard, mouse, or the physical pins themselves (pins are just electrical connection ports).
  - Built-in on-chip peripherals inside the `STM32F103C8T6` package include:
    - **Timers** (so you do not need external timer ICs)
    - **Serial communication interfaces**, such as **USART** (the teacher said "Universal Serial Asynchronous Receiver Transmitter"; note: the standard expansion is Universal Synchronous/Asynchronous Receiver-Transmitter).
  - Note on the board's built-in LED: a student asked if the LED is inside the chip; the teacher clarified the LED is mounted on the Blue Pill PCB, not inside the microcontroller chip.

### Decoding the Part Number: `STM32F103C8T6`
The teacher originally wrote `8` and `C` swapped on the board and then corrected the order to `C8T6`:
- **`ST`**: Manufacturer name, **STMicroelectronics**.
- **`32`**: **32-bit processor**.
  - Inside a CPU are the **ALU**, **Registers**, and **Control Unit**.
  - A 32-bit CPU means its **ALU and registers are 32 bits wide** (just as a 64-bit CPU has 64-bit ALU and registers).
  - It can still compute smaller widths (two 8-bit, 16-bit, or 20-bit numbers), because 32-bit is its *maximum* single-operation width; however, it cannot directly add two 34-bit numbers in one hardware operation.
- **`103`**: Model/serial number within the family.
- **`C`**: Code letter meaning **48 pins**.
  - The square black chip has 4 sides with 12 pins per side ($4 \times 12 = 48$ pins).
  - The CPU core inside is an **ARM Cortex-M3** (ARM is the same company behind smartphone processors). Because ST manufactures multiple packages around the same Cortex-M3 core (48-pin, 64-pin, 70/80-pin variants), the part number encodes the pin count. The 48-pin package type shown on the slide is `LQFP`.
- **`8`**: Code digit meaning **64 KB of Flash memory** (different variants around Cortex-M3 come with 32 KB, 64 KB, 128 KB, etc.; Flash details will be covered in a later class).
- The teacher showed a slide with the full internal block diagram of the Cortex-M3 chip and noted they will explore its internal blocks gradually in upcoming classes rather than all at once.

### Blue Pill Pinout & Pin Categories
- **Why the Blue Pill PCB exists around the chip**:
  - The IC pins on `STM32F103C8T6` are tiny surface-mount legs that cannot be plugged into a breadboard or connected to LEDs without soldering.
  - The Blue Pill breaks those pins out to two standard header rows along the left and right edges: **2 rows of 20 pins each = 40 exposed pins**.
  - The remaining 8 of the 48 chip pins are used internally on the PCB (e.g., reset, oscillator/clock pins, power/boot connections).
- **Physical IC Pin Numbering vs. Code Labels**:
  - One corner of the square black IC has a circular dot marker. Holding that dot at the bottom-left, the teacher described counting counterclockwise ("pin 0, then 1, 2, 3..."; note: standard IC pin numbering starts at pin 1 at the dot, not pin 0).
  - On the Blue Pill pinout diagram, numbers beside labels refer to physical IC pins: for example, `PA9` is beside `30` (IC pin 30) and `PB1` is beside `19` (IC pin 19).
  - In code, we reference board port names (`PB1`, `PB2`, `PA9`, etc.), **not** physical IC pin numbers (`19`, `30`).
- **Category 1: General Purpose Input/Output (GPIO) Pins**:
  - Can be configured in software as **Input** or **Output**, and also support **alternate peripheral functions** listed beside them on the pinout (e.g., `PB1` also lists `ADC9` for Analog-to-Digital Converter and `T3C4` for Timer 3 Channel 4).
  - **One purpose at a time**: Although a pin is multipurpose, you cannot use `PB1` simultaneously as an ADC, digital input, and digital output; you must configure it for a single role.
  - **Programming workflow (Arduino framework)**: All STM32 programming in this course will be done via the **Arduino IDE**, which uses two main functions:
    - `setup()`: Runs once at startup to configure which role each pin will play.
    - `loop()`: Runs continuously/repeatedly to execute the main logic.
- **Category 2: Fixed-Purpose Pins**:
  - Cannot be reconfigured as general I/O. Includes:
    - **`5V`**: Outputs `5V` power to external devices connected to it.
    - **`3.3V`**: Outputs `3.3V` power to external devices connected to it.
    - **`G` (Ground)**: Multiple ground pins (two at the top corner, one near `3.3V`, etc.), all internally connected together; any of them can be used interchangeably.
    - **`R` pin and `RESET` pushbutton**: Both connect directly to the same Reset pin on the STM32 chip. Pressing the button restarts program execution from `setup()` again.
    - **`VBAT`**: Backup battery power pin for the Real-Time Clock (detailed below).
    - **Micro-USB port** (far left) and **4 header pins on the front edge** (to be covered in the next class).

### Operating Voltage (`3.3V` vs. `5V`) and 5V Tolerance
- **Core Operating Voltage**:
  - A student guessed `3.3V` is only for low-power external devices; the teacher clarified that **`3.3V` is actually the native default operating voltage of the STM32 chip itself**. All internal diodes, transistors, and CPU logic run at `3.3V`.
  - Allowed operating range of `STM32F103C8T6`: **$2.0\text{ V}$ to $3.6\text{ V}$**.
  - `3.3V` is chosen as the nominal baseline rather than `3.6V` to leave a safety margin against slight voltage fluctuations in real circuits.
  - Applying more than **$3.6\text{ V}$** to a standard GPIO input pin will permanently burn/damage the microcontroller.
  - The **`5V` pin** is included on the Blue Pill to power external `5V` devices/sensors.
- **5V-Tolerant (`FT`) Pins**:
  - A small subset of GPIO pins (examples read from the slide: `PA8` to `PA15`, `PB2` to `PB4`, etc.; no need to memorize, always check the pinout) can safely accept **`5V` input signals** without burning the chip.
  - **Why needed**: Many common sensors output `5V` logic signals. Without 5V-tolerant pins, you would have to build an external **voltage divider** circuit to drop `5V` down to `3.3V`.
  - **How they work**: Internally, those specific pins include high-resistance / voltage-divider-like circuitry that pulls the `5V` input down to `3.3V` before feeding it to the core silicon. The core microcontroller chip itself is still strictly `3.3V`, never `5V`.

### Clock Sources & Prescaler
- **Why a CPU Needs a Clock** (connection to Digital Logic Design):
  - Two types of digital circuits: combinational and sequential. CPU registers are sequential circuits built from **D flip-flops** (an 8-bit register consists of 8 flip-flops).
  - **Flip-flop vs. Latch**: A flip-flop is **edge-triggered** (changes state only on a rising or falling clock edge), whereas a latch is **level-triggered**.
  - When data bits travel over physical wires into an 8-bit register, different wires experience slightly different propagation delays (nanoseconds or microseconds). Without synchronization, the ALU would read partial/corrupted values as soon as the fastest bit arrives.
  - A **clock signal** synchronizes all flip-flops so that every bit is latched cleanly together on the clock edge.
- **STM32 Clock Sources (4 total: 2 Internal, 2 External)**:
  1. **Internal Clocks** (inside the black `STM32F103C8T6` chip, built with **RC oscillators**):
     - **HSI (High Speed Internal)**: `8 MHz`
     - **LSI (Low Speed Internal)**: `40 kHz`
     - **Why unreliable**: RC oscillators rely on charging and discharging capacitors. Capacitor values degrade over time/years, and the resulting rising/falling edges are not very sharp or smooth.
     - **Why include them anyway? (Kickstart)**: When power is first applied, the CPU boots immediately and needs a clock right away before the external crystal oscillators can start up and stabilize. Internal clocks kickstart the CPU; once the external clocks are ready, the chip switches over to the external clocks.
  2. **External Clocks** (mounted on the **Blue Pill PCB**, built with **Quartz Crystals**):
     - Very reliable, sharp edges, and stable over time (modern PC CPUs also use quartz crystals).
     - **HSE (High Speed External)**: **`8 MHz`** (the silver metallic rectangular/oval component next to the microcontroller on the Blue Pill).
     - **LSE (Low Speed External)**: **`32,768 Hz`** (`32.768 kHz`; the smaller black component beside the silver HSE crystal; note: the teacher briefly misspoke "MHz" in one recap near the end, while consistently writing and saying `32,768 Hz` when explaining the math).
- **Why `32,768 Hz`? (Prescaler & Real-Time Clock)**:
  - Notice that $32,768 = 2^{15}$.
  - A **Prescaler** circuit divides a clock frequency by 2 at each stage (just as flip-flop frequency division was taught in DLD: `16 Hz -> 8 Hz -> 4 Hz -> 2 Hz -> 1 Hz`).
  - Dividing `32,768 Hz` across 15 prescaler stages gives:
    $$\frac{32,768\text{ Hz}}{2^{15}} = 1\text{ Hz}$$
  - A frequency of $1\text{ Hz}$ (1 cycle per second) has an exact period of:
    $$T = \frac{1}{1\text{ Hz}} = 1\text{ second}$$
  - Detecting each `1 Hz` pulse corresponds to exactly 1 second elapsed. Thus, `LSE` serves as the **RTC (Real-Time Clock)** for tracking wall-clock time.

### Backup Power (`VBAT`) and RTC Persistence
- **Analogy with a PC Motherboard**:
  - People commonly refer to the coin cell on a PC motherboard as the "CMOS battery", though strictly it is a **backup battery** powering a **CMOS chip**.
  - Inside that CMOS chip are BIOS settings and an **RTC** ticking at `1 Hz`. When you turn off a PC, main power is cut and RAM is cleared, yet the system clock remains accurate when powered back on because the backup battery keeps the RTC running.
- **How `VBAT` Works on STM32**:
  - `STM32F103C8T6` includes an internal RTC fed by `LSE`, but unlike a PC motherboard, the Blue Pill does **not** come with a built-in coin-cell battery.
  - To keep the RTC running when main power (via Micro-USB or the 4 programming pins) is unplugged, connect an external battery's positive terminal to **`VBAT`** and negative terminal to **`GND`**.

## Exam / Important Points
- **Board vs. Chip distinction**: **Blue Pill** is the PCB; **STM32F103C8T6** is the 48-pin microcontroller IC (with an **ARM Cortex-M3** core inside).
- **Part number breakdown**: `ST` (STMicroelectronics), `32` (32-bit ALU and registers), `103` (series), `C` (48 pins), `8` (64 KB Flash).
- **Voltage rule of thumb**: Core and standard GPIO pins operate at **`3.3V`** (safe range `2.0V` to `3.6V`). Exceeding `3.6V` on non-tolerant pins damages the chip. Only specific `FT` (5V-tolerant) pins accept `5V` input safely via internal pull-down/divider protection.
- **Multiplexed pins**: A GPIO pin can serve as Input, Output, or an alternate function (e.g., ADC, Timer), **never simultaneously**; configure its role once in `setup()`.
- **Clock summary** (the teacher explicitly asked students to remember these terms and frequencies):
  - `HSI`: `8 MHz` (Internal RC, kickstart only)
  - `LSI`: `40 kHz` (Internal RC, kickstart only)
  - `HSE`: `8 MHz` (External quartz crystal on Blue Pill, main reliable high-speed clock)
  - `LSE`: `32,768 Hz` ($2^{15}\text{ Hz}$, external quartz crystal on Blue Pill, divided by prescaler to $1\text{ Hz}$ for **RTC**)
- **Why internal clocks exist alongside external clocks**: Internal RC clocks provide instant startup ("kickstart") before external crystal oscillators stabilize.
- **Role of `VBAT`**: External backup battery pin exclusively to keep the RTC alive when main power is removed.

## Announcements & Logistics
- **Lab schedule**: Students who have not yet seen the Blue Pill board in lab will see it this coming Tuesday.
- **Programming environment**: All STM32 programming in the course will be written using the **Arduino IDE** (`setup()` and `loop()`).
- **Next class**: Will cover the **Micro-USB port**, the **4 header pins** at the front edge of the Blue Pill, and the **yellow boot-mode jumpers** (`BOOT0`/`BOOT1`), plus later classes will examine the full internal block diagram of the microcontroller.
- No class tests, assignments, or textbooks were announced.

## Open Questions / Unclear Parts
- **09:45 - 10:15**: When reading the package code (`LQFP`) from the slide, the teacher said "LQFP এরকম কিছু একটা" without expanding the full name or exact suffix (`LQFP48`).
- **31:20 - 31:45**: When listing 5V-tolerant pins from the slide, the teacher read `PA8` to `PA15` and `PB2` to `PB4` as examples, noting there are others shown on the reference diagram that were not all read aloud.
- **44:35 - 44:50**: A student asked about the yellow jumpers/connectors near the reset/programming area; the teacher briefly noted they are for **boot mode** selection and deferred the full explanation to the next class.
