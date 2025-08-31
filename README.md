# Verilog AND Gate Project

This project demonstrates a simple AND gate implemented in Verilog, along with its testbench and simulation outputs.

## Files

- `and_gate.v`: Verilog source code for the AND gate module.
- `and_gate_tb.v`: Testbench for simulating the AND gate.
- `and_gate.out`: Output file from simulation (may contain results or logs).
- `and_gate.vcd`: Value Change Dump file for waveform analysis.

## How to Run Simulation

1. **Compile the Verilog files** using a simulator such as Icarus Verilog:
   ```sh
   iverilog -o and_gate.out and_gate.v and_gate_tb.v
   ```
2. **Run the simulation**:
   ```sh
   vvp and_gate.out
   ```
3. **View the waveform** (optional):
   - Open `and_gate.vcd` in a waveform viewer like GTKWave:
     ```sh
     gtkwave and_gate.vcd
     ```

## Description

- The AND gate module takes two inputs and produces an output that is the logical AND of the inputs.
- The testbench applies different input combinations and verifies the output.

## Requirements

- Verilog simulator (e.g., Icarus Verilog)
- Optional: GTKWave for waveform viewing

## Author

- Your Name

---
Feel free to modify this README to add more details or instructions as needed.
