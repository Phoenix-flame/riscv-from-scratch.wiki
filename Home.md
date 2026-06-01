# RISC-V From Scratch

Build a working **RV32I RISC-V processor and small SoC in Verilog**, step by step.

This wiki documents the full journey from simple digital blocks to a complete single-cycle CPU that can run real RISC-V machine code, execute small assembly/C programs, expose memory-mapped peripherals, and finally target an FPGA board.

The goal is not only to make the CPU work, but to understand **why every wire exists**.

---

## What this project builds

By the end of the tutorial, you will have a small but real RISC-V system with:

- A single-cycle **RV32I CPU**
- 32 general-purpose registers
- Instruction and data memory
- Immediate generator and control unit
- ALU, branches, jumps, loads, and stores
- Self-checking Verilog testbenches
- Waveform debugging with GTKWave
- Assembly programs running on the CPU
- Basic C support without a full operating system
- Memory-mapped peripherals such as UART and timer
- Initialized `.data` support for strings and arrays
- A tiny freestanding `printf`/`snprintf`
- FPGA-oriented top module for Zynq

---

## Who this is for

This wiki is useful if you want to:

- Learn how a CPU works internally
- Understand RISC-V beyond assembly syntax
- Practice Verilog with a real hardware project
- Build a CPU from small tested modules
- Run bare-metal assembly or C on your own processor
- Move from simulation toward FPGA hardware

You do not need to be a CPU expert. The project starts from the basic building blocks and grows gradually.

---

## Architecture at a glance

The CPU follows a simple **single-cycle** design.

Every instruction does the full fetch → decode → execute → memory → write-back flow in one clock cycle. This is not the fastest architecture, but it is one of the clearest ways to understand how an instruction becomes hardware behavior.

Main blocks:

```text
PC
 │
 ▼
Instruction Memory
 │
 ▼
Control Unit ───► Immediate Generator
 │
 ▼
Register File ──► ALU ──► Data Memory
      ▲                    │
      └──── Write Back ◄───┘