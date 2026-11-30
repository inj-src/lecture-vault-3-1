---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 4"
duration: "60:34"
---
# CIES - 4: STM32F103 Architecture, Clock Tree, Boot Modes, Programming Interfaces, and Digital Output

## Overview
Subject check: CIES (confidence: high; covers STM32F103 Cortex-M3 internal architecture, memory map, clock tree with PLL and APB prescalers, SWD/USB/USART flashing, BOOT0/BOOT1 modes, GPIO ports, and digital output LED blinking)

Continuity: Recaps STM32F103 32-bit ARM Cortex-M3 basics, pin categories (GPIO vs. power supply: 5 V, 3.3 V, GND, Reset, VBAT for RTC), 3.3 V vs. 5 V tolerance, and clock sources (8 MHz HSI/HSE, 40 kHz LSI, 32.768 kHz LSE) from the previous class; announces Analog Output (PWM) for next class (Digital Input also remaining).

This lecture transitions from the physical pinout and clock sources of the STM32F103C8T6 ("Blue Pill") to its internal processor architecture, memory organization, and clock distribution tree. It then explains how user programs are compiled, uploaded, and booted on the microcontroller using either SWD (ST-Link V2) or USB/USART serial bootloading, before introducing GPIO port mappings and writing a first digital output program (LED blinking) in the Arduino framework.

## Topic Map
- **STM32F103 Processor Architecture and Specifications**
  - 32-bit ARM Cortex-M3 CPU (32-bit word size, 72 MHz operating frequency)
  - Von Neumann vs. Harvard vs. Modified Harvard Architecture (Code bus and Data bus)
  - Three-stage instruction pipeline (Fetch, Decode, Execute)
- **On-Chip Memory Organization**
  - System Memory (2 KB, manufacturer-defined, permanent)
  - Flash Memory (64 KB, user program storage, permanent)
  - System RAM / SRAM (20 KB, runtime data, volatile)
- **Pinout Review and Power Supply Details**
  - 48 chip pins vs. 40 exposed Blue Pill header pins
  - 5 V pin (direct from USB) vs. 3.3 V pin (voltage-regulated)
  - VBAT (RTC backup), GND, Reset
- **Clock Sources and Clock Tree**
  - 4 clock sources: Internal/External High Speed (8 MHz) and Low Speed (40 kHz internal, 32.768 kHz external for RTC)
  - Phase-Locked Loop (PLL): multiplying 8 MHz up to 72 MHz
  - Prescaler buses: APB1 (36 MHz / 72 MHz) and APB2 (72 MHz), and why peripherals need different clock speeds
- **Programming Interfaces and Boot Modes**
  - SWD 4-pin header (`SWDIO`, `SWCLK`, `3.3V`, `GND`) via ST-Link V2 (direct to Flash)
  - Micro-USB port and USART1 (`PA9` TX1, `PA10` RX1) via USB-to-Serial (requires System Memory bootloader)
  - Dual-channel (full-duplex) vs. single-channel (half-duplex) serial wiring (TX-to-RX crossover)
  - Boot selection via `BOOT0` and `BOOT1` jumpers (Flash boot vs. System Memory boot)
- **GPIO Ports and Pin Mapping on Blue Pill**
  - Port A (`PA0`-`PA15`: 14 on side headers, `PA13`/`PA14` on SWD)
  - Port B (`PB0`-`PB15`: 16 pins)
  - Port C (`PC13`-`PC15`: 3 pins exposed)
  - Port D (`PD0`, `PD1`: wired to 8 MHz crystal, not exposed as GPIO)
- **Digital Output and First Program (LED Blink)**
  - Digital logic levels (HIGH $\approx 3.3\text{ V}$, LOW $\approx 0\text{ V}$) vs. floating state
  - Hardware safety: series resistor with LED
  - Arduino `setup()` and `loop()`, `pinMode()`, `digitalWrite()`, and `delay()`
  - High-frequency switching without `delay()` and intuition for PWM (50% brightness)

## Detailed Notes

### 1. STM32F103 Processor Architecture and Specifications
The STM32F103C8T6 microcontroller uses a **32-bit ARM Cortex-M3** processor:
- **Word size:** 32-bit (matching the 32-bit CPU width).
- **Maximum CPU frequency:** $72\text{ MHz}$.
- **Computer architecture comparison:**
  - **Von Neumann Architecture** (used in standard PCs): code and data reside in the same memory and are accessed over a shared path.
  - **Harvard Architecture:** code and data reside in two completely separate physical memories.
  - **Modified Harvard Architecture (used by Cortex-M3):** code and data reside in the same memory space, but are accessed via **two physically separate buses**: a **Code Bus** and a **Data Bus**. (Contrast with the Intel 8086, which physically had a single bus multiplexed for three purposes: address, data, and control.) Note that the lecture slide labeled this as "Harvard Architecture," which the teacher clarified is more accurately Modified Harvard Architecture.
