# betsy-vs-h100

**Interactive side-by-side comparison of a speculative photonic reservoir computing architecture against the NVIDIA H100 SXM — the current standard for AI acceleration.**

> *One exists. One does not yet. The comparison is the point.*

---

## What This Is

A browser-based visualization placing two fundamentally different computational architectures side by side, running the same task: real-time nonlinear channel equalization on a free-space optical link under atmospheric turbulence — the Betsy P3 benchmark applied as a shared reference problem.

**This is not a performance claim.** Betsy is at TRL 1–2. The H100 is production silicon at TRL 9. The comparison is honest about that asymmetry throughout.

---

## The Two Architectures

### Betsy — Plano-Hemispherical Optical Reservoir
A speculative volumetric photonic computing architecture based on a CVD diamond hemispherical optical cavity with a honeycomb-patterned graphene modulator layer, deliberate dielectric scatterers for engineered mode diversity, and a gold flat base with high-reflectivity dielectric mirror coating.

- **Compute paradigm:** Analog photonic reservoir — physical cavity dynamics, only the linear decoder is trained
- **System power:** ~0.6–1.2W (laser + readout + decoder; cavity itself consumes 0W)
- **Cavity power:** 0W — passive diamond hemisphere
- **Inference latency:** ~5 μs (sequential sweep) · ~100 ns (parallel comb injection)
- **Mass (compute unit):** ~0.1g (diamond hemisphere)
- **Radiation hardness:** Diamond cavity immune — photons accumulate no radiation damage
- **Thermal management:** CVD diamond has highest thermal conductivity of any solid (~2000 W/m·K)
- **Current TRL:** 1–2 (concept formulation)
- **Status:** Speculative. Physics does not obviously say no. T2 simulation will say something definitive.

### NVIDIA H100 SXM — Hopper Architecture
The current standard for AI inference and training in datacenter environments.

- **Compute paradigm:** Digital GEMM — programmed matrix multiply, all weights stored explicitly
- **System power:** 700W TDP + ~400W cooling overhead
- **Inference latency:** ~1–10 μs (kernel launch + compute)
- **Die size:** 814 mm² · 4nm TSMC N4 · ~80 billion transistors
- **Memory:** 80GB HBM3 · 3.35 TB/s bandwidth
- **Radiation tolerance:** CMOS degrades under proton/neutron flux — requires rad-hard variant for space
- **Thermal management:** Requires active liquid cooling — problematic in space environments
- **Current TRL:** 9 (production, millions deployed)
- **Cost:** ~$30,000–$40,000 per unit

---

## The Benchmark Task

**Nonlinear channel equalization** on a free-space optical downlink from a 6U CubeSat at 500km LEO under Kolmogorov atmospheric turbulence statistics. This is Betsy's P3 benchmark — the first experimental validation gate — applied as a shared reference problem for the comparison.

This task is chosen deliberately: it is one of the few problem classes where Betsy's properties (low power, radiation robustness, analog continuous computation, ~100ns comb latency) are directly relevant and where the H100's properties (700W, liquid cooling, ground-based deployment) are genuine liabilities rather than irrelevant overkill.

For most AI tasks, the H100 wins comprehensively. The comparison table is honest about this.

---

## The Visualizer

A single-file interactive HTML/JS tool (`index.html`) with no build step and no dependencies.

### What Is Shown

**Betsy panel:**
- CVD diamond hemisphere with graphene honeycomb cells activating on photon interaction
- Deliberate dielectric scatterers distributing trajectories toward Berry-Robnik mixed phase space
- Er-doped fiber laser source with input port in the gold base
- Electronic/photonic skin layer (dashed arc) with detector nodes lighting on evanescent leakage
- Signal flow strip: INPUT → LASER INJECT → CAVITY DYNAMICS → SKIN READOUT → DECODER OUTPUT
- Power label: ~0.6W total · 0W cavity (passive)

**H100 panel:**
- 5×8 SM grid (representing 132 streaming multiprocessors) with tensor core sub-blocks
- Activity heatmap — SMs light up on inference, decay between operations
- HBM3 memory stacks (5 stacks representing 80GB) with bandwidth animation
- NVLink interconnect traces
- Full die dimensions: 814mm² · 4nm TSMC · 80B transistors
- Signal flow strip: INPUT → HBM3 LOAD → TENSOR CORES → GEMM OP → OUTPUT SYMBOL
- Power label: 700W TDP · requires liquid cooling · incompatible with 6U CubeSat

### Scenarios

| Scenario | What It Shows |
|---|---|
| Idle | Both systems at rest |
| Run Inference | SMs activate, photons spawn, signal flows animate on both sides simultaneously |
| Turbulence Burst | Betsy laser shifts to amber (distorted input signal); latency comparison updates |
| Radiation Event | Most revealing — red particle hits appear on H100 die with bit-flip risk indicators and SM damage; Betsy cavity shows immune |
| Full Comparison | Mixed scenario — both systems under load with turbulence |

Hover over any region of either panel for architectural annotations.

### Running It

No build step. No dependencies. No internet connection required after initial font load.

```bash
git clone https://github.com/bluebflatminor/betsy-vs-h100.git
cd betsy-vs-h100
open index.html
```

