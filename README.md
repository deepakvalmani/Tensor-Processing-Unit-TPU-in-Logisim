# 24-Bit Tensor Processing Unit (TPU) — Logisim-evolution

A from-scratch, instruction-driven **24-bit Tensor Processing Unit (TPU)** built entirely
out of digital logic in **Logisim Evolution**. The project starts at logic gates and
binary/hex number systems, builds up through adders, a ROM-based control unit, and three
progressively more advanced matrix-multiplication architectures (**R×C → Tiling →
Systolic Array**), and finishes with a complete **4×4 systolic-core TPU** driven by a
custom 24-bit instruction set that can multiply matrices up to **16×16**.

> ## ⚠️ Build this project using the guide
> This repository is the **implementation** of a design that is fully explained,
> step by step, in:
>
> **`TPU_Guide_by_Deepak_Raj_Valmani.pdf`** — *"24-Bit Tensor Processing Unit (TPU)
> Guide"*, by **Deepak Raj Valmani**, Institute of Business Administration (IBA),
> Karachi, 1 January 2026. Designed and simulated using **Logisim Evolution 4.0**.
>
> **If you want to build this circuit from scratch (rather than just opening the
> finished `.circ` files), follow the guide in order, section by section — it is
> written as a build tutorial, not just documentation.** Each section below mirrors
> a chapter of the guide and tells you exactly what to build and, at the end, which
> file in this repo that section corresponds to. Do not skip ahead: later sections
> (the adders, the PCU, the systolic core) are reused as building blocks in the final
> TPU, so building them yourself first is what makes the final section make sense.

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Number Systems and Base Conversions](#2-number-systems-and-base-conversions)
3. [Logic Gates](#3-logic-gates)
4. [Building a 24-Bit Adder in Logisim](#4-building-a-24-bit-adder-in-logisim)
5. [Commonly Used Logisim Components](#5-commonly-used-logisim-components)
6. [Building a ROM-Based Program Control Unit (PCU)](#6-building-a-rom-based-program-control-unit-pcu)
7. [Matrix Multiplication — Core Concepts](#7-matrix-multiplication--core-concepts)
8. [R×C Matrix Multiplication in Logisim](#8-rc-matrix-multiplication-in-logisim)
9. [Tiling Method for Matrix Multiplication in Logisim](#9-tiling-method-for-matrix-multiplication-in-logisim)
10. [Systolic Array Matrix Multiplication in Logisim](#10-systolic-array-matrix-multiplication-in-logisim)
11. [Building the Full 24-Bit TPU](#11-building-the-full-24-bit-tpu)
12. [Repository Structure](#12-repository-structure)
13. [How to Run the Finished Circuits](#13-how-to-run-the-finished-circuits)
14. [Notes / Known Issues](#14-notes--known-issues)
15. [References](#15-references)

---

## 1. Introduction

**Purpose.** Understand how a TPU works internally and how it differs from a CPU/GPU.
Instead of handling many different instruction types, a TPU is purpose-built to
efficiently perform tensor/matrix operations — the core computation behind machine
learning.

**Prerequisites.** Basic digital logic, binary numbers, and arithmetic. No prior
processor-design or ML background is required — the guide builds everything up from
gates.

**Tools.** [Logisim Evolution 4.0](https://github.com/logisim-evolution/logisim-evolution/releases/tag/v4.0.0)
— a free, open-source digital circuit simulator supporting gates, flip-flops,
multiplexers, decoders, and arithmetic blocks.

**Overview.** The guide (and this repo) follows one continuous architecture: number
systems → logic gates → arithmetic (adders) → memory/control components → a ROM-based
control unit → matrix multiplication (three increasingly advanced methods) → the
complete 24-bit TPU.

---

## 2. Number Systems and Base Conversions

Work through these conversions by hand before wiring anything — they're how you'll read
ROM/RAM contents and debug the circuit later.

- **Decimal → Binary:** repeatedly divide by 2, record each remainder, read remainders
  bottom-to-top. *Example:* 25 → `11001`.
- **Binary → Decimal:** multiply each bit by its power of 2 (rightmost = 2⁰) and sum.
  *Example:* `11001` = 16+8+0+0+1 = 25.
- **Decimal → Hexadecimal:** repeatedly divide by 16, convert remainders ≥10 to A–F,
  read bottom-to-top. *Example:* 254 → `FE`.
- **Hexadecimal → Decimal:** multiply each digit by its power of 16 and sum.
  *Example:* `FE` = 15×16 + 14 = 254.
- **Binary ↔ Hexadecimal:** 1 hex digit = exactly 4 binary bits. Group binary into
  nibbles from the right and convert each. *Example:* `11011110` → `1101 1110` → `DE`.

**Why it matters for the TPU:** binary drives every internal gate computation; hex is
how you'll read/write ROM and RAM contents (addresses, instructions, data) while
building and debugging.

---

## 3. Logic Gates

Build/verify each of these in Logisim before moving on — every later block is made of
them:

| Gate | Rule | Output is 1 when… |
|---|---|---|
| **AND** | all inputs must be 1 | every input is 1 |
| **OR** | any input can trigger it | at least one input is 1 |
| **NOT** | inverts the input | the input is 0 |
| **XOR** | difference detector | the inputs differ |
| **NAND** | AND, inverted | not all inputs are 1 (universal gate — any circuit can be built from NAND alone) |
| **NOR** | OR, inverted | all inputs are 0 |
| **XNOR** | equality detector | the inputs match |

---

## 4. Building a 24-Bit Adder in Logisim

Build this from raw gates rather than a prebuilt Logisim adder, to understand binary
addition at the hardware level.

1. **Single-bit addition rule:** `A + B → Sum, Carry_out` (e.g. `1+1 = 0` with
   `Carry_out = 1`).
2. **Full Adder** — 3 inputs (`A`, `B`, `Carry_in`) → `Sum`, `Carry_out`, built from
   **2 XOR gates + 2 AND gates + 1 OR gate**:
   - `Sum = A ⊕ B ⊕ Carry_in`
   - `Carry_out = (A·B) + (Carry_in·(A⊕B))`
3. **4-Bit Full Adder** — chain **4 full adders** together (a *ripple-carry adder*: the
   carry ripples from LSB to MSB).
4. **24-Bit Full Adder** — cascade **six 4-bit adder modules** (24 ÷ 4 = 6), with carry
   propagating block-to-block. This is a *block-level ripple-carry adder* and becomes a
   foundational arithmetic component reused inside the TPU's accumulation/MAC units.

---

## 5. Commonly Used Logisim Components

Get familiar with each before the PCU and TPU sections, which use them extensively:

| Component | Key inputs | Key outputs | Role |
|---|---|---|---|
| **RAM** | Address, Data-In, Write-Enable (WE), Out-Enable (OE), Clock | Data-Out | Temporary read/write data storage |
| **ROM** | Address | Data-Out | Fixed instructions/control words (no write inputs) |
| **Register** | Data-In (D), WE, Clock, Clear (R) | Data-Out (Q) | Short-term value storage |
| **Counter** | Clock, Enable, Clear/Reset, Load, Data, Up/Down | Count-Output, Carry | Step/sequence tracking |
| **Clock** | — | timing pulse | Synchronizes every other component |
| **Splitter** | wide input bus | multiple narrow lines (or reverse) | Breaks a bus into individual control/data lines |

---

## 6. Building a ROM-Based Program Control Unit (PCU)

Build a control unit where a **ROM** — not manual wiring — decides what the circuit does
at every step.

**Components needed:** RAM, ROM, Register, Counter, Core (a simple compute block, e.g.
an adder).

**Execution sequence, repeated every clock tick:**

1. Clock ticks → the step **counter** increments.
2. The counter's value is used as the **ROM's address**.
3. The ROM outputs the **control word** stored at that address.
4. A **splitter** breaks the control word into individual control lines, each wired to
   a different component, turning it ON or OFF for that step.

**Worked example in the guide:** a PCU that reads values from **RAM A** and **RAM B**,
adds **four values at a time** into **RAM C**, then adds **pairs of consecutive RAM C
values** into **RAM D** — entirely automated by the ROM + counter + clock combination,
with the ROM sequencing every stage of the operation.

This same ROM + counter + splitter + universal-clock pattern is the control backbone
used by every matrix-multiplication circuit that follows (Sections 8–11) — build and
test it thoroughly here first.

---

## 7. Matrix Multiplication — Core Concepts

Each output element is a dot product:
`C[i][j] = Σ (row i of A) × (column j of B)` — multiply matching elements and sum the
products. This is computationally heavy, which motivates dedicated hardware.

- **Tiling:** split a large matrix into smaller tiles (e.g. a 4×4 matrix as four 2×2
  tiles), reuse the same small multiply hardware per tile, and combine partial tile
  results into the final matrix — e.g. `C11 = A11·B11 + A12·B21`.
- **Systolic array:** a grid of **Processing Elements (PEs)**. Values from Matrix A
  enter from the left, values from Matrix B enter from the top, and both shift one
  step every clock cycle. Each PE performs one **Multiply-Accumulate (MAC)** step:
  `PS_new = PS_old + (A × B)`. Data and partial sums are reused locally instead of
  re-fetching from memory every step, and a single clock keeps every PE synchronized.

---

## 8. R×C Matrix Multiplication in Logisim

The first complete circuit. Four elements of Matrix A (one row) and four of Matrix B
(one column) are loaded and fed into a **core unit** that multiplies + sums them into a
single output element; this repeats for every row/column pair.

**Build these components:**

- `RAM A`, `RAM B`, `RAM C`
- `Register bank A`, `Register bank B` (4 registers each — hold one loaded row/column)
- `Register bank C` (holds results before they're written back)
- **Core Unit** — 4 multipliers + 3 adders:
  `Output = (a1×b1) + (a2×b2) + (a3×b3) + (a4×b4)`
- 3 **Counters** (one per RAM, for address control)
- **ROM** + **ROM Counter** (control-word sequencing, as in Section 6)
- **Universal Clock** driving every component

**Execution flow (per output element):**

1. Clock ticks → ROM counter advances → ROM outputs a control word.
2. Control signals enable RAM A / RAM B to output their addressed values.
3. Four A values load into the A registers; four B values load into the B registers.
4. The core computes 4 multiplies + a sum in one step.
5. The result is stored in an output register.
6. ROM enables the RAM C write; the result is written to the correct address.
7. RAM A/B/C counters advance to the next row/column/output position.
8. Repeat until all of Matrix C is computed.

---

## 9. Tiling Method for Matrix Multiplication in Logisim

Same overall skeleton as Section 8 (RAM banks, registers, counters, ROM, universal
clock) — but data now moves as **2×2 blocks** instead of scalars.

**What to change from the R×C build:**

- The **core** now performs a full 2×2 matrix multiply per cycle — **8 multipliers + 4
  adders**, producing **4 output values at once**:
  - `c11 = a11b11 + a12b21`
  - `c12 = a11b12 + a12b22`
  - `c21 = a21b11 + a22b21`
  - `c22 = a21b12 + a22b22`
- For matrices bigger than one tile (e.g. a 4×4 matrix made of four 2×2 tiles), a single
  output tile may need **contributions from more than one tile pair**. The core's output
  registers must therefore **accumulate**: load on the first contributing pair, add-in
  on each subsequent pair, and only trigger the RAM C write once all contributions are
  in.
- RAM address counters now step by **tile position**, not individual element; the RAM C
  counter advances **4 addresses at a time** per completed tile.

| Aspect | R×C (§8) | Tiling (§9) |
|---|---|---|
| Data unit | 4 scalar values | 2×2 matrix block |
| Core output | 1 value/cycle | 4 values/cycle |
| Multipliers in core | 4 | 8 |
| Adders in core | 3 | 4 |
| RAM C writes per step | 1 address | 4 addresses |
| Accumulation | Single sum | Tile-level partial sums |

---

## 10. Systolic Array Matrix Multiplication in Logisim

Same RAM/counter/ROM/clock skeleton again — but the single **core** is now replaced with
a **grid of Processing Elements**. Build a **2×2 array first (4 PEs)** before attempting
the 4×4 version used in the final TPU.

**What to build:**

- 4 PEs arranged in a 2×2 grid, each performing one MAC step per cycle:
  `PS_new = PS_old + (A_in × B_in)`, then forwarding `A_in` **right** to the next PE in
  its row and `B_in` **down** to the next PE in its column.
- **Staggered data entry:** A-values enter from the left, one row at a time; B-values
  enter from the top, one column at a time — each successive row/column delayed by one
  extra clock cycle so the right values meet inside the right PE at the right moment
  (the guide walks through this cycle by cycle for a 2×2 array).
- Once all values have propagated through the grid, each PE holds one final output
  value. Transfer all PE outputs to **Register Bank C**, then write them to **RAM C**.

| Aspect | R×C | Tiling | Systolic Array |
|---|---|---|---|
| Core structure | Single unit | Single unit | Grid of PEs |
| Data flow | Parallel load | Parallel load | Staggered shift |
| Output per cycle | 1 value | 4 values | 1 per PE |
| Accumulation | Inside core | Inside core | Inside each PE |
| Data reuse | None | Tile level | Full systolic reuse |
| Hardware complexity | Low | Medium | High |

---

## 11. Building the Full 24-Bit TPU

The three methods above all depend on a ROM you hand-program with fixed control
signals — they don't scale to a new matrix size without reprogramming. **This final
build combines everything into one instruction-driven system** that multiplies matrices
up to **16×16** automatically, driven purely by instructions written into RAM.

At its heart is a **4×4 systolic array** — a direct scale-up of the 2×2 array from
Section 10 — surrounded by an instruction pipeline, three RAM banks, address
generators, register banks, and four MAC accumulator units.

### 11.1 The 24-bit instruction format (build this first)

| Bits 0–9 | Bits 10–11 | Bits 12–19 | Bits 20–23 |
|---|---|---|---|
| Address (10 bits) | Flags (2 bits, reserved/unused) | Dimension (8 bits: 4-bit rows + 4-bit cols) | OpCode (4 bits) |

**OpCodes:**

| OpCode | Operation | Description |
|---|---|---|
| `0001` | Load A | Read one 4×4 tile from RAM A into Register Bank A |
| `0010` | Load B | Read one 4×4 tile from RAM B into Register Bank B |
| `0011` | MatMult | Feed Register Banks A/B into the 4×4 systolic core, route result to the MAC accumulators |
| `0100` | Store C | Write the 16 values of Register Bank C to RAM C |

### 11.2 Components to build (in this order)

1. **Instruction RAM (IRAM)** — up to 30 instructions (≈5 chained matrix multiplications).
2. **Instruction Registers (IR1–IR4)** — hold the 4 active instructions of the current op.
3. **Instruction Splitter** — decodes each 24-bit instruction into Address / Flags /
   Dimension / OpCode and routes each field to the correct subsystem.
4. **ROM** — stores the micro-operation sequence per OpCode, driving buffers, register
   loads, and the systolic core cycle by cycle.
5. **RAM A / RAM B / RAM C** — store Matrix A, Matrix B, and the output matrix in
   tile-major order (16 addresses per 4×4 tile).
6. **RAM A/B/C Controllers** — use the Dimension field to count elements loaded, raise a
   "done" signal after each tile, and (for matrices bigger than 4×4) plan the full
   tile-traversal order.
7. **Address Generators (A/B/C)** — compute `RAM Address = Base Address + Offset`,
   including tile-stride jumps for larger matrices.
8. **Register Banks A/B/C** — 16 registers each, holding one 4×4 tile; A/B feed the
   systolic core row-by-row / column-by-column, staggered by clock cycle exactly as in
   Section 10; C holds the final accumulated output tile before storage.
9. **4×4 Systolic Core** — 16 PEs (4×4 grid), each running
   `PS_new = PS_old + (A_in × B_in)`, forwarding A right / B down. Requires
   **`2N − 1 = 7` clock cycles** to fully drain a 4×4 tile multiplication before raising
   its own "done" signal.
10. **MAC Accumulator Units (×4)** — each a 16-register bank holding one 4×4
    partial-result tile:
    - **MAC Input Controller** — loads/accumulates PE outputs per tile pair: clear +
      load on the first contributing pair, add-in element-by-element on later pairs.
    - **MAC Output Controller** — tracks how many tile pairs have contributed and, once
      a tile is fully accumulated, transfers it into Register Bank C for storage.

### 11.3 Full operational cycle (per matrix-multiply instruction group)

1. **Instruction Fetch** — IRAM loads Load A / Load B / MatMult / Store C into IR1–IR4.
2. **Load A** — Address Generator A streams 16 addresses; Register Bank A fills over 16
   clock cycles; RAM A Controller signals done.
3. **Load B** — the same process fills Register Bank B.
4. **MatMult** — Register Banks A/B feed the systolic core (staggered by row/column);
   after 7 clock cycles the core signals done with 16 PE outputs.
5. **Accumulation** — the MAC Input Controller loads or adds the 16 outputs into the
   correct MAC unit; the Load A → Load B → MatMult → Accumulate loop repeats for every
   tile pair contributing to the current output tile(s).
6. **Store C** — once a MAC unit's tile is fully accumulated, its 16 values move to
   Register Bank C and are written to RAM C at the address computed by Address
   Generator C.

### 11.4 Worked example: multiplying two 8×8 matrices

With only **4 instructions** in IRAM (dimension field = 8×8), the controllers
automatically derive a 2×2 grid of 4×4 tiles and run **8 MatMult passes** — two tile
pairs contributing to each of the 4 output tiles:

```
C11 = A11·B11 + A12·B21
C12 = A11·B12 + A12·B22
C21 = A21·B11 + A22·B21
C22 = A21·B12 + A22·B22
```

MAC Units 1–2 accumulate each pair before the completed tile is transferred to
Register Bank C and stored to RAM C, then the same 4-tile loop repeats for the second
row of output tiles. See the guide PDF for the full step-by-step trace.

### 11.5 Key parameters (use these to check your build)

| Parameter | Value |
|---|---|
| Instruction width | 24 bits |
| Core architecture | 4×4 systolic array |
| Processing Elements in core | 16 |
| Clock cycles per tile multiply | 7 (`2N − 1` for `N = 4`) |
| Core inputs | 16 from A (left) + 16 from B (top) |
| Core outputs per tile | 16 values |
| Maximum matrix size | 16×16 |
| Register Bank size (A, B, C) | 16 registers each |
| MAC accumulator units | 4 (16 registers each) |
| Data path width | 24 bits throughout |
| Instructions per matrix op | 4 |
| Maximum IRAM capacity | 30 instructions |

---

## 12. Repository Structure

Each guide section above has a matching implementation in this repo — use this table to
find the reference circuit for the block you're currently building, or to load the
finished version if you'd rather study it top-down instead of building bottom-up.

| Guide Section | Repository Location |
|---|---|
| §4 24-bit Adder | `circuits/adders.circ` (`Adder_64_bit`, `full_adder_*`, `half_adder`) |
| §6 ROM-Based PCU | `circuits/adders.circ` (`ROM_PCU`, `ROM_PCU_24`) |
| §8 R×C Multiplication | `circuits/matmult.circ`, `RxC/`, `I_RAM_VALUES/rxc/` (subcircuits `RxC_core_4x4`, `core_RxC`) |
| §9 Tiling Method | `tilling/`, `systolic_tilling/`, `I_RAM_VALUES/tilling/` (subcircuits `tilling_4x4`, `tilling_core_4x4`, `rombased_tilling`) |
| §10 Systolic Array (2×2) | `systolic/`, `new_/` (subcircuits `systolic_2x2`, `auto_systolic_2x2`) |
| §11 Full 24-bit TPU | `circuits/TPU_final.circ` (subcircuits `sytolic_4x4`, `PE`, `PEV1`, `mac`, `acc_control*`, `Instruction_splitter`, `address_gen`, `program_control`, `WE_CONTROLLER`) |
| Test matrices | `testcases/` (`rama_*`, `ramb_*`, `ramc_*` for 4×4 / 8×8 / 16×16) |

```
Logism/
├── TPU_Guide_by_Deepak_Raj_Valmani.pdf   # THE BUILD GUIDE — start here
├── circuits/
│   ├── adders.circ           # §4 adders, §6 ROM-based PCU
│   ├── multiplier.circ       # multiplier building blocks (2/4-bit, NxN)
│   ├── matmult.circ          # §8 R×C core, plus tiling/systolic cores
│   ├── TPU.circ              # earlier TPU iteration
│   ├── TPU_final.circ        # §11 — the complete, most current TPU build
│   └── Main_circuit.circ     # top-level entry circuit
├── RxC/                       # §8 RAM/ROM init data
├── tilling/                    # §9 RAM/ROM init data
├── systolic/                   # §10 RAM/ROM init data
├── systolic_tilling/           # §9+§10 hybrid RAM/ROM init data
├── new_/                       # additional §10 instruction data
├── I_RAM_VALUES/                # consolidated instruction-RAM data by design
│   ├── rxc/  ├── tilling/  └── systolic_tilling/
├── values/                     # misc ROM/RAM data dumps, hex/CSV/XLSX exports
├── testcases/                  # input matrices A/B and expected output C
├── mat_mult_4x4.xlsx            # reference 4×4 worked example
├── Instruction set-2025-v1.1.pdf              # course instruction-set spec
├── ITC-Helpful-Resource-Packet-shared-v1.1.pdf # course reference reading
└── hs_err_pid752.log            # leftover JVM crash log (safe to delete)
```

---

## 13. How to Run the Finished Circuits

If you just want to run the pre-built circuits instead of following the guide from
scratch:

1. Install **Logisim-evolution** (`4.0.0` for most files, `4.1.0` for `TPU_final.circ`):
   `https://github.com/logisim-evolution/logisim-evolution`.
2. **File → Open** a `.circ` file — start with `circuits/TPU_final.circ` for the
   complete build, or open `adders.circ` / `multiplier.circ` / `matmult.circ` for an
   individual building block.
3. Select the subcircuit you want to simulate from the project explorer (e.g. `main`,
   `sytolic_4x4`, `tilling_4x4`, `RxC_core_4x4`).
4. Right-click each RAM/ROM component → **"Load Image..."** and point it at the
   matching data file (instruction memory → an `I_RAM_*`/`*_instructions` file; matrix
   A/B memory → the matching `ram*_A*` / `ram*_B*` file; compare output against the
   matching `ramc_*` in `testcases/`).
5. **Simulate → Ticks Frequency** to set clock speed, then **Simulate → Auto-Tick
   Enabled** (or step manually with Tick) to run.
6. Read results from output pins/probes, or read back the output RAM and compare
   against `testcases/ramc_*`.

> Start with the smallest case (2×2 or 4×4) for whichever method you're testing before
> moving to 8×8/16×16 — larger cases need correctly pre-loaded ROM data and more
> simulation cycles to complete.

---

## 14. Notes / Known Issues

- **`hs_err_pid752.log`** is a leftover Java crash dump from a past Logisim run — not
  part of the design, safe to delete.
- Files with no extension or a `.unknown` extension (e.g. `ram_A_systolic4x4.unknown`,
  `hex_A_4x4.unknown`) are plain-text ROM/RAM data dumps meant to be loaded via
  Logisim's "Load Image" dialog, not opened directly.
- Some data files exist in multiple places (e.g. `tilling_A_hex` at the project root
  and inside `values/`) — these are iterative snapshots from development. When in
  doubt, prefer the file inside the most specifically-named folder (e.g.
  `I_RAM_VALUES/` over a loose root-level file).
- `TPU_final.circ` targets **Logisim-evolution 4.1.0**; most other `.circ` files target
  **4.0.0** — a version warning on open is expected and safe to proceed past.

---

## 15. References

From the guide's bibliography:

1. H. T. Kung, "Why Systolic Architectures?", *Computer*, vol. 15, no. 1, 1982.
2. N. P. Jouppi et al., "In-Datacenter Performance Analysis of a Tensor Processing
   Unit", *ISCA*, 2017.
3. N. P. Jouppi et al., "Ten Lessons From Three Generations Shaped Google's TPUv4i",
   *IEEE Micro*, vol. 41, no. 5, 2021.
4. X. Ma and D. Patterson, "Challenges and Research Directions for Large Language
   Model Inference Hardware", *Communications of the ACM*, vol. 66, no. 10, 2023.
5. J. Somers, "The Friendship That Made Google Huge", *The New Yorker*, 2018.
6. S. Gregorio, "Why Systolic Architectures?", Seminar on Computer Architecture, 2020.
7. Data Science Collective, "The Origins, Rise and Evolution of the TPU", Medium, 2023.
8. Design Bootcamp, "Speeding Up Matrix Multiplication", Medium, 2023.
9. C. Laub, "History and Evolution of Google's TPU", X (Twitter), 2025.
10. Google Cloud, "Cloud TPU Architecture" — `cloud.google.com/tpu/docs/system-architecture`
11. TensorFlow Team, "Introduction to Cloud TPUs" — `tensorflow.org/guide/tpu`

---

*Guide: "24-Bit Tensor Processing Unit (TPU) Guide" by Deepak Raj Valmani, Institute of
Business Administration, 1 January 2026 — designed and simulated using Logisim
Evolution 4.0. Course context: Introduction to Computational Thinking (ITC), IBA
Karachi (instructor: Jawwad Ahmed Farid).*