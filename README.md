[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

# Systolic Array AI Accelerator
> RTL to FPGA to ASIC | Sky130 130nm | OpenLane | Vivado

![GDSII Layout](docs/diagrams/gdsii_layout.png)

## Simulation Waveforms

### PE Testbench — Single Processing Element (3×4=12 verified)
![PE Waveform](docs/screenshots/pe_waveform.png)
> `a_in=0x03`, `b_in=0x04` → `acc=0x0C (12)` | `pass_count=1`, `fail_count=0`

### Array Testbench — 4×4 Systolic Matrix Multiply
![Array Waveform](docs/screenshots/array_waveform.png)
> Mid-computation view at ~58ns. `c23`, `c32` and `c33` are still zero because the diagonal wave has not reached those PEs yet.

## Performance Analysis

### Roofline Model
![Roofline Model](docs/diagrams/roofline_model.png)
> Bandwidth reference: 16-bit DDR3 bus @ 800 MT/s = 1.6 GB/s peak.

> Ridge point: 3.2 GOPS / 1.6 GB/s = **2.0 ops/byte**. The array is plotted at the ridge point with an assumed 72% efficiency. This is a simple model, not a measurement.

### BTI Aging Analysis
![BTI Aging Analysis](docs/diagrams/bti_aging_analysis.png)
> Qualitative BTI trend using the R-D power law: δVth = A · t^0.25 (Alam & Mahapatra, 2005). n = 0.25 per the original model; Mahapatra et al. (2013) showed the long-term exponent converges toward n ≈ 1/6. The concave (self-limiting) degradation shape is physically correct for 130nm-class CMOS. Absolute magnitudes require PDK-calibrated SPICE and are not claimed here.

### Matrix Visualization
![Matrix Visualization](docs/diagrams/matrix_visualization.png)
> Input matrices A and B, and the expected result C from NumPy.

---
What is this?

I built a 4x4 output-stationary systolic array from scratch. Both operands move through the array and each result builds up inside its PE. Systolic arrays are also the idea behind the matrix units in Google's TPUs. The goal was simple: go all the way from a Python simulation to an actual GDSII chip layout, touching every layer of the hardware stack along the way.

---

Why did I build this?

Matrix multiplication is the backbone of every neural network — it makes up most of what DNNs compute. General-purpose CPUs and GPUs handle this, but they are inefficient because they constantly shuffle data between memory and compute units (the memory wall problem).

A systolic array solves this by keeping data flowing directly between processing elements, so each value is fetched once and reused by several PEs. I wanted to understand this by building it, not just in theory.

---

The Full Stack

```
Python (NumPy)           ->  Golden reference model
Verilog RTL              ->  Processing Element + 4x4 Array
Icarus Verilog + GTKWave ->  Functional simulation + waveform analysis
Vivado 2025.1            ->  FPGA synthesis on Artix-7 at 100MHz
KLayout + Sky130         ->  CMOS inverter layout practice
OpenLane + Sky130 PDK    ->  Full RTL-to-GDSII automated ASIC flow
KLayout                  ->  GDSII visualization
Python (matplotlib)      ->  BTI aging analysis + Roofline model
```

---

Phase by Phase

Phase 0 - Environment Setup  
Verified the full VLSI toolchain: Icarus Verilog 12.0, GTKWave, KLayout 0.28, Sky130 PDK, NGSpice-42, Netgen, Vivado 2025.1. Set up a Python venv with numpy, matplotlib, pandas, PyTorch.

Phase 1 - Python Golden Reference  
Before touching any hardware description, I built a software model of the systolic array in NumPy. Output-stationary dataflow, diagonal input skewing, full 4x4 matrix multiply — verified against `np.matmul()`. This gives the expected values for the main RTL array test.

Result: VERIFICATION PASSED — output matches NumPy ground truth exactly.

Phase 2 - Processing Element RTL  
Designed the MAC unit (multiply-accumulate) in Verilog:
- 8-bit unsigned inputs (A and B operands)
- 32-bit accumulator (leaves plenty of headroom for a 4x4 multiply)
- Synchronous reset + enable gating
- 5/5 unit tests passing

To begin a new matrix multiply, assert rst for one clock cycle to clear all accumulators before re-enabling the array.

Phase 3 - Full 4x4 Array Integration  
Wired 16 PEs into a complete systolic mesh with an input skewing controller. Each row of matrix A enters one cycle later than the row above it, creating a diagonal wave that ensures data arrives at the right PE at exactly the right time.

Result: 97/97 checks passing. They cover the golden matrix from Python, all zeros, identity, 255x255 stress, reset mid-computation and back-to-back runs.

Phase 4 - FPGA Synthesis (Vivado)  
Synthesized on Artix-7 xc7a35t targeting 100MHz.

WNS              : +1.863 ns  
Failing endpoints: 0  
LUT utilization  : 6.69%  
FF utilization   : 1.69%  
DSP blocks       : 0 (pure LUT-based MAC)

Timing met after synthesis (before place and route). Zero DSP usage — the entire MAC array is in LUT fabric.

Note: The design needs 579 IO pins and the xc7a35t has 106, because the operand and result buses are flat top-level ports. It cannot be placed on this device as is. A board version needs a serialized or narrower interface.

Phase 5 - ASIC Physical Layout (OpenLane + Sky130)  
Ran the full RTL-to-GDSII flow using OpenLane with the SkyWater 130nm open-source PDK.

42-step automated flow:  
Synthesis (Yosys) -> Floorplanning -> IO Placement -> Tap/Decap Insertion -> Power Planning -> Global Placement -> Placement Optimization -> Clock Tree Synthesis -> Routing Optimization -> Global Routing -> Detailed Routing (TritonRoute) -> SPEF Parasitic Extraction (min/nom/max corners) -> Multi-Corner STA -> GDSII Streaming -> LVS -> DRC -> ERC

DRC violations  : 0  
LVS             : Passed  
Timing (typical) : Met, worst setup slack +3.65 ns, worst hold slack +0.32 ns  
Timing (slow)    : Not closed, worst setup slack -1.77 ns, worst hold slack -0.35 ns  
Die area        : 0.314 mm² (reported from OpenLane run)  
PDK             : SkyWater sky130A  
Std cell library: sky130_fd_sc_hd

Also drew a CMOS inverter from scratch using KLayout on Sky130 (files not included in this repo). Fixed all 3 DRC violations (nwell enclosure, diff overhang, poly extension) -> DRC clean.

Phase 6 - BTI Aging Analysis  
Modeled long-term transistor degradation using the Bias Temperature Instability (BTI) physics model.

```
BTI model          : R-D power law, delta_Vth = A * t^n, n = 0.25 (Alam & Mahapatra, 2005)
Time exponent n    : 0.25 per the original model. Note: Mahapatra et al. (2013) shows the
                     long-term exponent from the H2 R-D framework converges toward n ~ 1/6.
                     n = 0.25 is used here as a conservative engineering estimate.
Supply voltage     : 1.8 V (Sky130 nominal, sky130_fd_sc_hd)
Model scope        : Qualitative trend only. Coefficient A is illustrative.
                     Process-calibrated values require PDK SPICE or a ring oscillator aging monitor.
Key takeaway       : BTI degradation follows a self-limiting power law — rate slows over time.
                     In production silicon, a timing margin (typically 10-15% of clock period)
                     is reserved at signoff to absorb aging over the chip lifetime.
```

Phase 7 - Roofline Model  
Compared the array with rough CPU and edge GPU reference points. These are assumed values, not benchmarks.

```
Platform          | Arithmetic Intensity | Performance  | Region
My Systolic Array | 2.00 ops/byte        | 2.30 GOPS    | At the ridge point
CPU (typical)     | 1.00 ops/byte        | 0.80 GOPS    | Memory-bound (below ridge)
GPU (edge)        | 4.00 ops/byte        | 8.00 GOPS    | Compute-bound
```

Ridge point: 3.2 GOPS / 1.6 GB/s = 2.0 ops/byte.  
The array is placed at the ridge point, where compute and memory limits meet. The 72% efficiency is an assumed value.

---

Repo Structure

```
python/
  golden_reference/   NumPy reference model
  aging_analysis/     BTI aging model
  roofline/           Roofline performance model
rtl/
  pe/                 Processing element (MAC unit)
  array/              Full 4x4 systolic array
  controller/         Input skew controller
tb/                   Verilog testbenches
sim/
  vcd/                Waveform dumps (created by make sim)
  logs/               Matrix data for testbenches
vivado/
  reports/            Timing and utilization reports
layout/
  gds/                Final GDSII
  magic/              Magic layout scripts
openlane/
  systolic_array/     ASIC flow config and run outputs
docs/
  diagrams/           Analysis plots
  screenshots/        Simulation waveforms
```

---

Tools Used

Simulation        : Icarus Verilog 12.0, GTKWave  
FPGA Synthesis    : Vivado 2025.1 (Artix-7)  
Physical Layout   : KLayout 0.28 (primary), Sky130 PDK  
ASIC Flow         : OpenLane (Yosys, OpenROAD, TritonRoute)  
PDK               : SkyWater Sky130A 130nm  
Analysis          : Python, NumPy, Matplotlib  
Version Control   : Git, GitHub

---

Key Takeaways

Systolic arrays reduce memory traffic by passing data from PE to PE instead of fetching it again for every operation.

The same RTL can go through both an FPGA and an ASIC flow with different toolchains.

Meeting timing at the typical corner is not enough. This design still has to be closed at the slow corner.

Open-source EDA (OpenLane + Sky130) makes a full RTL-to-GDSII flow accessible without proprietary tools.

Hardware does not just work at time-zero — BTI aging degrades timing margins over years and that needs to be designed for.

---

Built end-to-end as a Complex Engineering Project in VLSI Design.  
From a NumPy model to a GDSII layout.

---

Future Work

- Close setup and hold timing at the slow corner
- Clear the last 3 antenna violations
- Scale from 4x4 to 8x8 PE mesh for higher throughput
- Add signed INT8 and INT4 support
- Implement zero-skipping sparse computation block
- Power gating on idle PEs for dynamic energy reduction
- Post-layout NGSpice simulation with extracted parasitics
- Full aging-aware timing closure with BTI margin built into constraints
- Output bus serialization for FPGA implementation within xc7a35t IO budget

---

Roofline Model Notes

CPU and GPU points: rough reference values (0.8 and 8 GOPS), not measurements.  
Systolic array peak compute: 4x4 PEs x 2 ops/cycle x 100MHz = 3.2 GOPS theoretical, 2.30 GOPS at an assumed 72% efficiency.  
Ops counting convention: 2 ops/cycle counts 1 multiply + 1 add per MAC per cycle.

---

### Roofline Bandwidth Context

The 1.6 GB/s figure assumes a 16-bit DDR3 data bus at 800 MT/s: 800×10⁶ × 2 bytes = **1.6 GB/s** peak theoretical throughput. Ridge point = 3.2 GOPS / 1.6 GB/s = **2.0 ops/byte**. This figure applies to the FPGA target only. A separate ASIC roofline using Sky130-estimated on-chip SRAM bandwidth is planned for a future revision.

---

## OpenLane ASIC Implementation Results (Sky130A PDK)

Full RTL-to-GDSII run completed with heuristic diode insertion and GRT antenna repair enabled.

### DRC / LVS / Antenna

| Check | Result |
|---|---|
| Magic DRC violations | **0** |
| LVS | **Clean** (15,226 nets matched) |
| Antenna pin violations | **3** (48 in an earlier run) |
| Antenna net violations | **3** (47 in an earlier run) |

Note: 3 residual antenna violations remain after automated repair (heuristic diode insertion and GRT antenna repair). Clearing them needs manual routing detours or additional diode cells.

### Area & Cells

| Metric | Value |
|---|---|
| Die area | **0.314 mm²** |
| Core utilization | **46.09%** |
| Synthesized cell count | **14,058 cells** |
| Total cells (with physical) | **48,044 cells** |
| Core area | **295,784 µm²** |

### Timing & Power

| Metric | Value |
|---|---|
| Clock period | **10 ns (100 MHz)** |
| Critical path | **5.34 ns** |
| Setup slack, typical corner | **+3.65 ns** |
| Setup slack, slow corner (worst) | **-1.77 ns (not met)** |
| Hold slack, typical / slow corner (worst) | **+0.32 ns / -0.35 ns (slow not met)** |
| Typical internal power | **8.32 mW** |
| Typical switching power | **7.54 mW** |
| Leakage power | **85.6 nW** |
| Total power | **~15.86 mW** |

### Routing

| Metric | Value |
|---|---|
| Wire length | **795,186 µm** |
| Vias | **140,949** |
| TritonRoute violations | **0** |
| Runtime | **49 min 9 sec** |
