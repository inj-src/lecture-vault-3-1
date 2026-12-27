---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 9"
duration: "29:11"
---
# CIES - 9: UART Baud Rate and Analog Sensor Interfacing (TMP36)

## Overview
Subject check: CIES (confidence: high; covers STM32 analog input/potentiometer recap, UART baud rate, and TMP36 analog temperature sensor interfacing with ADC calculations).

Continuity: Recaps STM32 analog I/O (PWM approximating analog output), using a potentiometer for manual analog voltage input (0 V to 3.3 V), and expands on baud rate for UART (continuing directly from CIES - 8). Mentions implementing the TMP36 RGB LED program in the lab and covering mapping functions in an upcoming class.

This lecture explains why asynchronous serial communication (UART) synchronizes via baud rate (signal rate) rather than bit rate, using the distinction between signal elements and data elements. It then introduces analog sensor interfacing through the TMP36 temperature sensor, demonstrating how real-world physical quantities map to analog voltages, 10-bit/12-bit ADC integers, and threshold conditions in microcontroller code.

## Topic Map
- Recap: Analog I/O and Potentiometer on STM32
  - Analog input vs. PWM-simulated analog output
  - Potentiometer as a manual analog voltage source (0 V to 3.3 V)
- Baud Rate vs. Bit Rate in Asynchronous Communication (UART)
  - Discrete voltage levels in digital signals and ADC resolution (3-bit example vs. 12-bit STM32 ADC)
  - Signal elements vs. data elements; baud ratio
  - Why synchronization uses signal rate (baud rate), not bit rate
  - Application to UART (asynchronous, no clock line)
- Analog Sensor Interfacing: TMP36 Temperature Sensor
  - Specifications: operating range (-40 °C to 125 °C), output voltage (0.1 V to 1.75 V), 3 pins
  - Internal principle (temperature-dependent resistance / voltage divider)
  - Linear operating equation ($T = 100V - 50$)
- Worked Examples and Hardware/Software Flow
  - Example 1: Backtracking temperature from a 12-bit ADC reading (869 at 3.3 V)
  - Hardware wiring to STM32 Blue Pill (`PA0`, `3.3V`, `GND`) and `analogRead` flow
  - Application: Temperature-controlled RGB LED (comparing ADC integers in code)
  - Example 2: 10-bit ADC (5 V, $T = 20V$) reading conversion (ADC = 512)
  - Example 3: Finding the 10-bit ADC threshold for $30^\circ\text{C}$ ($T = 20V$, 5 V)
- General Pattern for All Analog Sensors

## Detailed Notes

### 1. Recap: Analog I/O and Potentiometer on STM32
- STM32 can read analog input, but cannot output true analog voltage directly; analog output is simulated using PWM.
- In the lab, analog input voltages can be supplied in two ways:
  1. Using an **analog sensor** (most physical sensors output analog signals).
  2. Using a **potentiometer** to manually vary an analog voltage.
- In STM32, $0\text{ V}$ represents logic low and $3.3\text{ V}$ represents logic high. A potentiometer can produce any continuous intermediate voltage between $0\text{ V}$ and $3.3\text{ V}$.

### 2. Baud Rate vs. Bit Rate in Asynchronous Communication (UART)
- **Digital Signals and ADC Levels**:
  - A digital signal consists of discrete voltage levels (simplest case: 2 levels, high and low; multi-level signals can have more levels, such as 8 levels).
  - An ADC converts an analog signal into a digital number with a fixed number of discrete levels.
  - STM32's ADC has 12-bit resolution, giving $2^{12} = 4096$ discrete levels, where each level represents a 12-bit binary value. (Teacher initially misspoke "12 levels" and immediately corrected to $2^{12} = 4096$ levels.)
  - For a 3-bit ADC example, there are $2^3 = 8$ discrete voltage levels (for example, $0\text{ V} \to 000$, $1\text{ V} \to 001$, $2\text{ V} \to 010$, and so on).
- **Signal Elements vs. Data Elements**:
  - **Signal element**: each discrete voltage level transmitted on the medium.
  - **Data element**: the fundamental unit of binary data (`0` or `1`).
  - **Baud ratio**: the number of data elements carried per signal element:
    $$\text{Baud ratio} = \frac{\text{Data elements}}{\text{Signal element}}$$
  - In the 8-level (3-bit) signal, each signal element carries 3 bits, so the baud ratio is $3$.
