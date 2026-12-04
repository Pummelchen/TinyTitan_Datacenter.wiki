<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="180">

# TinyTitan Datacenter Wiki

> [!IMPORTANT]
> **Status: M0–M4 complete; M5 release qualification is active.** The third-token decode regression is fixed in `eba753fa`; deployed `b6c8f12b…` (receipt `404faa53`) reproduces the exact five-token reference on all four nodes, and 445 behavioral tests pass under the compute policy. The current fixed-main K=0 ledger (`a65d519f`, 256-token prompt) measures **2.392 warmup-excluded decode tok/s**, 47/47 measured steps, **4,070 MiB/node**, zero swap, and identical 64-token outputs on all ranks; the 2.789 tok/s / 3,391 MiB ledger is pre-fix history. Warm 256-token K=1 acceptance is **20/42 (47.6%)** with exact K=0 output. The hardened-binary cache A/B rejects 3,200 slots (all three deltas negative, mean −0.1571 tok/s); 2,240 slots stays. The matched 2,240-slot sweep measures K=0 at 2.273/2.386 tok/s, K=1 at 1.083 (20/42), K=2 at 1.055 (23/79), and K=3 at 0.912 (23/118), all with exact output and zero swap; K=0 is fastest. The reduced-sidecar pre-FC investigation is closed without a TTDD convention bug. ANE integration remains open: `fcbb8ac0` loads 15/15 artifacts on every node and qualifies prefill-only HC-MLP-up/router substitution with 268/268 policy RuntimeTests; shared gate/up substitution also passes on node1 (`5fd0e6d5`); routed gate/up have direct zero-mismatch evidence while routed DOWN and SiLU-scale are CPU-assigned (`4609e6ff`); composed-GDN/QSA experiments were rejected and need an owner placement decision (`6d2c786a`); the owner approved all narrow Metal exemptions on 2026-12-04; hybrid hot-path integration and 32K gates remain. HC-down uses the owner-approved Metal exemption. The intermittent source-loss START failure is root-caused and physically recovered (`2845feb2`). The ring is now **raw L2 only** (BPF, EtherType `0x88B5`, hardcoded NIC MACs; UDP/TCP removed from the ring). Deployed release `fc9d218c` (receipt `fe45bca1`) pipelines START+DATA and passes the exact 5/5 gate at **3.190 K=0 tok/s** (2.969 on a fresh post-reboot revalidation), 4,072 MiB/node, zero swap (+31.4%). The L2 collective is ~0.44 ms vs 0.18–0.26 ms raw; the remaining 20 tok/s gaps are GPU/host dispatch and expert I/O. Vision input (images; video if supported) is a recorded M6 requirement. Read [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) and the [regression writeup](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-03-token3-regression-fix.md).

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
