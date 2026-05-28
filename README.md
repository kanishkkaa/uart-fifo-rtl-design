# uart-fifo-rtl-design
UART communication system with FIFO buffer designed in Verilog/SystemVerilog and verified using simulation-based testbenches.

# Overview
This project implements a UART (Universal Asynchronous Receiver Transmitter) communication system integrated with a FIFO (First-In First-Out) buffer using Verilog/SystemVerilog.

The design supports reliable asynchronous serial communication and demonstrates RTL design, simulation, and waveform-based verification techniques commonly used in VLSI digital design flows.

# Architecture
The project consists of the following modules:
- UART Transmitter (TX)
- UART Receiver (RX)
- FIFO Buffer
- Top-Level Integration Module
- SystemVerilog Testbench

# Project Structure
uart-fifo-rtl-design/
│
├── rtl/
│ ├── uart_tx.v
│ ├── uart_rx.v
│ ├── fifo.v
│
├── tb/
│ ├── uart_tb.sv
│
├── sim/
│ ├── run.do
│
├── docs/
│ ├── block_diagram.png
│
├── results/
│ ├── waveform.png
│
└── README.md

# Features
- 8-bit UART communication
- Start and stop bit handling
- FIFO-based data buffering
- Modular RTL architecture
- Simulation-based functional verification
- Waveform validation

# Verification
The design is verified using a SystemVerilog testbench with directed test cases.

# Verification Checks
- UART transmission correctness
- UART reception correctness
- FIFO full and empty conditions
- Data integrity validation

# Simulation Results
Simulation waveforms confirm:
- Correct UART TX/RX operation
- Successful FIFO buffering
- Error-free serial communication

# Tools Used
- Verilog / SystemVerilog
- ModelSim / QuestaSim
- GTKWave / Vivado Simulator

# Learning Outcomes
This project helped in understanding:
- RTL design methodology
- UART protocol implementation
- FIFO design concepts
- Simulation and debugging
- Digital verification flow

# Author
Kanishka Rathaur 
VLSI RTL Design & Verification Enthusiast
