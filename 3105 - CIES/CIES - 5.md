---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 5"
duration: "35:03"
---
# CIES - 5: STM32 Blue Pill GPIO, LED Control, Digital Input Issues, and Analog Input (ADC)

## Overview
Subject check: CIES (high; covers STM32F103 Blue Pill BOOT0/BOOT1 jumpers, SWD header, GPIO ports, PC13 LED Arduino code, ADC, and PWM)

Continuity: Recapped BOOT0/BOOT1 jumper pins and the 4-pin SWD header (for ST-Link V2 flashing) from the last class; introduced GPIO electrical limits and ports (A, B, C, D), turning on the PC13 built-in LED using Arduino code, floating/pull-up/pull-down concepts for digital input, and analog input via ADC; deferred detailed Digital I/O slides and Analog Output via PWM (Pulse Width Modulation) to upcoming classes.

This lecture transitions from STM32F103 hardware fundamentals to practical I/O programming on the Blue Pill board using the Arduino framework. It covers voltage and current safety constraints, GPIO port organization, controlling the active-low onboard LED on PC13, the floating-pin problem in digital input, and reading continuous sensor signals via the built-in ADC, ending with why PWM is needed for analog-like output.

## Topic Map
- Recap from Previous Class
  - `BOOT0` and `BOOT1` 2x3 jumper header (Ground, Power, middle boot pins)
  - 4-pin SWD (Serial Wire Debug) header (`3.3V`, `GND`, `SWDIO`, `SWCLK`)
- Electrical Limits and Safety on the Blue Pill
  - `5V` vs `3.3V` tolerance and internal voltage dividers on select GPIO pins
  - Output voltage (`3.3V` / `0V`) and low output current (`~8 mA`, requiring a motor driver)
- Digital I/O and GPIO Ports
  - 40 exposed Blue Pill pins (two rows of 20)
  - Ports A (`PA0`-`PA15`), B (`PB0`-`PB15`), C (`PC13`-`PC15`), and D (2 unexposed clock pins)
- Worked Example: Turning On the Built-in LED (Arduino)
  - Power LED (red) vs. internal LED (green on `PC13`, active-low)
  - `void setup()` and `void loop()` execution lifecycle (including Reset)
  - `pinMode(PC13, OUTPUT)` and `digitalWrite(PC13, LOW)`
  - Flashing via ST-Link V2 programmer/debugger
- Digital Input Preview
  - Switch connected to `GND` on `PA0`
  - High-impedance / floating state when open
  - Solutions: pull-up resistor and pull-down resistor (to be covered in Digital I/O slide)
- Analog Input via ADC
  - Motivation: variable motor speeds (e.g., 0 to 100 RPM) and continuous sensors (temperature, light)
  - CPU discrete limits vs. infinite real values; role of ADC
  - Blue Pill ADC pins (`PA0`-`PA7`, `PB0`, `PB1`) and resolution (8-bit default `0`-`255`, max 12-bit `0`-`4095`)
  - Worked math example: mapping `0V`-`5V` to `0`-`255` (`1.6V` -> `~82`)
  - Worked code example: automatic curtain with photoresistor (`analogReadResolution(8)`, `analogRead(PB0)`, 4 stages)
- Analog Output Limitation and PWM Preview
  - No true analog output (DAC) on STM32F103 Blue Pill (only `0V` or `3.3V`)
  - PWM (Pulse Width Modulation) introduced for next class

## Detailed Notes

### 1. Recap: BOOT0/BOOT1 Jumpers and SWD Header
- **Boot mode jumper block (2x3 header)**:
  - Two rows of 3 pins each:
    - Top row middle pin: `BOOT0`.
    - Bottom row middle pin: `BOOT1`.
    - One outer column (both top and bottom pins): `GND` (Ground).
    - Other outer column (both top and bottom pins): `3.3V` (Power).
  - To set `BOOT0 = 0`, short `BOOT0` to its adjacent `GND` pin using a jumper cap (the small square plastic block that can be pulled straight off to expose the pins and slid over the desired pair).
  - The teacher noted this was explained briefly last time and will be demonstrated visually in the lab.
- **SWD (Serial Wire Debug) header**:
  - Among the three ways to program the Blue Pill, the class primarily uses the 4-pin **SWD header** on the side of the board:
    1. `3.3V`
    2. `GND`
    3. `SWDIO` (Input/Output: bidirectional data pin used for both input and output)
    4. `SWCLK` (Clock: provides synchronization because SWD uses synchronous communication)

### 2. Voltage Tolerance and Current Limits
- **5V warning**: Never apply `5V` directly to the STM32F103 chip itself; its core circuitry cannot tolerate `5V`.
- **Blue Pill power and 5V-tolerant pins**:
  - The Blue Pill board provides both `3.3V` and `5V` power pins (the `5V` pin is an output power pin intended for higher-power external peripherals).
  - Only a small subset of GPIO pins are **5V-tolerant**: each has an internal voltage divider circuit that steps `5V` down to `3.3V` before reaching the CPU.
  - When interfacing with a `0`-`5V` sensor, either build an external **voltage divider** or use one of the 5V-tolerant pins if needed.
