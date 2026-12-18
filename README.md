# Verilog HDL Fundamentals – AND Gate

## 1. Aim
To understand the basics of Verilog HDL by designing and simulating a simple AND gate.

## 2. Tools Used
- **Platform:** EDA Playground
- **Language:** Verilog HDL
- **Simulator:** Icarus Verilog 12.0

## 3. Design Description
An AND gate is a basic digital logic gate. Its output is HIGH (1) only when both inputs are HIGH (1).

## 4. Verilog Design
The AND gate was implemented using the continuous assignment statement `assign`.

**Design file:** `and_gate.v`

## 5. Testbench
A testbench was created to apply all four possible input combinations and observe the output.

**Testbench file:** `testbench.v`

## 6. Truth Table

| Input A | Input B | Output Y |
|---|---|---|
| 0 | 0 | 0 |
| 0 | 1 | 0 |
| 1 | 0 | 0 |
| 1 | 1 | 1 |

## 7. Simulation Result
The design was simulated using Icarus Verilog on EDA Playground. The simulation completed successfully, and the observed output matched the expected AND gate truth table.

## 8. Conclusion
Successfully designed and simulated an AND gate using Verilog HDL. This experiment introduced basic Verilog module structure, input and output declarations, continuous assignments, and testbench-based verification.
