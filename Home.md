<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="180">

# TinyTitan Datacenter Wiki

> [!IMPORTANT]
> **Status: M0–M4 complete; M5 active; Plan V4 exact-Q4 4-stage pipeline reaches 51.73 decode tok/s (`a1a6a1df`).** Full 48-layer Qwen 3.8 Flash Next with lossless exact Q4 routed experts + exact Q8/BF16 dense weights over TB4Net raw L2 (`ttdd run-pipeline-q4`, deployed as `~/Downloads/TTDD/bin/ttdd-pp`, SHA-256 `0a8a8fc1…`) hits **51.73 aggregate decode tok/s** (`48.31–51.73 tok/s` over 48 sustained steps / 1,056 tokens at `88` streams / `B=22`, `500` slots; `49.62 tok/s` at `B=20`; `46.49 tok/s` at `B=16`) with **exact 5/5 parity `[3709, 5513, 4961, 328, 248044]`** on all 4 ranks, peak RSS `<= 5,107 MiB/node`, and `0 B` new swap (`max-seq 32`; 32K and `ttdd serve` integration remain follow-up work). See [Plan V4 51.73 tok/s report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-05-plan-v4-pipeline-50tok.md). On the 4-way TP path, deployed release `e0782185` (receipt `a036d869`) runs pipelined raw L2 with 2,880 slots at **3.433 K=0 tok/s**, 4,584 MiB/node, zero swap (+41.5% vs UDP), with 445 behavioral tests passing and exact 5/5 parity (`eba753fa`). Vision input (images; video if supported) is a recorded M6 requirement. Read [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) and the [regression writeup](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-03-token3-regression-fix.md).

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
