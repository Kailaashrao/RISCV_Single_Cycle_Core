# RISC-V Single Cycle Processor

A complete RISC-V Single Cycle Core implementation in Verilog HDL, supporting the RV32I base integer instruction set.

## Architecture

The processor follows a single-cycle microarchitecture where each instruction is executed in one clock cycle. The design includes:

- **Program Counter (PC)** — Tracks the current instruction address
- **Instruction Memory** — Stores the program instructions (loaded from `memfile.hex`)
- **Register File** — 32 general-purpose registers (x0–x31)
- **ALU** — Performs arithmetic and logical operations
- **Control Unit** — Decodes instructions and generates control signals
  - Main Decoder — Generates primary control signals from opcode
  - ALU Decoder — Generates ALU control from funct3/funct7 fields
- **Data Memory** — Read/write data storage
- **Sign Extend** — Extends immediate values to 32-bit
- **Mux & Adder** — Data path routing and PC increment logic

## Supported Instructions

| Type | Instructions |
|------|-------------|
| R-Type | `ADD`, `SUB`, `AND`, `OR`, `SLT` |
| I-Type | `ADDI`, `ORI`, `LW` |
| S-Type | `SW` |
| B-Type | `BEQ` |

## Project Structure

```
src/
├── Single_Cycle_Top.v        # Top-level module
├── Single_Cycle_Top_Tb.v     # Testbench
├── PC.v                      # Program Counter
├── PC_Adder.v                # PC + 4 Adder
├── Instruction_Memory.v      # Instruction ROM
├── Register_File.v           # 32x32 Register File
├── Sign_Extend.v             # Immediate Sign Extension
├── ALU.v                     # Arithmetic Logic Unit
├── ALU_Decoder.v             # ALU Control Decoder
├── Main_Decoder.v            # Main Control Decoder
├── Control_Unit_Top.v        # Control Unit Wrapper
├── Data_Memory.v             # Data RAM
├── Mux.v                     # 2:1 Multiplexer
└── memfile.hex               # Test program (hex)
```

## Simulation

### Using Icarus Verilog
```bash
iverilog -o riscv_sim.vvp src/*.v
vvp riscv_sim.vvp
gtkwave "Single Cycle.vcd"
```

### Using Vivado
1. Create a new RTL project
2. Add all `.v` files from `src/` as design sources
3. Set `Single_Cycle_Top` as the top module
4. Add `Single_Cycle_Top_Tb.v` as simulation source
5. Run behavioral simulation

## Author

**Kailaash Rao G S**
