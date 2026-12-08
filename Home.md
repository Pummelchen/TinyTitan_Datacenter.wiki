<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="180">

# TinyTitan Datacenter Wiki

> [!IMPORTANT]
> **Media (2026-12-08, `554535d6`): 75/75 corpus files (JPEG/PDF/MP4) pass through the Metal vision tower; GPU/CPU parity 1.08e-05; 486 MiB peak.** [Qualification](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-media-input-qualification.md).
>
> **Status: M0–M4 complete; M5 active; Single-Stream TP4 reaches 10.75 mean / 10.89 peak full decode tok/s (11.28 `warm16` peak, `bcb03afe`) & Plan V4 4-stage pipeline reaches 51.73 aggregate decode tok/s (`a1a6a1df`).** On the single-stream 4-way TP path (`ttdd serve`, `K=0`, `fanout=1`, default `--cache-capacity 3700` → **`4,440` dual-stride `544/816 KiB` cached slices/node**, reclaiming `589.7 MiB/node` of fixed-stride padding), `bcb03afe` achieves **10.747 tok/s mean / 10.890 tok/s peak full decode** and **11.094 tok/s mean / 11.219 tok/s peak `warm16`** (`11.280 tok/s` at `cap=3780`), prefix-hit TTFT **`294–306 ms`**, 21/21 exact 128-token SHA `45729eba2a28` + frozen 5/5 gate `[3709, 5513, 4961, 328, 248044]`, `4,989–5,095 MB/node`, and `0` swapouts across 12/12 node-runs with unchanged exact Q4 routed experts and Q8/BF16 dense weights; see [Single-Stream Campaign Ledger](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-06-single-stream-10tok-campaign.md). For multi-stream aggregate throughput, Plan V4 (`ttdd run-pipeline-q4`) hits **51.73 aggregate decode tok/s** at `88` streams / `B=22` with exact 5/5 parity, `<= 5,107 MiB/node`, and `0 B` new swap; see [Plan V4 51.73 tok/s report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-05-plan-v4-pipeline-50tok.md) and [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md).

> [!WARNING]
> **December 7 transport qualification.** The C release candidate passed the four-rank ring and exact five-token model gates. The independent Swift probes now recover a lost first frame on all eight directed Thunderbolt links. `258a17e9` adds the complete payload/traffic matrix at `0e53730a`: exact 8 B–4 MiB ring payloads, 70/70 fresh starts, and 1 GiB streaming with zero retransmits; single 1–4 MiB messages recover exactly but are retransmission-heavy. The earlier independent packet-capture outage remains unexplained. [Verification report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/258a17e9/docs/redesign/2026-12-07-tb4net-verification.md), [probe evidence](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/8020ec70/docs/redesign/2026-12-07-tb4net-layer-probe.md#swift-late-peer-qualification).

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