- **Why Synchronization Uses Baud Rate (Signal Rate) Instead of Bit Rate**:
  - Physically, a sender transmits one voltage level (signal element) at a time (for instance, $1\text{ V}$, then $0\text{ V}$, then $2\text{ V}$) and the receiver samples those voltage levels. You cannot transmit two voltage levels simultaneously or send a fraction of a voltage level.
  - **Counterexample**:
    - With 8 voltage levels (3 bits per signal element), transmitting at $3\text{ bits/s}$ corresponds to 1 signal element per second.
    - If the signal scheme changes to 4 voltage levels (2 bits per signal element), achieving $3\text{ bits/s}$ would require transmitting $1.5$ signal elements per second. This is impossible: sending $0\text{ V}$ yields `00` and $1\text{ V}$ yields `01`; you cannot send half a level to transmit `001`.
  - Therefore, sender and receiver synchronize on the **signal rate** (number of voltage levels / signal elements transmitted per second), which is called the **baud rate**.
- **UART (Universal Asynchronous Receiver Transmitter)**:
  - Because UART is **asynchronous**, there is **no shared clock line** between sender and receiver to synchronize sampling.
  - Both sides must agree in advance on the same **baud rate** so the receiver samples the incoming signal at the same rate the sender transmits signal elements.

### 3. Analog Sensor Interfacing: TMP36 Temperature Sensor
- **Specifications**:
  - Operating temperature domain: $-40^\circ\text{C}$ to $+125^\circ\text{C}$.
  - Output voltage range: $0.1\text{ V}$ (at $-40^\circ\text{C}$) to $1.75\text{ V}$ (at $+125^\circ\text{C}$).
  - **3 Pins**:
    1. **Power ($V_{CC}$)**: powers the chip (for example, $3.3\text{ V}$ from Blue Pill).
    2. **Ground ($\text{GND}$)**: ground reference.
    3. **Output ($V_{\text{out}}$)**: outputs the analog voltage corresponding to temperature.
- **Internal Working Principle**:
  - Inside the sensor, a temperature-sensitive resistive element changes its resistance as temperature changes. Using a voltage divider between power and ground, this produces a linearly varying output voltage at the output pin.
- **Linear Operating Equation**:
  - Plotting temperature ($T$) and output voltage ($V$) gives a straight line ($y = mx + c$).
  - For the TMP36:
    $$T = 100V - 50$$
    (Check: at $V = 0.1\text{ V}$, $T = 100(0.1) - 50 = -40^\circ\text{C}$; at $V = 1.75\text{ V}$, $T = 100(1.75) - 50 = 125^\circ\text{C}$.)
  - Given any temperature in the operating domain, the output voltage can be computed (and vice versa).

### 4. Worked Examples and Hardware/Software Flow

#### Worked Example 1: Temperature from a 12-bit ADC Reading
- **Problem**: A TMP36 sensor is connected to an STM32 Blue Pill (12-bit ADC, $3.3\text{ V}$ reference). The `analogRead` ADC output is $869$. Find the temperature.
- **Hardware & Signal Flow**:
  - TMP36 Power pin $\to$ Blue Pill `3.3V`
  - TMP36 Ground pin $\to$ Blue Pill `GND`
  - TMP36 Output pin $\to$ Blue Pill `PA0` (an ADC-supported pin)
  - Flow: Ambient temperature $\to$ TMP36 outputs analog voltage $\to$ `PA0` reads analog voltage $\to$ 12-bit ADC converts it to an integer (`analogRead` returns `869`).
- **Solution (backtracking from ADC output to temperature)**:
  1. Convert ADC reading to analog voltage (12-bit ADC levels: $0$ to $4095$, total $2^{12} = 4096$ levels):
     $$V = \frac{869}{4095} \times 3.3\text{ V} \approx 0.7\text{ V}$$
     (Note: using $4096$ as the denominator also yields $\approx 0.7001\text{ V}$.)
  2. Convert voltage to temperature using $T = 100V - 50$:
     $$T = 100(0.7) - 50 = 20^\circ\text{C}$$

#### Application: Temperature-Controlled RGB LED
- **Goal**: Drive an RGB LED based on three temperature ranges:
  - Cold ($T < 20^\circ\text{C}$): Blue
  - Normal ($20^\circ\text{C} \le T \le 22^\circ\text{C}$): Green
  - Hot ($T > 22^\circ\text{C}$): Red
