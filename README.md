# High-Fidelity Pure-CPU vLLM V1 Simulator & Agentic Cost Optimizer (AIHT 2027 Track 3.5)

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE) [![GitHub](https://img.shields.io/badge/GitHub-Mornoak%2Faiht2027--track--3.5--vllm--v1--sim-181717?logo=github)](https://github.com/Mornoak/aiht2027-track-3.5-vllm-v1-sim) [![ModelScope](https://img.shields.io/badge/Open_in_ModelScope-Mornoak-624aff)](https://modelscope.cn/datasets/Mornoak/aiht2027-track-3.5-vllm-v1-sim)

> **Competition Repository Notice (AIHT 2027 Signup & Stage Preview)**: To prevent premature cross-team solution leakage during the active competition window, the full pure-CPU simulator, hardware profiling/calibration pipeline, closed-loop workload replayer, and unit-test suite are archived in our timestamped private repository under `Mornoak` and will be published under Apache-2.0 according to the official AIHT 2027 delivery timeline (and shared directly with Track 3.5 Mentors for stage reviews).

## Overview

A zero-GPU, pure-CPU discrete-event simulator for **`vLLM 0.35.0` (V1 Architecture)** modeling continuous batching, chunked prefill, paged KV cache allocation/eviction, automatic prefix caching, and closed-loop multi-turn Agentic arrival dynamics for rapid SLO-constrained configuration search and capacity planning.

## Verified Holdout Fidelity Summary (`Qwen2.5-3B-Instruct`, RTX 4090)

Calibrated strictly on an isolated `DEV` workload and evaluated across **4 blind `HOLDOUT` configurations** plus dynamic-history generalization (`1,540` total live streaming requests verified on hardware):

| Holdout Configuration | Prefix Hit (Real / Sim) | Mean TTFT (Real / Sim / Err) | P95 TTFT (Real / Sim / Err) | Mean TPOT (Real / Sim / Err) | Output Thr tok/s (Real / Sim / Err) |
|---|---:|---:|---:|---:|---:|
| `uncached_256_mns4` | `0.0%` / `0.0%` (`0.0 pp`) | `316.68` / `306.84 ms` (`3.11%`) | `528.19` / `526.38 ms` (`0.34%`) | `14.54` / `14.65 ms` (`0.76%`) | `166.56` / `166.55` (`0.01%`) |
| `cached_512_mns4` | `83.595%` / `83.595%` (`0.0 pp`) | `74.38` / `66.38 ms` (`10.76%`) | `153.95` / `137.14 ms` (`10.92%`) | `9.77` / `9.64 ms` (`1.33%`) | `275.98` / `280.56` (`1.66%`) |
| `cached_512_mns16` | `83.595%` / `83.595%` (`0.0 pp`) | `43.98` / `46.53 ms` (`5.80%`) | `78.27` / `90.00 ms` (`14.99%`) | `9.94` / `9.70 ms` (`2.41%`) | `293.64` / `288.95` (`1.60%`) |
| **`sim_selected_cached_2048_mns16`** | **`83.595%` / `83.595%` (`0.0 pp`)** | **`44.67` / `44.34 ms` (`0.74%`)** | **`76.80` / `83.81 ms` (`9.13%`)** | **`10.01` / `9.67 ms` (`3.40%`)** | **`293.65` / `290.96` (`0.92%`)** |
| **4-Config Equal-Weight Mean Error** | **`0.000 pp`** | **`5.10%`** | **`8.85%`** | **`1.98%`** | **`1.05%`** |

- **SLO-Guided Configuration Optimization**: Under `P95 TTFT ≤ 95 ms ∧ P95 TPOT ≤ 16 ms ∧ Preemptions = 0`, pure-CPU sweep selection reduces hardware **P95 TTFT by `50.11%`** and increases **throughput by `+6.40%`** relative to prefix-cached `512/4` (`-85.46%` P95 TTFT / `+76.30%` throughput vs uncached `256/4`), backed by 4-round counterbalanced `AB/BA` hardware verification.

See [`benchmarks/summary_metrics.json`](benchmarks/summary_metrics.json) for machine-readable summary metrics.

## License

Apache License 2.0 — see [LICENSE](LICENSE).
