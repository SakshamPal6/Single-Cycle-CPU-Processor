# Architecture

## Overview

The processor is an educational 16-bit design implemented in `Processor_simple_design.sv`. It contains a small instruction memory, data memory, register file, ALU-like instruction decoder, condition flags, and a finite state machine that controls instruction fetch and execution.

## Main Blocks

| Block | Description |
| --- | --- |
| `Processor_top` | Public top-level wrapper for the processor. |
| `top` | Main processor implementation. |
| `inst_mem[15:0]` | 16-entry program memory. Each entry is 32 bits. |
| `data_mem[15:0]` | 16-entry data memory. Each entry is 16 bits. |
| `GPR[31:0]` | 32 general-purpose 16-bit registers. |
| `SGPR` | Special 16-bit register used to store the upper 16 bits of multiplication results. |
| `IR` | 32-bit instruction register. |
| `PC` | Program counter. |
| Flags | `sign`, `zero`, `overflow`, and `carry`. |

## Execution Flow

The control FSM uses these states:

| State | Purpose |
| --- | --- |
| `idle` | Clears the instruction register and resets the program counter to `0`. |
| `fetch_inst` | Reads `inst_mem[PC]` into `IR`. |
| `dec_exec_inst` | Decodes and executes the instruction, then updates flags. |
| `delay_next_inst` | Inserts a short delay before advancing. |
| `next_inst` | Updates `PC` either sequentially or by jump target. |
| `sense_halt` | Continues execution or holds after a halt instruction. |

## Instruction Register Format

The instruction register is divided into fields using macros:

| Bits | Macro | Meaning |
| --- | --- | --- |
| `[31:27]` | `oper_type` | Opcode |
| `[26:22]` | `rdst` | Destination register |
| `[21:17]` | `rsrc1` | Source register 1 |
| `[16]` | `imm_mode` | Immediate/register operand select |
| `[15:11]` | `rsrc2` | Source register 2 when `imm_mode == 0` |
| `[15:0]` | `isrc` | Immediate value or memory/jump address |

For register-register instructions, bits `[15:11]` select the second source register and bits `[10:0]` are unused. For immediate, memory, and jump instructions, bits `[15:0]` are interpreted as immediate data or an address.

## Flag Behavior

Flags are updated after instruction execution:

| Flag | Behavior |
| --- | --- |
| `sign` | Uses `SGPR[15]` for multiply, otherwise uses the destination register sign bit. |
| `zero` | Checks the destination result; for multiply, checks both `GPR[rdst]` and `SGPR`. |
| `carry` | Set only for addition when a 17-bit temporary sum produces a carry out. |
| `overflow` | Set for signed add/sub overflow conditions. Cleared for other instructions. |

## Program Memory Loading

At simulation start, the design loads instructions with:

```systemverilog
$readmemb("inst_mem.mem", inst_mem);
```

The memory file must be available in the simulator working directory.

