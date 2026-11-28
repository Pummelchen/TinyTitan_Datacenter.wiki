<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="180">

# TinyTitan Datacenter Wiki

> [!IMPORTANT]
> **Status: Plan V2 proposed (2026-11-29).** The former implementation was retired on 2026-11-28 and is preserved under `legacy/pre-redesign/` as reference material only. Source-independent Task 2A manifest/ownership foundations (`TTDDCore`, `TTDDPackage`) are implemented; the V2 distributed architecture remains unapproved and no model runner exists yet.

**TTDD** means **TinyTitan Datacenter**, this distributed-computing project. **TT** means **TinyTitan**, the separate single-Mac sister project. Use these names and abbreviations for all new work.

## Current repository

- [`docs/redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/docs/redesign) contains the current **V2** documents:
  - [Plan V2 empirical audit and four-node benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md) — live M2 Metal GEMV, loaded native Swift 4-node Thunderbolt ring collectives, corrected symmetric NVMe rates, real Qwen 3.8 trace straggler analysis, 8 GB swap probe, and Task 2A audit.
  - [Proposed distributed engine architecture (V2)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v2.md)
  - [Staged implementation plan (V2)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v2.md)
  - [Package format foundations](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-package-format.md) (Task 2A)
- [`Sources/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/Sources) contains `TTDDCore` and `TTDDPackage` (Swift 6.4, macOS 26, `-warnings-as-errors`).
- [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign) contains the retired former implementation, unchanged in its original relative layout.

The root README is maintained by the human owner and may still describe the historical engine. The repository redesign documents and this wiki describe the current project state.

## What retirement means

The archived code is available for reference experiments and design lessons. It is not the current product and does not receive feature, optimization, or routine maintenance work. Historical performance figures and milestones are evidence from that implementation, not claims about a replacement.

## Current planning

| Page | Purpose |
| --- | --- |
| [Roadmap](Roadmap) | V2 staged sequence (Phase A correctness → Phase B straggler elimination → Phase C prefetch/MTP) |
| [Project Tracker](Project-Tracker) | Current V2 tasks, completed measurements, and open validation work |
| [Architecture](Architecture) | V2 proposed architecture and empirical measurements |
| [News](News) | Dated record, including the retired implementation's measurements |
| [Testbed](Testbed) | Hardware and toolchain information |
| [Glossary](Glossary) | Historical terminology |

## Related

| | |
| --- | --- |
| TTDD source | [Pummelchen/TinyTitan_Datacenter](https://github.com/Pummelchen/TinyTitan_Datacenter) |
| TT source | [Pummelchen/TinyTitan](https://github.com/Pummelchen/TinyTitan) |
| Licence | MIT — [LICENSE](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/LICENSE) |
