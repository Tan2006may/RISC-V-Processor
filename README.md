# RISC-V 5-Stage Pipelined Processor

A 5-stage pipelined RISC-V (RV32I) processor designed from scratch in Verilog and taken from RTL to a sign-off-clean GDSII layout on the Sky130A PDK.

---

## 1. Pipeline Architecture

The processor implements the base **RV32I** instruction set (R, I, S, B, U and J types) with a classic 5-stage pipeline:

*   **IF (Instruction Fetch):** program counter and instruction memory.
*   **ID (Instruction Decode):** instruction decoding and register-file read.
*   **EX (Execute):** ALU, branch evaluation and address computation.
*   **MEM (Memory Access):** data memory read/write.
*   **WB (Write Back):** register-file write.

Pipeline registers: `IF_ID.v` | `ID_EX.v` | `EX_MEM.v` | `MEM_WB.v`

### Hazard Handling
*   **Forwarding Unit:** resolves RAW hazards by forwarding results to EX through `EX/MEM → EX` and `MEM/WB → EX`.
*   **Hazard Detection Unit:** for load-use dependencies, stalls the PC and `IF/ID` register and inserts a bubble.

---

## 2. Functional Verification

RTL behavioural simulation in **AMD Vivado**, using `Testbench/TB.v` and the test program in `instructions_mem.mem`. The test program covers arithmetic, taken and not-taken branches, `jal`, and shifts (`sll`, `srl`, `sra`).

1. Create an **RTL Project** and add all files from `Verilog files/`.
2. Add `Testbench/TB.v` as a **simulation-only source**.
3. Add `instructions_mem.mem` as a **memory initialization file**.
4. Set `Top.v` as the top module and run **Behavioral Simulation**.

---

## 3. Physical Design

**Flow:** Synthesis → Floorplan & PDN → Placement → CTS → Routing → Parasitic Extraction → STA → GDSII → DRC / LVS

The final layout was produced with **LibreLane 3.0.17** on `sky130A` / `sky130_fd_sc_hd`. Key settings ([`config.json`](LibreLane/config.json)):

*   **Floorplan:** absolute sizing, 2000 × 2000 µm die, 45% placement density, 120 µm PDN pitch.
*   **Antenna repair:** diode insertion on ports and repair after both global and detailed routing.
*   **Timing:** 400 ns clock, repaired and checked at all 9 PVT corners.

---

## 4. Sign-off Results

| Check | Result | Status |
| :--- | :--- | :--- |
| **DRC** (Magic / KLayout) | 0 / 0 | PASS |
| **LVS** (Netgen) | 0 mismatches | PASS |
| **Antenna** (nets / pins) | 0 / 0 | PASS |
| **Setup** (9 corners) | Worst slack +74.0 ns (slow corner) | PASS |
| **Hold** (9 corners) | Worst slack +0.085 ns (fast corner) | PASS |

Full metrics: [`metrics.csv`](LibreLane/metrics.csv) · Summary: [`SIGNOFF_SUMMARY.txt`](LibreLane/SIGNOFF_SUMMARY.txt) · Layout: [`Top.gds.gz`](LibreLane/Top.gds.gz) · [Layout images](LibreLane/Layout%20images)
---

## Repository Structure

```text
├── Verilog files/     # RTL (IF, ID, EX, MEM stages, pipeline registers, Top.v)
├── Testbench/         # TB.v and instructions_mem.mem
├── LibreLane/         # Final run: config, metrics, sign-off summary, GDS, layout images
└── OpenLane/          # Earlier OpenLane v1 run 
```
