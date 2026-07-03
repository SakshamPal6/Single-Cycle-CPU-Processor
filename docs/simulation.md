# Simulation Guide

## Required Files

Add these files to the simulator project:

- `Processor_simple_design.sv`
- `Processor_simple_tb.sv`
- `inst_mem.mem`

The testbench module name is `tb`.

## Running in a GUI Simulator

1. Create a new simulation project.
2. Add `Processor_simple_design.sv` and `Processor_simple_tb.sv` as simulation sources.
3. Ensure `inst_mem.mem` is copied to the simulation run directory.
4. Set `tb` as the simulation top.
5. Run the simulation for at least `800 ns`.

The provided testbench generates a clock with a `10 ns` period, asserts reset for five positive clock edges, then allows the program to execute.

## Useful Signals to Inspect

| Signal | Meaning |
| --- | --- |
| `dut.t1.PC` | Program counter. |
| `dut.t1.IR` | Current instruction. |
| `dut.t1.state` | FSM state. |
| `dut.t1.GPR` | Register file. |
| `dut.t1.SGPR` | Multiply high-result register. |
| `dut.t1.sign` | Sign flag. |
| `dut.t1.zero` | Zero flag. |
| `dut.t1.overflow` | Overflow flag. |
| `dut.t1.carry` | Carry flag. |
| `dout` | Processor output bus. |

## Included Results

The `waveform+schematic+console+LUTs/` directory contains saved screenshots for:

- Simulation waveforms
- Schematic views
- Utilization report
- Power consumption report

These files are useful when presenting or reviewing the project without reopening the full simulator environment.

## Common Issue

If the simulator reports that `inst_mem.mem` cannot be opened, copy the file into the simulator working directory or configure the simulator to run from the project root.

