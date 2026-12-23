---
title: 2026-11-27 Fixed-point policies on the S2
type: decision
status: stable
tags: [rl, firmware, esp32-s2, lazaro, decision]
created: 2026-11-27
updated: 2026-11-27
source: [lazaro/sim/src/lazaro_sim/quant.py, lazaro/firmware/lazaro-policy/src/mlp.rs]
---
# 2026-11-27 Fixed-point policies on the S2

Neural-network policies run on the ESP32-S2 in **integer Q12 arithmetic**, with a Python reference
that the Rust engine must match **bit for bit** — not soft-float, not an inference runtime.

## The decision
- Weights `i16` with a power-of-two scale per layer, biases `i32`, activations Q12, `i64`
  accumulators, a 257-entry `tanh` table with linear interpolation; 2 × 64 tanh MLPs.
- Observation building and the action limiter are integer too and mirrored in Python.
- Golden fixtures (`fixtures/policy_<skill>.json`, `obs.json`, `limiter.json`) are written by
  Python and asserted exactly by Rust; the float→integer error is checked at export.

## Why
- The S2's LX7 has no FPU ([[Small crates, small files]] style: no floats in the control path).
- Bit-exactness makes the policy **testable on the host**: the firmware core runs the same numbers
  in MuJoCo (SITL) as on the chip. Lázaro's get-up: float 96.5 %, integer 96.0 %, SITL 95.5 %.
- ≈ 5 k multiply-adds per tick: well under a millisecond, no allocation.

## What we rejected
- Soft-float `f32`: works, but not bit-reproducible against Python and slower.
- tract / TFLite Micro: heavy for a 2 × 64 MLP and opaque in tests.

## Connections
- [[Lazaro]] — the first robot that uses it
- [[Protocol pure, IO separate]] — the same "pure core, thin shell" split
- [[Never gate CI on hardware]] — SITL is how the policy is verified without one