- **Three-Stage Pipeline:** Fetch, Decode, Execute (standard three-stage execution pipeline).

### 2. On-Chip Memory Organization
Inside the STM32 microchip, memory is divided into three distinct regions:
1. **System Memory ($2\text{ KB}$):** Permanent (non-volatile) memory pre-programmed by the ST manufacturer. Users cannot modify it. It holds built-in routines such as the USB/serial bootloader protocol.
2. **Flash Memory ($64\text{ KB}$):** Permanent (non-volatile) memory where user-uploaded programs are stored. Code persists after disconnecting power.
3. **System RAM / SRAM ($20\text{ KB}$):** Volatile working memory used during program execution to hold variables and runtime data. Its contents are lost when power is turned off.

### 3. Pinout Review and Power Supply Details
- The STM32F103 microchip has **48 pins** in total; **40 pins** are exposed along the two long edges (20 per side) of the Blue Pill board, grouped into **GPIO pins** and **Power Supply pins**.
- **3.3 V vs. 5 V:**
  - The STM32 chip operates natively at **$3.3\text{ V}$** (actual operating range $2.0\text{ V}$ to $3.6\text{ V}$, with $3.3\text{ V}$ used as the standard safe level). Some GPIO pins are 5 V tolerant.
  - A **$5\text{ V}$ pin** is also provided on the board for external peripherals that require higher voltage. When powered over USB (from a PC USB port, which supplies $5\text{ V}$), the Blue Pill's `5V` pin receives that $5\text{ V}$ directly without modification, whereas the `3.3V` pin is stepped down through an on-board voltage regulator.
- Other power/control pins recapped from last class: `GND`, `Reset`, and `VBAT` (backup battery supply for the Real-Time Clock).

### 4. Clock Sources and Clock Tree
The teacher recapped the four clock sources and explained how they feed the $72\text{ MHz}$ CPU and peripherals:
- **Four Clock Sources:**
  - **High-Speed Internal (HSI):** $8\text{ MHz}$ (built into the microchip).
  - **High-Speed External (HSE):** $8\text{ MHz}$ (external crystal on the Blue Pill board).
  - **Low-Speed Internal (LSI):** $40\text{ kHz}$ ($40,000\text{ Hz}$, built-in).
  - **Low-Speed External (LSE):** $32.768\text{ kHz}$ ($32,768\text{ Hz} = 2^{15}\text{ Hz}$). Dividing this cleanly produces an exact $1\text{ Hz}$ pulse ($1\text{ pulse} = 1\text{ second}$), which drives the **RTC (Real-Time Clock)**.
- **Boosting $8\text{ MHz}$ to $72\text{ MHz}$ via PLL:**
  - Inside the microcontroller is a **Phase-Locked Loop (PLL)** circuit that multiplies an input frequency by $N$ times. Using the PLL, the $8\text{ MHz}$ clock source is boosted up to **$72\text{ MHz}$** ($8\text{ MHz} \times 9 = 72\text{ MHz}$) to drive the CPU.
- **Clock Tree and Prescaler Buses (`APB1` and `APB2`):**
  - From the $72\text{ MHz}$ system clock, two separate peripheral bus channels branch out: **APB1** and **APB2** (teacher referred to APB as "Advanced Prescaler Bus"; note: officially *Advanced Peripheral Bus* in ARM AMBA).
  - A **prescaler** is a divider circuit that steps down a clock frequency (e.g., dividing by 2 iteratively), serving the opposite role of the PLL.
  - **APB1:** Uses a prescaler so it can divide $72\text{ MHz}$ down to **$36\text{ MHz}$** (teacher mentioned APB1 can be used at $36\text{ MHz}$ or $72\text{ MHz}$; note: in the STM32F103 datasheet, APB1's maximum clock is $36\text{ MHz}$ while APB2's maximum is $72\text{ MHz}$).
  - **APB2:** Runs directly at **$72\text{ MHz}$**.
  - **Why boost to $72\text{ MHz}$ only to divide back down?** Peripherals are flip-flop-based clocked circuits, and different internal/external peripherals run at different speeds; feeding too high a clock frequency to slower peripherals disrupts their operation.

```mermaid
flowchart LR
    CLK["8 MHz Clock (HSI / HSE)"] --> PLL["PLL (Frequency Multiplier)"]
    PLL --> SYS["72 MHz System Clock (CPU)"]
    SYS --> APB1["APB1 (Prescaler: 36 MHz)"]
    SYS --> APB2["APB2 (72 MHz)"]
```