Or visit the live version: **[bluebflatminor.github.io/betsy-vs-h100](https://bluebflatminor.github.io/betsy-vs-h100)**

---

## Architecture Comparison Table

| Property | Betsy | H100 SXM |
|---|---|---|
| Compute paradigm | Analog photonic reservoir — physical dynamics, only decoder trained | Digital GEMM — programmed matrix multiply, all weights stored |
| System power | ~0.6–1.2W | 700W TDP + ~400W cooling |
| Cavity / die power | 0W (passive) | 700W continuous |
| Inference latency | ~5 μs (sequential) · ~100 ns (comb) | ~1–10 μs (kernel launch + compute) |
| Mass (compute unit) | ~0.1g (diamond hemisphere) | ~2.3kg (H100 SXM module) |
| Volume | ~0.5U in a 6U CubeSat | Full server board — CubeSat incompatible |
| Radiation hardness | Diamond cavity: immune · photons accumulate no damage | CMOS degrades under proton/neutron flux |
| Thermal management | 2000 W/m·K thermal conductivity — no active cooling needed | Requires liquid cooling |
| Weight storage | Option C (ferroelectric) unspecified · Option A: external decoder | 80GB HBM3 — full model weights, arbitrary precision |
| Task flexibility | Reservoir computing only — analog, continuous, no discrete logic | General purpose — any differentiable model |
| Programmability | Scatterer geometry + graphene bias — limited, slow | Fully programmable — any architecture, any precision |
| Training | Only linear decoder trained — trivial compute requirement | Full backpropagation — significant compute + memory |
| Fabrication readiness | TRL 1–2 · multiple absent capabilities · rim bonding unsolved | TRL 9 · production silicon · millions deployed |
| Cost | Unknown (H-track) · ~$200 (P0 microwave model) | ~$30,000–$40,000 per unit |
| Best use case | Power-constrained · radiation environment · real-time analog · no silicon survives | General AI · large models · training · maximum accuracy · ground-based |
| **Honest verdict** | **Speculative. Physics does not obviously say no. T2 simulation will say something definitive.** | **Works. Deployed at scale. The standard to beat.** |

---

## Betsy Fabrication Status

The materials are not speculative. The fabrication is.

| Step | Status |
|---|---|
| Optical grade CVD diamond hemisphere | Specification gap only — Element Six capability exists |
| In-place graphitization on curved diamond (Route F) | Physically motivated; undemonstrated on curved surface |
| Honeycomb patterning on curved graphene | No precedent |
| Optical quality rim bonding | **Go/no-go dependency. No proposed solution.** |
| Gold base + dielectric mirror | Established on flat substrate |
| Electronic/photonic skin layer | Extrapolated — flexible arrays demonstrated; curved diamond co-integration absent |

---

## Minimum Viable Falsification

Betsy's kill conditions, stated explicitly:

- **KILL (physics):** r_eff(N_f=50; ε) ≤ 50 in T2 simulation → architecture lacks sufficient dimensionality → stop
- **KILL (experiment):** P3 SER ≥ ring-resonator baseline → performance claim fails → stop before H-track
- **GO:** r_eff > 50 from T2 AND SER improvement >10% at P3 → proceed to H-track

The H100 has no kill conditions. It works.

---

## Why This Comparison Matters

The H100 is the best general-purpose AI accelerator available. For most tasks — large language models, image recognition, training runs, inference at scale — it is the correct choice by a wide margin.

Betsy is not competing with the H100 for those tasks. It is targeting the narrow problem class where the H100's properties become liabilities: power-constrained platforms, radiation environments, real-time analog computation where no silicon survives.

A 50g drone with a 500mAh battery cannot run a GPU. A CubeSat cannot carry liquid cooling. A sensor node in a high-radiation environment cannot use CMOS. These are real constraints in a real class of problems.

Whether Betsy can actually solve them depends on the T2 simulation. The comparison is honest about that. But identifying the right problem class is the first step — and that is what this visualization is for.

---

## Related Repositories

- **[betsy-photonic-reservoir](https://github.com/bluebflatminor/betsy-photonic-reservoir)** — Architecture visualizer, physics simulator (T2 decision tool), and full concept documentation
  - `visualizer.html` — Interactive architecture visualizer (v5, mobile responsive)
  - `simulator.html` — T2 physics decision tool with live kill condition verdict
  - `README.md` — Full architecture specification, fabrication status, validation path

---

## Author

Nils Haaland | nhaaland@yahoo.com | April 2026
Solbakken Research Initiative — independent research

Review provenance: Betsy Architecture v1.11 (March 2026) is the primary source document. H100 specifications from NVIDIA published documentation. Comparison framing developed through dialogue with Claude (Anthropic). Bugs identified and corrected with DeepSeek review. Not reviewed by a photonic reservoir specialist, CVD diamond fabrication expert, or GPU architecture engineer. External domain expert review is the next validation step.

---

## License

Code (visualizer): [MIT License](LICENSE)
Concept document: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — attribution required, derivatives permitted.

---

## Topics

`photonic-reservoir-computing` `cvd-diamond` `nvidia-h100` `ai-accelerator` `optical-computing` `reservoir-computing` `comparison` `visualization` `cubesat` `radiation-hardness`

---

*One exists. One does not yet. 
