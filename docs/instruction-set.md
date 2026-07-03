# Instruction Set

## Encoding

Each instruction is 32 bits:

```text
[31:27] opcode
[26:22] destination register
[21:17] source register 1
[16]    immediate mode
[15:11] source register 2
[10:0]  unused for register-register operations
```

When immediate mode is enabled, bits `[15:0]` are used as the immediate value:

```text
[31:27] opcode
[26:22] destination register
[21:17] source register 1
[16]    immediate mode = 1
[15:0]  immediate value / address
```

## Opcode Table

| Opcode | Mnemonic | Description |
| --- | --- | --- |
| `00000` | `movsgpr` | Move `SGPR` into destination register. |
| `00001` | `mov` | Move register or immediate value into destination register. |
| `00010` | `add` | Add register/immediate operand. |
| `00011` | `sub` | Subtract register/immediate operand. |
| `00100` | `mul` | Multiply operands; low 16 bits go to destination, high 16 bits go to `SGPR`. |
| `00101` | `ror` | Bitwise OR. |
| `00110` | `rand` | Bitwise AND. |
| `00111` | `rxor` | Bitwise XOR. |
| `01000` | `rxnor` | Bitwise XNOR. |
| `01001` | `rnand` | Bitwise NAND. |
| `01010` | `rnor` | Bitwise NOR. |
| `01011` | `rnot` | Bitwise NOT. |
| `01101` | `storereg` | Store register content into data memory. |
| `01110` | `storedin` | Store `din` bus value into data memory. |
| `01111` | `senddout` | Send data memory value to `dout`. |
| `10001` | `sendreg` | Load data memory value into destination register. |
| `10010` | `jump` | Jump to instruction address. |
| `10011` | `jcarry` | Jump if carry flag is set. |
| `10100` | `jnocarry` | Jump if carry flag is clear. |
| `10101` | `jsign` | Jump if sign flag is set. |
| `10110` | `jnosign` | Jump if sign flag is clear. |
| `10111` | `jzero` | Jump if zero flag is set. |
| `11000` | `jnozero` | Jump if zero flag is clear. |
| `11001` | `joverflow` | Jump if overflow flag is set. |
| `11010` | `jnooverflow` | Jump if overflow flag is clear. |
| `11011` | `halt` | Stop program execution. |

## Operand Modes

### Register Mode

When `imm_mode == 0`, instructions use:

```text
GPR[rdst] = GPR[rsrc1] op GPR[rsrc2]
```

### Immediate Mode

When `imm_mode == 1`, instructions use:

```text
GPR[rdst] = GPR[rsrc1] op isrc
```

For `mov`, immediate mode directly loads `isrc` into `GPR[rdst]`.

## Memory and Jump Addressing

Memory and jump instructions use the lower 16-bit `isrc` field as an address. The implemented memories are 16 entries deep, so valid addresses are `0` through `15`.

## Example Instruction

```text
00001000000000010000000000000101
```

Field breakdown:

| Field | Value |
| --- | --- |
| Opcode | `00001` (`mov`) |
| Destination | `00000` (`GPR[0]`) |
| Source 1 | `00000` |
| Immediate mode | `1` |
| Immediate | `0000000000000101` (`5`) |

Result:

```text
GPR[0] = 5
```