### 5. Programming Interfaces and Boot Modes
There are multiple ways to connect the Blue Pill to a computer and upload programs into Flash Memory:

1. **SWD (Serial Wire Debug) Header (Direct to Flash):**
   - The 4 front pins on the Blue Pill form the **SWD** header:
     - `SWDIO` (Serial Wire Debug Input/Output, mapped to `PA14`)
     - `SWCLK` / `SWDCLK` (Clock, mapped to `PA13`)
     - `3.3V`
     - `GND`
   - Connects to a PC via an **ST-Link V2** adapter (a USB dongle requiring the ST-Link driver).
   - **Advantage:** Uploads programs directly into Flash Memory with no boot-jumper switching required, and supports live hardware debugging.
   - **Trade-off:** Using `PA13` or `PA14` as general-purpose I/O pins disables SWD flashing and debugging until reverted.

2. **Micro-USB Port / USART1 Serial Interface (via System Memory Bootloader):**
   - **Why USB cannot upload directly like SWD:** The Micro-USB port on the Blue Pill is only a physical connector without a dedicated external protocol chip. The USB protocol (data rate, framing bits, stop bits) must be handled in software by a bootloader pre-stored in **System Memory**.
   - **USART (Universal Synchronous Asynchronous Receiver Transmitter):** The STM32 chip has 3 USART ports. **USART1** is exposed on **`PA9` (`TX1`, transmit)** and **`PA10` (`RX1`, receive)**.
   - **USB-to-Serial Adapter Wiring:** Connects a PC USB port to `PA9`/`PA10` using a **dual-channel (full-duplex)** connection so upload and download happen on separate physical wires. Wiring must cross over:
     - Adapter `TX` $\rightarrow$ Blue Pill `RX` (`PA10`)
     - Adapter `RX` $\rightarrow$ Blue Pill `TX` (`PA9`)
     (Contrast with single-channel / half-duplex, where one wire handles both directions turn-by-turn.)

