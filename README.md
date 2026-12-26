# Digital logic circuits

I built a one-bit **half subtractor** and a **half adder** on breadboards. Both use XOR for the first output. The second output tells them apart.

| A | B | Difference (A − B) | Borrow | Sum (A + B) | Carry |
|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 |
| 0 | 1 | 1 | 1 | 1 | 0 |
| 1 | 0 | 1 | 0 | 1 | 0 |
| 1 | 1 | 0 | 0 | 0 | 1 |

## Half subtractor

I drew the gate schematic, modeled the wiring in Tinkercad and built the circuit on a breadboard with switch inputs and two LED outputs.

![Half subtractor on a breadboard with the green LED lit](images/subtractor-green.jpg)

[Second switch setting](images/subtractor-alternate.jpg) · [Side view of the wiring](images/subtractor-side.jpg)

### How the circuit works

My handwritten notes cover all four cases of A − B. The input order matters. Both 0 − 1 and 1 − 0 give a difference bit of 1, but only 0 − 1 requires a borrow from the next bit.

- Difference = A XOR B
- Borrow = (NOT A) AND B

![Half-subtractor schematic showing XOR for difference and an inverter feeding AND for borrow](images/subtractor-schematic.png)

The [Tinkercad breadboard layout](images/subtractor-tinkercad.png) shows a 74HC04 inverter, a 74HC86 XOR gate and a 74HC08 AND gate. The XOR gate takes A and B directly. Only the borrow path inverts A before combining it with B.

<details>
<summary>View my handwritten half-subtractor truth table and calculations</summary>

![Handwritten half-subtractor equations and four worked cases](images/half-subtractor.png)

</details>

## Half adder

I built a one-bit half adder on a breadboard using 74LS86 XOR and 74LS08 AND gates. I tested all four input combinations on the adder and on four individual logic gates. All 24 recorded output values matched their expected truth tables.

| Sum indicator (green) | Carry indicator (red) |
| --- | --- |
| ![Half adder with the green sum LED lit](images/sum.jpg) | ![Half adder with the red carry LED lit](images/carry.jpg) |

Both gates share inputs A and B. The XOR gate drives the green LED when exactly one input is high. The AND gate drives the red LED when both inputs are high. Reading the LEDs in **carry, sum** order gives the two-bit result. For example, 1 + 1 produces binary 10, so only the red LED lights up.

## Bench measurements for the half adder and individual gates

I changed the switch positions and recorded the LED states for each input pair. Pull-up resistors held the inputs high when the switches were open.

| A | B | AND | XOR | NAND | NOR | Sum | Carry |
|---|---|-----|-----|------|-----|-----|-------|
| 0 | 0 | 0 | 0 | 1 | 1 | 0 | 0 |
| 0 | 1 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 0 | 1 | 0 |
| 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 |

[Download the measured truth tables as CSV](data/measurements.csv) · [View the single-gate test setup](images/gate.jpg)

### Wiring detail

When switching to the 74LS02 NOR gate, I had to move the jumper wires. On the first gate of the 74LS08, 74LS86 and 74LS00, pins 1 and 2 are inputs and pin 3 is the output. On the 74LS02, pins 2 and 3 are inputs and pin 1 is the output.
