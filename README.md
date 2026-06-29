# QRNG Bandwidth Expander (4 Mbps → 4 Gbps) — Project Overview

An FPGA design that expands the output of a commercial quantum random number
generator (ID Quantique, ~4 Mbps) up to **4 Gbps** while preserving high
statistical randomness quality, using continuous quantum re-seeding of
cryptographic post-processing.

## Highlights
- ~1000x throughput expansion from a true-quantum entropy source.
- Targets the NIST SP 800-22, DIEHARD, and TestU01 randomness test suites.
- Designed for 250 MHz fabric operation; resource-light (no DSP/BRAM dependency).
- Self-checking simulation with bit-distribution and stuck-output checks.

## Tech & skills
`Verilog` · `AXI4-Stream` · `clock-domain crossing` · `cryptographic post-processing` ·
`randomness testing (NIST/DIEHARD/TestU01)` · `Icarus Verilog` · `Python`

---
*Public overview only. The RTL, testbenches, and design documentation are private and available on request.*