3. **Boot Mode Selection (`BOOT0` and `BOOT1` Jumpers):**
   - Just as an 8086 CPU starts fetching from a fixed address (`FFFF0h`) on power-up, the STM32 must know which of its three memories (**Flash Memory**, **System Memory**, or **SRAM**) to boot from.
   - Two configuration pins (**BOOT0** and **BOOT1**) select the boot source, exposed as two yellow jumpers on the Blue Pill board (pushing a jumper toward one side selects logic `1`, the other side selects logic `0`).
   - | `BOOT0` | `BOOT1` | Boot Memory | Purpose |
     | :--- | :--- | :--- | :--- |
     | `0` | `X` (don't care) | **Flash Memory** | Normal mode: executes the user's uploaded program. |
     | `1` | `0` | **System Memory** | Bootloader mode: runs manufacturer code to accept uploads over USB/USART. |
   - *(Note: The third combination, SRAM boot, is `BOOT0 = 1`, `BOOT1 = 1`.)*
   - **Two-Step Upload Workflow via USB / USART:**
     1. Set **`BOOT0 = 1`, `BOOT1 = 0`** and plug in/power on. The chip boots into System Memory; upload the compiled program from the PC (which writes into Flash Memory).
     2. Unplug/power off, switch **`BOOT0 = 0`**, and plug back in. The chip now boots from Flash Memory and executes the uploaded program.

### 6. GPIO Ports and Pin Mapping on Blue Pill
While the STM32 microchip internally supports 5 GPIO ports (A through E; teacher also noted A, B, C, D in the diagram), the Blue Pill exposes **3 ports** on its headers to keep the board compact and low-cost:
- **Port A (`16` pins total, `PA0`-`PA15`):**
  - 14 pins on the two long side headers (`PA0`-`PA12`, `PA15`).
  - 2 pins on the front SWD header (`PA13` = `SWDIO`, `PA14` = `SWCLK`).
- **Port B (`16` pins, `PB0`-`PB15`):** All 16 pins exposed on the side headers.
- **Port C (`3` pins exposed, `PC13`-`PC15`):** Only 3 pins of Port C are brought out to the side headers (e.g., `PC0` is not exposed).
- **Port D (`PD0`, `PD1`):** Present on the microchip, but wired directly to the $8\text{ MHz}$ external crystal oscillator and therefore not exposed on the side headers for general GPIO use.

### 7. Digital Output and First Program (LED Blink)
- **Digital Voltage Levels:**
  - `HIGH` $\approx 3.3\text{ V}$
  - `LOW` $\approx 0\text{ V}$
  - An unconfigured GPIO pin sits in a **high-impedance floating state**, meaning its voltage can sit unpredictably anywhere between $0\text{ V}$ and $3.3\text{ V}$.
- **Hardware Circuit (LED on `PA0`):**
  - Connect `PA0` $\rightarrow$ **Series Resistor** $\rightarrow$ **LED** $\rightarrow$ `GND`.
  - **Safety rule:** Never connect an LED directly to a power rail or GPIO pin without a current-limiting resistor, as the LED's PN junction allows excessive current and will burn out.
- **Arduino Code Structure:**
  - `void setup()`: Executes **once** when the microcontroller powers on or resets; used to configure pin modes (`INPUT` vs. `OUTPUT`).
  - `void loop()`: Executes **repeatedly** in an infinite loop after `setup()` finishes.
  - **Working Blink Code ($1\text{ s}$ ON, $1\text{ s}$ OFF):**
    ```cpp
    void setup() {
      pinMode(PA0, OUTPUT);   // Configure PA0 for digital output
    }

    void loop() {
      digitalWrite(PA0, HIGH); // Output ~3.3 V (LED ON)
      delay(1000);             // Wait 1000 ms (1 second)
      digitalWrite(PA0, LOW);  // Output ~0 V (LED OFF)
      delay(1000);             // Wait 1000 ms (1 second)
    }
    ```
  - **What happens if `delay(1000)` is omitted?**
    - Without `delay()`, `loop()` toggles `PA0` between `HIGH` and `LOW` at tens of megahertz (near the $72\text{ MHz}$ CPU speed).
    - Because the switching frequency is far faster than the human eye can perceive, the LED will **appear continuously lit at roughly $50\%$ brightness** rather than blinking (it is ON for half of each cycle and OFF for the other half). This introduces the core idea behind **PWM (Pulse Width Modulation)** for simulating analog output levels.

## Exam / Important Points
- **Architecture:** Cortex-M3 uses **Modified Harvard Architecture** (shared memory, separate Code Bus and Data Bus), not Von Neumann, and has a **3-stage pipeline** (Fetch, Decode, Execute).
- **Memory sizes & persistence:** System Memory = **$2\text{ KB}$** (permanent, manufacturer-only), Flash Memory = **$64\text{ KB}$** (permanent, user code), SRAM = **$20\text{ KB}$** (volatile, runtime data).
- **Why $32.768\text{ kHz}$?** Because $32,768 = 2^{15}$, it divides cleanly down to **$1\text{ Hz}$** ($1\text{ pulse/second}$) for the **RTC (Real-Time Clock)**.
- **PLL vs. Prescaler:** **PLL** multiplies frequency up ($8\text{ MHz} \to 72\text{ MHz}$); **prescaler** divides frequency down ($72\text{ MHz} \to 36\text{ MHz}$ on APB1) so slower peripherals are not disturbed.
- **SWD vs. USB/USART upload:** SWD (`PA13`/`PA14` via ST-Link V2) writes directly to Flash without changing jumpers; USB/USART1 (`PA9` TX1, `PA10` RX1) requires booting into System Memory (`BOOT0 = 1`, `BOOT1 = 0`) first, uploading, and then switching back to Flash boot (`BOOT0 = 0`).
- **Avoid using `PA13`/`PA14` for GPIO** unless necessary, as doing so disables SWD flashing and debugging; stick to the 40 side-header pins.
- **USART wiring rule:** Always cross-wire `TX` to `RX` and `RX` to `TX`.
- **LED hardware safety:** Always place a resistor in series with an LED to prevent burning out its PN junction.
- **PWM intuition:** Rapidly toggling a digital output without perceptible delay dims/brightens an LED proportionally to its ON-time fraction (50% ON = ~50% brightness).

## Announcements & Logistics
- **Class schedule:** Morning 8:00 AM class tomorrow (reminded around 02:35).
- **Lab reference:** The teacher reminded students who attended Monday's lab that they saw and tested the **ST-Link V2** programmer dongle and installed its driver.
- **Next class:** Analog Output (PWM); Digital Input is also remaining.
- No exams, class tests, assignments, or textbook references were announced.

## Open Questions / Unclear Parts
- **23:25 (`BOOT0` / `BOOT1` internal pin names):** When asked which microchip pins connect to the `BOOT0` and `BOOT1` jumpers, the teacher recalled `PB1` for `BOOT1` and guessed `PB0` ("most likely") for `BOOT0` from memory without confirming on the datasheet *(note: on the STM32F103C8T6, `BOOT1` is shared with `PB2`, while `BOOT0` is a dedicated pin rather than a GPIO `PBx` pin)*.
- **05:10–07:25 (Projected slides/diagrams):** The teacher pointed to specific blocks on a slide/diagram (e.g., "Harvard Architecture" text, clock tree block diagram) that are only partially inferable from speech alone.
