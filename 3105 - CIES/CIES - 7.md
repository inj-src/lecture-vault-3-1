---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 7"
duration: "33:04"
---
# CIES - 7: Analog Signals, Sensors, ADC Quantization, Potentiometers, and ADC-to-PWM Mapping

## Overview
Subject check: CIES (confidence: high; covers analog vs. digital signals, resistive sensors, ADC resolution and quantization, potentiometers, and scaling 12-bit ADC input to 8-bit PWM output)

Continuity: Recaps digital input/output (buttons, LEDs) and PWM-simulated analog output from earlier classes while noting the board lacks a DAC; mentions that the co-instructor will show the remaining practical/serial setup in the next class.

This lecture introduces true analog input sensing on microcontrollers. It contrasts PWM-simulated analog output with real continuous analog signals, explains how resistive sensors and voltage dividers convert physical quantities into measurable voltages, and analyzes how an Analog-to-Digital Converter (ADC) quantizes continuous voltages into discrete binary levels. It concludes with the operation of a potentiometer and the code logic required to read a 12-bit ADC value (`analogReadResolution(12)`) and scale it to an 8-bit PWM duty cycle (`0` to `255`).

## Topic Map
- Recap: Digital I/O vs. PWM Simulated Analog Output
  - Button Input and LED Output
  - PWM Duty Cycle, 72 MHz Clock, and Human Perception / Motor Inertia
  - Absence of a Hardware DAC on the Board
- Analog Signals in Real-World Systems
  - Continuous Nature of Temperature and Humidity
  - Example: Air Conditioner Feedback Loop
- Sensors and Voltage Divider Circuits
  - Physical Property to Resistance Conversion
  - Voltage Divider Setup and Temperature-to-Voltage Intuition
  - GPIO Multiplexing to the ADC
- ADC Quantization and Resolution
  - 3-Bit ($0\text{--}7$) vs. 4-Bit ($0\text{--}15$) Quantization and Step Error
  - STM32 (12-Bit) vs. Arduino (10-Bit) and Complexity Tradeoffs
  - Voltage-to-ADC and ADC-to-Voltage Conversion Formulas
- Potentiometer (Variable Voltage Divider)
  - 3-Pin Structure and Equivalence to Split Resistors ($R_1 + R_2$)
  - Endpoint Behavior ($3.3\text{ V}$ vs. $0\text{ V}$) and Pure Analog LED Dimming
- Microcontroller Code and ADC-to-PWM Scaling
  - Pin Selection, `pinMode`, and Serial Baud Rate Notes
  - Setting `analogReadResolution(12)` vs. 10-Bit Default
  - Scaling 12-Bit ADC ($0\text{--}4095$) to 8-Bit PWM ($0\text{--}255$)

## Detailed Notes

### 1. Recap: Digital I/O vs. PWM Simulated Analog Output
- **Digital I/O:** Digital inputs read two states (`0` or `1`, e.g., whether a button is pressed), and digital outputs drive two states (e.g., turning an LED on or off).
- **Lack of a DAC:** The microcontroller board used in class has an ADC (Analog-to-Digital Converter) on selected pins to read analog inputs, but **no DAC** (Digital-to-Analog Converter) to produce true analog voltages.
- **PWM Recap:** Pulse Width Modulation simulates analog behavior using a fixed frequency/wavelength while varying the **duty cycle** (percentage of time HIGH vs. LOW).
  - *LED dimming:* With a $75\%$ duty cycle at the $72\text{ MHz}$ system clock ($72 \times 10^6$ cycles/s), switching occurs far faster than the human eye's perception limit (around $10\text{ ms}$). The eye cannot see the flickering and perceives lower average brightness.
  - *Motor speed control:* During the $25\%$ OFF window, mechanical inertia (momentum) keeps the motor spinning until power returns, reducing average speed without stopping.
  - PWM is only a simulation of analog output, not a true analog signal.

### 2. Analog Signals in Real-World Systems
- **Digital vs. Analog:** Digital signals have only two discrete states (`0` or `1`, ON or OFF). Real-world physical quantities vary continuously with fractional values.
- **Examples:**
  - **Temperature:** Ranges continuously (e.g., $0, 0.1, 0.2, \dots, 100^\circ\text{C}$ and beyond), not just `0` or `1`.
  - **Humidity:** Measured continuously from $0\%$ to $100\%$.
  - **AC Control Example:** An air conditioner reads continuous temperature and humidity inputs and outputs a variable control level to the compressor (not simply full ON or full OFF).

