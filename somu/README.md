# 16:1 Multiplexer Using Verilog

## 📌 Project Overview

A **16:1 Multiplexer (MUX)** is a combinational digital circuit that selects one input from 16 input signals and sends the selected signal to a single output.

This project implements a 16:1 Multiplexer using **Verilog HDL**.

## 🎯 Objective

To design and simulate a 16:1 Multiplexer using Verilog HDL.

## 🔌 Inputs

| Input |    Size | Description           |
| ----- | ------: | --------------------- |
| `I`   | 16 bits | Sixteen input signals |
| `S`   |  4 bits | Four select lines     |

## 💡 Output

| Output |  Size | Description     |
| ------ | ----: | --------------- |
| `Y`    | 1 bit | Selected output |

## ⚙️ Working Principle

The four select lines `S3`, `S2`, `S1`, and `S0` select one of the 16 input signals.

```text
0000 → I0
0001 → I1
0010 → I2
0011 → I3
0100 → I4
0101 → I5
0110 → I6
0111 → I7
1000 → I8
1001 → I9
1010 → I10
1011 → I11
1100 → I12
1101 → I13
1110 → I14
1111 → I15
```

## 📊 Truth Table

| S3 | S2 | S1 | S0 | Selected Input |
| -: | -: | -: | -: | -------------- |
|  0 |  0 |  0 |  0 | I0             |
|  0 |  0 |  0 |  1 | I1             |
|  0 |  0 |  1 |  0 | I2             |
|  0 |  0 |  1 |  1 | I3             |
|  0 |  1 |  0 |  0 | I4             |
|  0 |  1 |  0 |  1 | I5             |
|  0 |  1 |  1 |  0 | I6             |
|  0 |  1 |  1 |  1 | I7             |
|  1 |  0 |  0 |  0 | I8             |
|  1 |  0 |  0 |  1 | I9             |
|  1 |  0 |  1 |  0 | I10            |
|  1 |  0 |  1 |  1 | I11            |
|  1 |  1 |  0 |  0 | I12            |
|  1 |  1 |  0 |  1 | I13            |
|  1 |  1 |  1 |  0 | I14            |
|  1 |  1 |  1 |  1 | I15            |

## 🧪 Simulation

The testbench uses the following input pattern:

```text
I = 1010101010101010
```

Expected output:

```text
S=0000 → Y=0
S=0001 → Y=1
S=0010 → Y=0
S=0011 → Y=1
S=0100 → Y=0
S=0101 → Y=1
S=0110 → Y=0
S=0111 → Y=1
S=1000 → Y=0
S=1001 → Y=1
S=1010 → Y=0
S=1011 → Y=1
S=1100 → Y=0
S=1101 → Y=1
S=1110 → Y=0
S=1111 → Y=1
```

## 📁 Project Structure

```text
16-to-1-Multiplexer-Verilog/
│
├── mux_16to1.v
├── tb_mux_16to1.v
└── README.md
```

## 🛠️ Tools Required

* Verilog HDL
* Icarus Verilog
* GTKWave
* ModelSim or Vivado

## ▶️ Simulation Commands

### Compile

```bash
iverilog -o mux16_sim mux_16to1.v tb_mux_16to1.v
```

### Run

```bash
vvp mux16_sim
```

## 📚 Concepts Used

* Multiplexer
* Combinational logic
* Select lines
* Case statement
* Verilog HDL
* Testbench
* Simulation

## 🚀 Applications

* Data selection
* Digital communication
* Processor design
* Signal routing
* Control systems
* Digital electronics

## 🏁 Conclusion

The 16:1 Multiplexer successfully selects one of 16 input signals according to the four select lines. This project demonstrates combinational circuit design and simulation using Verilog HDL.
