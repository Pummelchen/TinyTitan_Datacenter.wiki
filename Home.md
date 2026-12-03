<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="180">

# TinyTitan Datacenter Wiki

> [!IMPORTANT]
> **Status: M0–M4 complete; M5 release qualification is active.** The third-token decode regression (present since `c797802e`, fixed in `eba753fa`) is resolved: four-node execution again matches the exact five-token reference through EOS. The recorded K=0 baseline is **2.789 tok/s** at **3,391 MiB/node** with zero swap — measured on the pre-fix binary; throughput ledgers must be re-measured during release qualification. Checkpoint/resume, KV8, persistent four-rank OpenAI serving, GPU MTP execution, and Metal I/O are implemented. MTP acceptance is being re-established on the fixed decode (0/4 short gate so far; the earlier 1/9 was against the diverged decode), complete ANE-only prefill remains open (a node4 probe confirms ANE `add`+linear placement, greenlighting the stream-partition HC-down experiment), and sustained 32K ≥20 tok/s is not achieved. Read [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) and the [regression writeup](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-03-token3-regression-fix.md).

**TTDD** means **TinyTitan Datacenter**, this distributed-computing project. **TT** means **TinyTitan**, the separate single-Mac sister project. Use these names and abbreviations for all new work.

## Current repository

- [`docs/redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/docs/redesign) contains the current **V3** documents:
  - [Current four-node performance report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-current-node-performance.md) — fresh repeated CPU/RAM/GPU/ANE/SSD/TB4 measurements, qualified ANE plans, loaded ring contention, thermals, and raw results.
  - [Plan V3 lossless SSDAI reshaping & benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md) — 4-way group-64 tensor-sliced routed & shared experts (`192/192/128/128` rotated, zero re-quantization), live `node1` `544/816 KiB` 4R NVMe (`1.62 GiB/s`), live fused 10-expert Metal Q4 GEMV (`70.94 GiB/s`), and real trace straggler reduction (`2.05× → 1.10×`).
  - [Proposed distributed engine architecture (V3)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md)
  - [Staged implementation plan (V3)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md)
  - [Detailed coding blueprint (V3)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md) — step-by-step Swift 6.4 targets, binary layouts, 32-byte wire header, Metal shaders, and milestone gates.
  - [Plan V2 empirical audit and four-node benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md) — foundational 4-node ring, Metal Q8 dense GEMV, symmetric NVMe, and 8 GB swap measurements carried forward into V3.
  - [Package format foundations](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-package-format.md) (Task 2A)
- [`Sources/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/Sources) contains `Core`, `Package`, `Transport`, `TB4NetC`, `TB4Net`, `MetalBackend`, `Packer`, `Runtime`, and `CLI` (Swift 6.4, macOS 26, warnings as errors). The physical runner has exact short-reference parity and qualified zero-swap Phase A execution; sustained 32K ≥20 tok/s remains open.
- [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign) contains the retired former implementation, unchanged in its original relative layout.

The root README is maintained by the human owner and may still describe the historical engine. The repository redesign documents and this wiki describe the current project state.

## What retirement means

The archived code is available for reference experiments and design lessons. It is not the current product and does not receive feature, optimization, or routine maintenance work. Historical performance figures and milestones are evidence from that implementation, not claims about a replacement.

## Current planning

| Page | Purpose |
| --- | --- |
| [Roadmap](Roadmap) | Current implementation and qualification sequence; projected rates are not achieved results |
| [Current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) | Authoritative physical-run, A/B, test, and remaining-gate state |
| [Project Tracker](Project-Tracker) | Current V3 tasks, completed benchmarks, and open validation work |
| [Architecture](Architecture) | V3 proposed architecture and empirical measurements |
| [News](News) | Dated record, including the retired implementation's measurements |
| [Testbed](Testbed) | Hardware and toolchain information |
| [Glossary](Glossary) | Historical terminology |

## Related

| | |
| --- | --- |
| TTDD source | [Pummelchen/TinyTitan_Datacenter](https://github.com/Pummelchen/TinyTitan_Datacenter) |
| TT source | [Pummelchen/TinyTitan](https://github.com/Pummelchen/TinyTitan) |
| Licence | MIT — [LICENSE](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/LICENSE) |