### 3. Sensors and Voltage Divider Circuits
Since microcontrollers cannot directly measure temperature, humidity, or light, they rely on **sensors** and **voltage/current changes**.

- **How Sensors Work:** Different materials are sensitive to specific environmental conditions (temperature, humidity, light intensity). Changes in the environment alter a physical property of the material, most commonly its **electrical resistance**.
- **Voltage Divider Circuit:**
  Two resistors $R_1$ (fixed) and $R_2$ (the resistive sensor) are placed in series between $V_{\text{in}}$ and ground, with the output voltage $V_{\text{out}}$ taken across $R_2$:
  $$V_{\text{out}} = \frac{R_2}{R_1 + R_2} V_{\text{in}}$$
  *(Note: the teacher wrote the voltage divider equation on the board for measuring across the sensor resistor $R_2$.)*
  - *Example (Temperature Sensor):* When temperature rises, increased thermal agitation of particles impedes electron flow (more collisions), increasing the sensor's resistance. As its resistance increases, the voltage drop $V_{\text{out}}$ across it increases, allowing the microcontroller to infer temperature changes from voltage.
- **Routing to the ADC:**
  The sensor's $V_{\text{out}}$ feeds into an analog-capable GPIO pin. Because each GPIO pin supports multiple functions (analog read, digital read, digital write, PWM), internal **multiplexers** route the pin to the internal **ADC** block when analog input is selected.

### 4. ADC Quantization and Resolution
An ADC maps a continuous input voltage range ($0$ to $V_{\text{ref}}$, e.g., $3.3\text{ V}$ on the STM32 board) into discrete binary integers from $0$ to $2^n - 1$, where $n$ is the ADC bit resolution.

- **3-Bit ADC Example ($n = 3$):**
  - Produces $2^3 = 8$ discrete output levels: $0$ through $7$.
  - Maps $0\text{--}3.3\text{ V}$ onto $0\text{--}7$, creating a staircase-shaped transfer curve.
  - **Quantization Loss:** Every small voltage interval maps to the same whole integer (e.g., a range of fractional voltages all map to `0`, the next interval maps to `1`), losing fractional detail.
- **4-Bit ADC ($n = 4$) and Resolution Tradeoff:**
  - Produces $2^4 = 16$ levels ($0$ through $15$), doubling the number of steps and halving each voltage step size (e.g., a $0.5$ difference lost in 3-bit might now be captured).
  - Higher bit resolution makes the digitized staircase closer to the true analog curve, **but** increases circuit complexity, cost, and potential conversion error.
- **Platform Comparison:**
  - **STM32:** Uses a **12-bit** ADC ($0$ to $4095$).
  - **Arduino:** Uses a **10-bit** ADC ($0$ to $1023$).
- **Conversion Formulas (Unitary Method):**
  For an $n$-bit ADC with maximum code $M = 2^n - 1$ (e.g., $M = 7$ for 3-bit) and reference voltage $V_{\text{ref}}$ (e.g., $3.3\text{ V}$):
  - **Step size (volts per ADC count):** $\frac{V_{\text{ref}}}{M}$ (e.g., $\frac{3.3}{7}\text{ V}$).
  - **ADC reading to Voltage:**
    $$V_{\text{in}} = \frac{V_{\text{ref}}}{M} \times \text{ADC\_reading}$$
  - **Voltage to ADC reading:**
    $$\text{ADC\_reading} = \frac{M}{V_{\text{ref}}} \times V_{\text{in}}$$
    *(Rounded/truncated to an integer within $0 \dots M$.)*
  - *(Note: while illustrating the formula on the board with a $5\text{ V}$ reference and $4\text{ V}$ input for 3-bit, the teacher initially wrote $\frac{V_{\text{ref}}}{7} \times V_{\text{in}}$ and immediately caught and corrected the direction to $\frac{7}{3.3} \times V_{\text{in}}$ for finding the 3-bit ADC code.)*

### 5. Potentiometer (Variable Voltage Divider)
A potentiometer is not a sensor itself, but a manual variable resistor (like a fan regulator) used to control voltage.

