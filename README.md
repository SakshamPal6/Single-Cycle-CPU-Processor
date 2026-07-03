# Single Cycle CPU Processor

Educational 16-bit processor design written in SystemVerilog. The project models a small processor core with a fetch/decode/execute control flow, general-purpose registers, arithmetic and logical instructions, data memory access, conditional branching, and halt support.

## Project Contents

| Path | Description |
| --- | --- |
| `Processor_simple_design.sv` | Main processor RTL, including the `Processor_top` wrapper and processor core. |
| `Processor_simple_tb.sv` | Simple simulation testbench that drives clock/reset and runs the loaded program. |
| `inst_mem.mem` | Binary instruction memory image loaded by `$readmemb`. |
| `instruction_mem.v` | Duplicate/example instruction memory contents in Verilog-style text form. |
| `waveform+schematic+console+LUTs/` | Captured waveform, schematic, utilization, and power screenshots. |
| `docs/architecture.md` | Processor structure and execution flow. |
| `docs/instruction-set.md` | Instruction encoding and supported operations. |
| `docs/simulation.md` | How to simulate and inspect the design. |

## Features

- 32 general-purpose 16-bit registers: `GPR[0]` through `GPR[31]`
- 16-bit data input bus `din` and output bus `dout`
- 16-word instruction memory with 32-bit instructions
- 16-word data memory with 16-bit data entries
- Arithmetic operations: move, add, subtract, multiply
- Logical operations: OR, AND, XOR, XNOR, NAND, NOR, NOT
- Memory operations: store from register, store from input bus, send memory to output bus, load memory to register
- Conditional and unconditional jump instructions
- Condition flags: sign, zero, overflow, carry
- Halt instruction

## Top-Level Interface

```systemverilog
module Processor_top (
  input        clk,
  input        sys_rst,
  input [15:0] din,
  output reg [15:0] dout
);
```

`Processor_top` instantiates the internal `top` processor module. The reset signal returns the processor to the idle state and restarts program execution from address `0`.

## Quick Start

1. Open the project in Vivado, ModelSim, Questa, or another SystemVerilog-capable simulator.
2. Add these source files:
   - `Processor_simple_design.sv`
   - `Processor_simple_tb.sv`
   - `inst_mem.mem`
3. Keep `inst_mem.mem` in the simulator working directory so `$readmemb("inst_mem.mem", inst_mem);` can load it.
4. Run the `tb` testbench.
5. Inspect internal signals such as `PC`, `IR`, `GPR`, `SGPR`, `state`, and the condition flags.

## Current Program Image

The included `inst_mem.mem` program demonstrates immediate moves, multiplication, bitwise AND, conditional jump behavior, another move, and halt. See [docs/instruction-set.md](docs/instruction-set.md) for the instruction encoding.

## Documentation

- [Architecture](docs/architecture.md)
- [Instruction Set](docs/instruction-set.md)
- [Simulation Guide](docs/simulation.md)

## Notes

- The instruction memory depth is currently 16 entries, so branch targets and program addresses should stay within `0` to `15`.
- The data memory depth is also 16 entries.
- The design uses behavioral tasks for instruction execution and flag updates, making it useful for learning and simulation.
- Synthesis screenshots are included in `waveform+schematic+console+LUTs/`.