- **GPIO output levels and current limit**:
  - Digital `HIGH` = `3.3V`; digital `LOW` = around `0V`.
  - Maximum output current per pin is very low (around `8 mA`).
  - Because `8 mA` is far too small to start/drive a motor, a separate **motor driver** circuit is required whenever driving motors.

### 3. Digital I/O and GPIO Ports on the Blue Pill
- Digital I/O represents logical `0` and `1` (in STM32F103 terms, `0V` and `3.3V`).
- The Blue Pill board exposes **40 pins** (two rows of 20 pins each), most of which are **GPIO** (General Purpose Input/Output) pins capable of acting as digital input, digital output, or alternate functions.
- **GPIO Ports**:
  - **Port A (`PA`)**: 16 pins (`PA0` to `PA15`). Naming convention: `PA0` means Port A, pin 0.
  - **Port B (`PB`)**: 16 pins (`PB0` to `PB15`).
  - **Port C (`PC`)**: 3 pins exposed on the Blue Pill (`PC13`, `PC14`, `PC15`).
  - **Port D (`PD`)**: 2 pins exist on the chip, but they are not exposed on the Blue Pill header (used internally for clock circuitry, to be covered later).

### 4. Worked Example: Turning On the Built-in LED (Arduino Framework)
- **Board LEDs**:
  - **Power LED (red)**: turns on automatically when power is supplied (e.g., plugging the **ST-Link V2** programmer into a laptop).
  - **Internal LED (green)**: user-programmable LED for testing the board, wired to pin **`PC13`** (Port C, pin 13).
  - **Active-low behavior**: `PC13` is **active-low**; outputting `HIGH` (`3.3V`) turns the LED **OFF**, and outputting `LOW` (`0V`) turns the LED **ON**.
- **Arduino execution model**:
  - `void setup()`: executes **once** at program start (or whenever the Reset button is pressed / Reset pin receives a high voltage).
  - `void loop()`: executes continuously right after `setup()` finishes.
- **Code to turn on the LED**:
  ```cpp
  void setup() {
    pinMode(PC13, OUTPUT);
    digitalWrite(PC13, LOW);
  }

  void loop() {
  }
  ```
  - `pinMode(pin, mode)`: configures `PC13` as `OUTPUT` (an uppercase built-in constant; once configured as `OUTPUT`, the pin will not accept input voltage). Note the camelCase spelling (`pinMode`).
  - `digitalWrite(pin, value)`: sets the pin state (`LOW` turns the active-low LED on; `HIGH` would turn it off). Since the LED only needs to be turned on once, placing `digitalWrite` in `setup()` works (placing it in `loop()` would repeatedly assert `LOW`).
- **Uploading**: Connect the **ST-Link V2** programmer/debugger (available at electronics shops as a "V2 programmer") via the SWD header to a laptop and upload.

### 5. Digital Input Preview (Floating State)
- Full digital input programming is deferred to the dedicated Digital I/O slide, because digital input requires handling an important hardware quirk.
- **The floating-pin problem**:
  - Suppose `PA0` is set to `pinMode(PA0, INPUT)` and connected to one end of a switch whose other end is wired to `GND`.
  - When the switch is **closed**, `PA0` is connected directly to `GND` and reads `0` (`0V`).
  - When the switch is **open**, `PA0` is disconnected from everything. Measuring it yields unpredictable values (e.g., fluctuating randomly over time).
  - This undefined state is called **high impedance** or **floating** (drifting anywhere between the low and high voltage rails).
- **Solutions (to be covered in detail later)**:
  - **Pull-up resistor**
  - **Pull-down resistor**

### 6. Analog Input via ADC (Analog-to-Digital Converter)
- **Motivation**:
  - Consider a robot wheel motor rated at `100 RPM`: rather than only `0 RPM` (off) or `100 RPM` (full speed), we need intermediate speeds such as `70`, `60`, or `10 RPM`.
  - Real-world sensors also produce continuous analog values (e.g., a temperature sensor measuring `12.3°C` or `40°C`, or a light sensor / photoresistor outputting `0V`-`5V`).
- **Why an ADC is required**:
  - A continuous range like `[0, 1]` contains infinitely many real values, whereas a CPU only handles discrete binary numbers (`0` and `1`; a 32-bit CPU can represent at most $2^{32}$ distinct values).
  - An **ADC** maps an infinite continuous voltage range onto a finite set of discrete integers (with unavoidable quantization loss).
