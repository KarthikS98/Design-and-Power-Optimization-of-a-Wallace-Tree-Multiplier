# Low-Power Wallace Tree Multiplier — 22T Hybrid Full Adder

A low-power 4-bit Wallace Tree multiplier designed in 180 nm CMOS using Cadence Virtuoso. The design features a custom 22-transistor hybrid full adder (HFA) to minimize switching and short-circuit currents, achieving significant power savings while maintaining high performance. This repository includes schematics, netlists, simulation results, and scripts to reproduce the power and delay analysis.

---

## Table of Contents
- Project Overview
- Features
- Repository Layout
- Prerequisites
- Quick Start (Simulation)
- Expected Results
- Contributing
- License

---

## Project Overview

This project demonstrates a low-power 4-bit Wallace Tree multiplier optimized for power efficiency using a custom 22-transistor hybrid full adder. The multiplier is implemented in 180 nm CMOS technology and simulated using Cadence Virtuoso. Key highlights include:

- **Hybrid Full Adder (HFA):** A 22-transistor design combining 8 transmission gates (TG), 2 pass transistors (PTL), and 2 CMOS inverters to reduce dynamic power consumption.
- **Performance Metrics:**
  - HFA: 5.71 µW power, 412 ps delay.
  - Multiplier: 175.2 µW power, 2.45 ns critical-path delay.
- **Wallace Tree Architecture:** Efficient partial product reduction using 4 half adders and 8 HFAs.

---

## Features

- **Custom Hybrid Full Adder:** Optimized for low power and high speed.
- **Wallace Tree Multiplier:** Parallel reduction for fast computation.
- **Simulation Environment:** Includes Cadence schematics, netlists, and testbenches.
- **Power and Delay Analysis:** Scripts and results for reproducing key metrics.

---

## Repository Layout

- `cadence/` — Cadence project files (schematics, netlists, and simulation setups).
- `results/` — Power/delay tables, waveform screenshots, and analysis plots.
- `docs/` — Project reports, presentation slides, and related documentation.
- `scripts/` — Helper scripts for data processing and result generation.

---

## Prerequisites

- Cadence Virtuoso (180 nm PDK)
- Git (for repository management)
- Python (optional, for data processing scripts)

---

## Quick Start — Simulation

1. Open Cadence Virtuoso and load the `cadence/` project files.
2. Run the provided simulation setups to verify:
   - **Hybrid Full Adder:** Measure power and delay for the 22T HFA.
   - **Wallace Tree Multiplier:** Simulate the full multiplier and extract power/delay metrics.
3. Use the scripts in `scripts/` to process simulation results and generate plots.

---

## Expected Results

- **Hybrid Full Adder:**
  - Power: 5.71 µW
  - Delay: 412 ps
- **Wallace Tree Multiplier:**
  - Power: 175.2 µW
  - Critical Path Delay: 2.45 ns

---

## Contributing

To contribute:

1. Open an issue describing the proposed change or bug.
2. Submit a pull request with a clear description and supporting tests.

---

## License

This repository is released under the MIT License. See the `LICENSE` file for details.

---

## Authors

Karthik S and team (developed as part of EC362AI — Low-Power VLSI Design).

---

## Contact

For questions or contributions, open an issue or contact the authors via the repository profile.