- **Key Programming Concept**:
  - You cannot write `if (temperature < 20)` directly on the sensor reading because the sensor gives an analog voltage, and `analogRead` gives a digital integer (not degrees Celsius).
  - Instead, pre-compute the ADC value corresponding to each threshold temperature (or convert the ADC reading back to voltage and temperature in code). For example, if a threshold corresponds to an ADC value (the teacher gave an illustrative number `700` on the fly; note: for $20^\circ\text{C}$ on TMP36 at $3.3\text{ V}$, the actual 12-bit ADC value is $\approx 869$), the code checks `if (adc_output < threshold)` to turn on the corresponding LED.
  - The full code is on the lecture slide and will be executed in the lab; mapping functions (`map`) will be discussed in a later class.

#### Worked Example 2: 10-bit ADC Reading to Temperature ($T = 20V$)
- **Problem**: An analog temperature sensor has the linear equation $T = 20V$ and is connected to a $5\text{ V}$ system with a 10-bit ADC ($2^{10} = 1024$ levels, $0$ to $1023$). If the ADC output is $512$, what is the temperature?
- **Solution**:
  1. Convert ADC output to voltage:
     $$V = \frac{512}{1024} \times 5\text{ V} = 2.5\text{ V} \quad \left(\text{or } \frac{512}{1023} \times 5 \approx 2.502\text{ V}\right)$$
  2. Convert voltage to temperature:
     $$T = 20 \times 2.5 = 50^\circ\text{C}$$

#### Worked Example 3: Finding the ADC Threshold for $30^\circ\text{C}$ ($T = 20V$)
- **Problem**: Using the same setup ($T = 20V$, $5\text{ V}$ reference, 10-bit ADC with max reading $1023$), we want a program that outputs one signal when temperature is above $30^\circ\text{C}$ and another when it is below $30^\circ\text{C}$. What ADC value should the `if` condition compare against?
- **Solution**:
  1. Find the voltage at $T = 30^\circ\text{C}$:
     $$30 = 20V \implies V = \frac{30}{20} = 1.5\text{ V}$$
  2. Convert voltage to 10-bit ADC value:
     $$\text{ADC} = \frac{1.5}{5} \times 1023 = 306.9 \approx 307$$
  - So the program checks whether the ADC reading is above or below $307$.

### 5. General Pattern for All Analog Sensors
Every analog sensor follows the exact same interfacing flow:
$$\text{Physical Parameter} \xrightarrow{\text{Analog Sensor}} \text{Analog Voltage} \xrightarrow{\text{ADC Pin}} \text{Digital Integer (used in code)}$$

## Exam / Important Points
- Understand **why** baud rate (signal rate) is used for UART synchronization instead of bit rate, and be ready to explain using signal elements vs. data elements.
- Do not just memorize formulas for ADC problems; understand the **circuit connection** (`3.3V`, `GND`, `PA0`) and the full conversion chain (Temperature $\leftrightarrow$ Analog Voltage $\leftrightarrow$ ADC Integer).
- Remember that `analogRead` returns an integer proportional to voltage, not a physical unit like $^\circ\text{C}$; threshold comparisons in code must use the corresponding ADC integer (or explicitly convert the integer back to voltage and temperature).
- Check the ADC bit resolution ($10$-bit = $0\text{--}1023$, $12$-bit = $0\text{--}4095$), reference voltage ($3.3\text{ V}$ vs. $5\text{ V}$), and sensor equation carefully in each problem.

## Announcements & Logistics
- Students will implement the TMP36 RGB LED program in the lab.
- Mapping functions (`map`) will be covered in an upcoming class.

## Open Questions / Unclear Parts
- **08:23 - 08:30**: A student asked whether synchronous communication requires a baud rate; the teacher acknowledged briefly without giving a detailed explanation in the recording.
- **10:55 - 12:34**: Approximately 95 seconds of off-topic casual chatter among students near the microphone while the teacher paused before writing the linear equation on the board.
- **26:50 - 27:25**: The exact wording of the third problem on the slide was not read verbatim, but all parameters ($T = 20V$, $30^\circ\text{C}$ threshold, $5\text{ V}$ reference, 10-bit ADC) were clearly stated during the class discussion and confirmed by the verified answer ($307$).