- **STM32 Blue Pill ADC capabilities**:
  - **10 ADC-capable pins**: `PA0` to `PA7` (8 pins) plus `PB0` and `PB1` (2 pins). Each has internal ADC circuitry on the STM32 chip.
  - **Resolution**:
    - Default in Arduino: **8-bit** ($2^8 = 256$ levels, integer range `0` to `255`).
    - Maximum supported by STM32F103 ADC: **12-bit** ($2^{12} = 4096$ levels, integer range `0` to `4095`).
    - Higher resolution reduces quantization error by mapping the analog range onto finer integer steps.
- **Worked Math Example (8-bit ADC on a `0V`-`5V` range)**:
  - `0V` maps to `0`; `5V` maps to `255`.
  - Using proportional scaling (unitary method):
    $$\text{ADC value} = \frac{255 \times V_{\text{in}}}{5}$$
  - For $V_{\text{in}} = 1.6\text{ V}$:
    $$\frac{255 \times 1.6}{5} = 81.6 \rightarrow 82 \text{ (ceiling / integer representation)}$$
  - Passing a very close voltage like $1.66\text{ V}$ (note: $255 \times 1.66 / 5 = 84.66$; the teacher used `1.66V` informally to illustrate nearby inputs landing around `82`-`83` under coarse 8-bit quantization) shows why low resolution cannot distinguish closely spaced analog values as well as 12-bit mode.
- **Worked Example: Automatic Curtain Controller with Light Sensor**:
  - Connect a photoresistor (light sensor) to `PB0` (an ADC-capable pin; no `pinMode` call is needed for analog reading by default).
  - Set ADC resolution in `setup()` and read continuously in `loop()`:
    ```cpp
    void setup() {
      analogReadResolution(8); // 8-bit gives 0..255; max is 12-bit
    }

    void loop() {
      int v = analogRead(PB0);
      // Partition 0..255 into 4 ranges (~64 each) for 25%, 50%, 75%, 100% curtain opening
      // e.g., if (0 <= v && v <= 64) { ... } (written with && in C/Arduino)
    }
    ```
  - Dividing `0`-`255` into 4 intervals (`0`-`64`, etc.) maps light intensity to 4 curtain opening stages (`25%`, `50%`, `75%`, `100%`).

### 7. Analog Output Limitation and PWM Preview
- When controlling a motor's speed (or curtain opening percentage via motor voltage), one student suggested running the motor for a fixed duration (e.g., 15 seconds out of 30 seconds for 50% opening). The teacher noted time-based control is possible, while focusing on varying motor voltage/speed.
- **Hardware limitation**: The STM32F103 Blue Pill has **no true analog output (no DAC)**; GPIO pins can only output `0V` or `3.3V` (you cannot output `1.1V` directly).
- **Upcoming solution: PWM (Pulse Width Modulation)**:
  - A purely digital signal (switching between `HIGH` and `LOW` voltages) that behaves like an analog signal to control power/speed.
  - Detailed coverage of PWM was postponed to the next class because lecture time ended.

## Exam / Important Points
- **Never feed `5V` into non-tolerant STM32F103 pins**; the chip itself is `3.3V` logic. Only select GPIO pins are 5V-tolerant (via internal voltage dividers), and sensors outputting `0`-`5V` should otherwise use an external voltage divider.
- **Low GPIO current (`~8 mA`)**: Do not drive motors directly from STM32 GPIO pins; always use a motor driver.
- **Internal LED on `PC13` is active-low**: `LOW` turns it ON, `HIGH` turns it OFF (common source of confusion).
- **Floating pin hazard**: An unconnected digital input pin with a switch to `GND` enters a high-impedance/floating state and reads random values; pull-up or pull-down resistors are required.
- **Blue Pill ADC specs**: 10 ADC pins (`PA0`-`PA7`, `PB0`, `PB1`), 8-bit default (`0`-`255`), up to 12-bit (`0`-`4095`).
- **No true analog output**: STM32F103 GPIO only outputs `0V` or `3.3V`; analog-like output requires **PWM** (next class).

## Announcements & Logistics
- Boot mode jumper switching (`BOOT0`/`BOOT1`) and circuit wiring (such as connecting the photoresistor) will be shown visually in the lab.
- Students do not need to buy the STM32 Blue Pill chip for the lab, though those wishing to buy a programmer can ask at electronics shops for a "V2 programmer" (**ST-Link V2**).
- Upcoming topics: dedicated slides on Digital I/O (including pull-up/pull-down resistors) and Analog I/O, starting with **PWM (Pulse Width Modulation)** next class.

## Open Questions / Unclear Parts
- 24:15-24:25: Brief audio/mic shuffle while asking about CMOS; no key content lost.
- 28:25: Speaker briefly mentions Data Communication / next-semester course where ADC internals will be covered; exact course title/semester number was slightly soft.
- 32:00-33:15: Brief student discussion about timing a curtain motor (15s vs 30s) was slightly muffled in the room audio, though the teacher's summary clarified the point.
