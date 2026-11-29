## RTL Synthesis using Yosys

The 8-bit ALU RTL was synthesized using **Yosys** to convert the Verilog design into a gate-level logic representation.

### Synthesis Flow

```text
ALU RTL
   ↓
Yosys Synthesis
   ↓
Logic Optimization
   ↓
Gate-Level Netlist
   ↓
Synthesis Statistics
```

### Synthesis Statistics

| Parameter | Result |
|---|---:|
| Total logic cells | 659 |
| Number of wires | 655 |
| Number of wire bits | 678 |
| Public wires | 7 |
| Public wire bits | 30 |
| Memory bits | 0 |
| Processes remaining | 0 |

### Cell Breakdown

| Logic Cell | Count |
|---|---:|
| ANDNOT | 263 |
| AND | 15 |
| MUX | 46 |
| NAND | 16 |
| NOR | 40 |
| NOT | 39 |
| ORNOT | 20 |
| OR | 136 |
| XNOR | 7 |
| XOR | 77 |

### Observation

Yosys successfully synthesized the ALU RTL and converted its procedural logic into a gate-level representation.

The synthesized design contains 659 generic logic cells. These are technology-independent logic cells and do not directly represent the physical area of a fabricated chip.

**Tool:** Yosys  
**Top Module:** ALU_RTL  
**Design Type:** Combinational ALU