- **Structure (3 Pins):**
  - Two outer pins connect across $V_{\text{CC}}$ ($3.3\text{ V}$) and GND (in either direction).
  - The middle pin (wiper) slides along a single fixed total resistance $R_{\text{total}} = R_1 + R_2$, splitting it into an upper resistance $R_1$ (toward $V_{\text{CC}}$) and lower resistance $R_2$ (toward GND).
  - Output voltage is taken at the middle pin relative to GND:
    $$V_{\text{out}} = \frac{R_2}{R_1 + R_2} V_{\text{in}}$$
- **Endpoint Behavior:**
  - Turned fully toward $V_{\text{CC}}$: $R_1 \approx 0$ (e.g., $0.01\text{--}0.1\ \Omega$) and $R_2 \approx R_{\text{total}}$, so $V_{\text{out}} \approx V_{\text{in}} = 3.3\text{ V}$ (maximum).
  - Turned fully toward GND: $R_2 \approx 0$, so $V_{\text{out}} \approx 0\text{ V}$ (minimum).
  - Intermediate knob positions split $R_1$ and $R_2$ proportionally, producing continuous voltage control.
- **Pure Analog LED Control:** Connecting an LED directly to the potentiometer output dims or brightens it using true analog voltage rather than PWM simulation.

### 6. Microcontroller Code and ADC-to-PWM Scaling
The lecture concluded by examining the circuit and code that reads a potentiometer via ADC and uses it to drive an LED via PWM.

- **Circuit & Pin Requirements:**
  - Not all GPIO pins support analog input; consult the pinout/manual or lecture slides to pick an ADC-capable pin.
  - Potentiometer wiper feeds the ADC input pin; an LED (optional/extended exercise) connects to a PWM-capable output pin.
- **Setup Code:**
  - `pinMode(potPin, INPUT);` configures the potentiometer pin as input.
  - `Serial.begin(baudRate);` sets the serial communication speed in bits per second (both sender and receiver must use the same baud rate). On the class's STM32 programmer setup, USB serial output does not work automatically as on Arduino unless an external serial adapter is wired to `TX`/`RX`.
  - `analogReadResolution(12);` sets ADC reads to 12-bit ($0\text{--}4095$).
- **Loop Logic and Scaling to PWM:**
  - Read raw value with `analogRead(...)` (returns $0\text{--}4095$) and include a `delay(...)`.
  - **Why scaling is mandatory:** `analogRead` produces a 12-bit value ($0\text{--}4095$), whereas PWM `analogWrite` uses an 8-bit duty cycle ($0\text{--}255$). Passing $0\text{--}4095$ directly to PWM would overflow/saturate.
  - **Scaling formula (direct control):**
    $$\text{pwm\_value} = \frac{\text{adc\_value}}{4095} \times 255$$
  - **Inverted brightness:** To reverse the direction (brightest when knob is at $0$), map $0\text{--}4095$ to $255\text{--}0$ instead (e.g., $255 - \text{pwm\_value}$).

## Exam / Important Points
- **Do not forget `analogReadResolution(12)`:** By default, the API assumes **10-bit** resolution ($0\text{--}1023$). Without setting 12-bit resolution, readings will be scaled to a 4x smaller range ($0\text{--}1023$ instead of $0\text{--}4095$), producing wrong measurements.
- **Exam tip on `Serial.begin`:** In written exam code, if serial input/output is not asked for, there is no need to write `Serial.begin(...)` since it only initializes serial printing.
- **ADC vs. PWM bit widths:** Remember that STM32 ADC input is **12-bit** ($0\text{--}4095$) while PWM output is **8-bit** ($0\text{--}255$), so you must scale down by $\frac{255}{4095}$ when mapping ADC input to PWM output.
- **Pin capabilities:** Not every GPIO pin has ADC support; verify the pinout before wiring analog inputs.
- **Hardware course mindset:** The teacher emphasized that microcontrollers execute simple step-by-step actions (often writing specific values to specific memory-mapped registers), making hardware interfacing straightforward once the basic principles are understood.

## Announcements & Logistics
- **Next class:** The co-instructor will demonstrate the serial communication / practical lab setup (`Serial` TX/RX connection and related lab task) that was deferred today.

## Open Questions / Unclear Parts
- **16:00--16:15:** During the formula explanation on the board, the teacher briefly wrote $\frac{5}{7} \times 4$ before catching the inversion and clarifying $\text{ADC} = \frac{7}{3.3} \times x$ for 3-bit / $3.3\text{ V}$.
- **20:30--21:20:** Specific GPIO pin numbers and exact `Serial.begin` baud rate shown on the classroom slide were not read aloud verbatim.
