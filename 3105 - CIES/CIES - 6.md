---
course: "CSE 3105: Computer Interfacing and Embedded Systems (CIES)"
class: "CIES - 6"
duration: "46:41"
---
# CIES - 6: External LED Blink, ADC Mapping, PWM, Pull-Up/Pull-Down Inputs, and Button Debouncing

## Overview
Subject check: CIES (high; covers STM32 Blue Pill Arduino programming for external GPIO LEDs, ADC resolution/voltage mapping, PWM analog simulation, pull-up/pull-down digital inputs, button debouncing, and 8 mA GPIO limits requiring motor drivers)

Continuity: Recaps prior coverage of STM32 Blue Pill I/O capabilities (digital I/O, analog input via the 10 ADC-capable pins `PA0` to `PA7`, `PB0`, `PB1`, 3.3 V max / ~8 mA GPIO limits, and controlling the active-low onboard `PC13` LED in Arduino code from an earlier class/lab). Announces verifying the external LED blink, PWM LED fading, and debouncing code in the upcoming lab (mentioned as tomorrow's lab).

This lecture bridges basic Arduino-style digital output on the STM32 Blue Pill with analog input scaling, simulated analog output via PWM, and reliable digital input handling. It covers how to drive an external active-high LED, map ADC voltages in 12-bit mode, modulate duty cycles with PWM, prevent floating inputs using internal pull-up/pull-down resistors, and handle mechanical switch bouncing in software.

## Topic Map
- **Recap & Course Approach**
  - STM32 I/O capabilities (digital I/O, analog input; no true analog output)
  - Using Arduino C before bare-metal registers
  - Active-low internal LED (`PC13`) vs. external active-high LED (`PA0`)
- **Digital Output: External LED Blink**
  - Breadboard wiring (`PA0` -> resistor -> LED -> GND)
  - `pinMode(PA0, OUTPUT)` in `setup()` (execution on boot/reset)
  - `digitalWrite()` with `HIGH` / `LOW` in `loop()`
  - `delay(ms)` and `delayMicroseconds(us)`
- **Analog Input (ADC) Recap & Voltage Mapping**
  - 10 ADC pins (`PA0` to `PA7`, `PB0`, `PB1`)
  - Default input mode (why `pinMode()` was omitted in ADC code)
  - `analogReadResolution(12)` (range 0 to 4095 for 0 to 3.3 V)
  - Worked example: mapping 1.56 V to an ADC integer
- **Simulated Analog Output: PWM (Pulse Width Modulation)**
  - Why Blue Pill cannot output intermediate voltages directly (no DAC)
  - Square-wave definitions: cycle, period ($T$), frequency ($f$), duty cycle
  - Human persistence of vision (~100 ms latency) and high-frequency averaging (1 MHz / 1 kHz)
  - PWM pin restrictions, `analogWriteResolution()`, and `analogWrite()`
  - Worked examples: 12-bit 50% duty cycle and 8-bit 25% duty cycle
- **Digital Input & Floating Input Problem**
  - Default `INPUT` mode (floating state between 0 V and 3.3 V)
  - Pull-up resistor circuit (resistor to VCC, switch to GND; inverted logic)
  - Pull-down resistor circuit (switch to VCC, resistor to GND; normal logic)
  - STM32 internal multiplexer and `INPUT_PULLUP` / `INPUT_PULLDOWN`
- **Button Bouncing & Software Debouncing**
  - Mechanical contact bounce vs. 72 MHz CPU sampling (~70–72 million instructions/sec)
  - Software debouncing (read -> short 5–10 ms delay -> re-read and verify)
  - Edge/transition detection using `last` and `current` states
- **GPIO Current Limits & Motor Drivers (Q&A)**
  - ~8 mA per-pin limit across all GPIO/PWM pins
  - Motor startup inrush current and using a motor driver
  - Clarification: PWM is still a digital signal

## Detailed Notes

### 1. Recap & Digital Output: External LED Blink
- **Programming framework**: The class uses the Arduino language (which is standard C under the hood, supporting `for`/`while` loops and `if-else`) on the STM32 Blue Pill before exploring internal registers later.
- **Onboard vs. external LED**:
  - Previous class/lab covered blinking the onboard LED on `PC13`, which is **active-low** (`HIGH` turns it OFF, `LOW` turns it ON).
  - An external LED wired from a GPIO pin to `GND` is **active-high** (`HIGH` turns it ON, `LOW` turns it OFF).
- **Breadboard wiring**:
  - Connect a GPIO pin (e.g., `PA0`) through a current-limiting resistor to the LED anode, and connect the LED cathode to `GND`. (Connecting directly to the 3.3 V power pin leaves the LED permanently ON with no software control.)
- **Arduino code structure**:
  - `setup()`: Runs once when code is first uploaded/powered on, or when the reset button is pressed.
  - Because GPIO pins default to **input mode**, output pins must be configured explicitly:
    ```cpp
    void setup() {
      pinMode(PA0, OUTPUT);
    }
    ```
  - `loop()`: Runs repeatedly forever. To blink 1 second ON and 1 second OFF:
    ```cpp
    void loop() {
      digitalWrite(PA0, HIGH);
      delay(1000);
      digitalWrite(PA0, LOW);
      delay(1000);
    }
    ```
  - **Why `delay()` is required**: Without `delay(1000)`, the microcontroller executes `HIGH` followed immediately by `LOW` so fast that the transitions are invisible and the LED appears continuously lit. Both `HIGH` and `LOW` need a `delay(1000)` so the LED stays ON for 1 second and OFF for 1 second.
  - **Timing functions**:
    - `delay(ms)`: Pauses execution for `ms` milliseconds (`1000` = 1 second).
    - `delayMicroseconds(us)`: Pauses execution for `us` microseconds.

### 2. Analog Input (ADC) Review & Voltage Mapping
- **Supported pins**: Exactly 10 pins on the Blue Pill support ADC: `PA0` through `PA7`, `PB0`, and `PB1`. Analog sensors (e.g., a temperature sensor) must be connected to one of these pins.
- **Default mode**: Because all GPIO pins default to input mode, `pinMode()` was not required in the earlier ADC examples.
- **Resolution & Voltage Range**:
  - Set using `analogReadResolution(bits)`. For 12-bit resolution (`analogReadResolution(12)`), the range is $0$ to $2^{12} - 1 = 4095$.
  - On STM32 Blue Pill, pin voltages range from $0\text{ V}$ to $3.3\text{ V}$ (clarifying that a 0 to 5 V example in an earlier slide was only illustrative).
  - $0\text{ V}$ maps to $0$, and $3.3\text{ V}$ maps to $4095$.
- **Worked Example (1.56 V input in 12-bit mode)**:
  - Using unitary scaling:
    - $3.3\text{ V} \rightarrow 4095$
    - $1\text{ V} \rightarrow \frac{4095}{3.3}$
    - $1.56\text{ V} \rightarrow \frac{4095 \times 1.56}{3.3} \approx 1935.82$
  - The ADC converts/truncates this to an integer (approx. 1935 or 1936).
  - Application idea: Divide the $0\text{–}4095$ range into four groups to control four discrete stages (such as opening a motorized curtain to 25%, 50%, 75%, or 100%).

### 3. Simulated Analog Output via PWM (Pulse Width Modulation)
- **Limitation**: STM32 Blue Pill GPIO pins do not have a Digital-to-Analog Converter (DAC), so a pin can only output $0\text{ V}$ (`LOW`) or $3.3\text{ V}$ (`HIGH`). It cannot directly output an intermediate analog voltage like $1.56\text{ V}$ or $1.65\text{ V}$ to run an LED at half brightness.
- **Core Idea**: Modulate the width of digital pulses ("Pulse Width Modulation") at a high frequency so that a human eye (or slower load) averages the ON/OFF time and perceives an analog-like intermediate level.
- **Waveform Definitions**:
  - One **cycle** = one `HIGH` pulse + one `LOW` interval.
  - **Period ($T$)**: Duration of one cycle.
  - **Frequency ($f$)**: Cycles per second ($f = 1/T$).
  - **Duty Cycle**: Fraction/percentage of the cycle time spent `HIGH`:
    $$\text{Duty Cycle} = \frac{\text{Time}_{\text{HIGH}}}{T_{\text{total}}} \times 100\%$$
- **Frequency & Visual Perception**:
  - At $f = 1\text{ Hz}$ ($T = 1\text{ s}$) with 50% duty cycle ($0.5\text{ s}$ HIGH, $0.5\text{ s}$ LOW), the LED visibly blinks ON for 500 ms and OFF for 500 ms.
  - Human vision/brain processing takes roughly **100 ms** to register visual changes. If the frequency is raised (e.g., $1\text{ MHz}$, where $T = 1\ \mu\text{s}$, $0.5\ \mu\text{s}$ HIGH and $0.5\ \mu\text{s}$ LOW), the eye cannot see the blinking and perceives the LED at **50% brightness**.
  - Changing the pulse width to $0.4\ \mu\text{s}$ HIGH and $0.6\ \mu\text{s}$ LOW (out of $1\ \mu\text{s}$) gives a **40% duty cycle**, perceived as ~40% brightness.
- **Code & Pin Selection**:
  - Only specific hardware-supported pins can output PWM (e.g., `PB0`, `PA0`, `PA1`; check the Blue Pill pinout list).
  - By default, STM32 Arduino PWM runs at around **1 kHz**.
  - `analogWriteResolution(bits)` sets the maximum count ($2^{\text{bits}} - 1$); `analogWrite(pin, value)` outputs a PWM signal with duty cycle $\frac{\text{value}}{2^{\text{bits}} - 1}$.
  - **Worked Example 1 (12-bit, 50% duty cycle on `PB0`)**:
    - With `analogWriteResolution(12)`, range is $0\text{–}4095$.
    - Half of 4095 is ~2047 (or 2048): `analogWrite(PB0, 2047);`
    - Note: With a true DAC, 2047/4095 would output half of 3.3 V (teacher said ~1.56 V; note: 50% of 3.3 V is 1.65 V). Without a DAC, the pin generates a PWM square wave with duty cycle $2047/4095 \approx 50\%$.
  - **Worked Example 2 (8-bit, 25% duty cycle)**:
    - With `analogWriteResolution(8)`, max value is $2^8 - 1 = 255$.
    - $25\%$ of $255$ is $63.75 \approx 64$.
    - Pass `64` directly to `analogWrite(PB0, 64);` (do not pass `64/255`).

### 4. Digital Input, Floating Inputs, and Pull-Up / Pull-Down Resistors
- **Floating Input Problem**:
  - Suppose `PA0` is in default `INPUT` mode and connected to a pushbutton whose other leg goes to `GND`.
  - When pressed, `PA0` connects to `GND` and reads $0\text{ V}$ (`LOW`).
  - When released (open), `PA0` is connected to nothing ("floating"). Ambient noise causes its voltage to drift randomly anywhere between $0\text{ V}$ and $3.3\text{ V}$ (reading 1 V, 2 V, 0 V unpredictably).
- **Two Resistor Configurations**:
  1. **Pull-Up Resistor**:
     - Connect `PA0` to `VCC` (3.3 V) through a resistor, and connect the switch between `PA0` and `GND`.
     - The resistor prevents a direct short circuit between `VCC` and `GND` when the button is pressed.
     - Unpressed: `PA0` is pulled up to `HIGH` (3.3 V).
     - Pressed: `PA0` connects directly to `GND` and reads `LOW` (0 V). (Logic is inverted relative to pressing.)
  2. **Pull-Down Resistor**:
     - Connect the switch between `VCC` (3.3 V) and `PA0`, and connect `PA0` to `GND` through a resistor.
     - Unpressed: `PA0` is pulled down to `LOW` (0 V).
     - Pressed: `PA0` connects directly to `VCC` and reads `HIGH` (3.3 V). (Matches intuitive active-high pressing.)
- **STM32 Internal Pull-Up / Pull-Down**:
  - The Blue Pill has internal pull-up and pull-down resistors selectable via an internal multiplexer, so external resistors are usually unnecessary.
  - Modes in `pinMode()`:
    - `pinMode(PA0, INPUT);` : Floating input (default).
    - `pinMode(PA0, INPUT_PULLUP);` : Enables internal pull-up resistor; wire the button between `PA0` and `GND`.
    - `pinMode(PA0, INPUT_PULLDOWN);` : Enables internal pull-down resistor; wire the button between `PA0` and `3.3 V` (`VCC`).

### 5. Button Bouncing and Software Debouncing
- **Toggle use case**: Pressing a button once turns an LED ON; pressing it again turns the LED OFF.
- **Physical cause of bouncing**:
  - Pushbuttons use a mechanical metal contact under the cap to bridge two pins. When pressed or released, the metal physically bounces briefly, making/breaking contact multiple times instead of a single clean transition.
  - Because the STM32 runs at **72 MHz** (~70–72 million instructions per second), the CPU samples the pin thousands of times during a single human button press and sees jagged `HIGH`/`LOW` oscillations ("bouncing").
- **Debouncing methods**:
  - Hardware debouncing (e.g., using a capacitor, briefly noted in response to a student) or software debouncing.
- **Software Debouncing Algorithm**:
  1. Read the pin state when a change is detected.
  2. Wait a short delay (e.g., `5 ms` or `10 ms`) for the mechanical bouncing to settle into a stable level.
  3. Read the pin state again and verify it matches/is stable before accepting it as the new input state.
- **Edge/Transition Detection (`last` vs. `current`)**:
  - Simply reading a steady `LOW` or `HIGH` would continuously toggle the LED while the button is held down.
  - Track both the previous state (`last`) and the debounced `current` state, and toggle the LED only on a transition (e.g., `last == LOW && current == HIGH`, or `HIGH` to `LOW` depending on wiring and whether toggling on press or release).

### 6. GPIO Current Limits & Motor Drivers (Q&A)
- **Can any load be connected directly to a PWM pin?**
  - **No.** All STM32 GPIO pins (whether used for PWM or normal digital output) have a maximum current capacity of **~8 mA**.
  - High-current loads such as motors cannot be powered directly from a pin. Inductive/coil motors also draw a startup inrush current several times higher than steady-state current (analogy given: a 75 W, 220 V ceiling fan draws low steady-state current, mentioned casually as a few milliamperes `(note: 75 W at 220 V is ~340 mA steady-state)`, but draws ~3 A instantaneously at startup).
- **Motor Driver Setup**:
  - Connect the STM32 GPIO/PWM pin to a **motor driver** input, and connect the motor to the motor driver's high-current output stage.
  - The Blue Pill provides only the low-current control/PWM signal; the motor driver switches the external power supply to drive the motor.
- **Key Clarification**: PWM itself is **not** a true analog signal; it is a digital signal (`0 V` / `3.3 V`) whose rapid switching simulates analog behavior.

## Exam / Important Points
- **GPIO defaults to `INPUT` (floating)**: Must call `pinMode(pin, OUTPUT)` before `digitalWrite()`, or `INPUT_PULLUP` / `INPUT_PULLDOWN` to avoid floating noise on switches.
- **Pin capabilities**:
  - ADC input works only on the 10 specific pins (`PA0` to `PA7`, `PB0`, `PB1`), with a 3.3 V maximum.
  - PWM output works only on specific PWM-capable pins (not all GPIO pins).
  - Never connect a motor or high-current load directly to any GPIO/PWM pin (~8 mA max; use a motor driver).
- **PWM is digital, not analog**: Remember that `analogWrite()` on STM32 Blue Pill produces a square wave toggling between 0 V and 3.3 V, not a true analog voltage.
- **Pull-up vs. Pull-down wiring & logic**:
  - `INPUT_PULLUP` -> default `HIGH`, button must go to `GND` (pressing gives `LOW`).
  - `INPUT_PULLDOWN` -> default `LOW`, button must go to `VCC` / 3.3 V (pressing gives `HIGH`).
  - Always include a resistor when building an external pull-up or pull-down circuit to avoid shorting `VCC` to `GND`.
- **`analogWrite()` argument**: Pass the integer count (e.g., `64` for 25% at 8-bit resolution where max is $2^8 - 1 = 255$), not a fraction like `64/255`.
- **Why debouncing & state tracking are needed**: A 72 MHz CPU reads mechanical contact bounces as multiple presses; use a short delay (5–10 ms) + re-read for debouncing, and compare `last` vs. `current` state to toggle once per press/release.

## Announcements & Logistics
- Students are asked to test and verify the external LED blink code, the PWM LED brightness-fading example (code provided in the lecture module/slides), and the button debouncing code in the lab (lab mentioned as taking place the next day).

## Open Questions / Unclear Parts
- **17:45**: Exact spoken value when students calculated the 12-bit ADC result for 1.56 V was slightly muffled in the room audio (around 1935–1940; mathematically $4095 \times 1.56 / 3.3 = 1935.82$).
- **30:10**: The teacher briefly referenced the LED fading example code on the slides/module (`"সুন্দর করে LED ফুল ব্রাইটনেসে যাবে দেন আস্তে আস্তে কমে আসবে"`), without writing its loop line-by-line on the board.
- **42:35**: The teacher pointed to the slide/handout for the exact debouncing helper function code rather than writing every line on the board, explaining the logic (`last`, `current`, delay, re-read) instead.
