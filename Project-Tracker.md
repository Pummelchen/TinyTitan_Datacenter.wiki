# Project Tracker

Current TTDD status: **Plan V3 proposed (2026-11-29)** incorporating lossless **4-way group-64 tensor-sliced experts** (`192/192/128/128` rotated) verified on `node1` NVMe/Metal and real Qwen 3.8 routing traces. Source-independent Task 2A (`TTDDCore`, `TTDDPackage`) is implemented; model-dependent work remains gated on the verified SSDAI source install (`4-bit` experts, `16-bit` FP16 PLE, `8-bit` rest).

**Naming:** TT = TinyTitan (single Mac); TTDD = TinyTitan Datacenter.

## Current tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TTDD-001 | Define initial redesign requirements and measurable success criteria | Design | Product | M | Complete | here | Four M2 8 GB nodes, Thunderbolt ring, Qwen 3.8 SSDAI (`4/16/8`), 32K, ≤ 3.8 GiB/node zero-swap, 10+ tok/s gate |
| TTDD-002 | Propose clean-sheet TTDD architecture (V3) | Design | Architecture | L | Proposed (V3) | here | Review [V3 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md) (4-way group-64 sliced experts, uniform `10 KiB` BI 2-hop ring, fused 10-expert Metal Q4 GEMV, `41.5 GiB/node` disk) |
| TTDD-003 | Write staged implementation and verification plan (V3) | Planning | Engineering | M | Proposed (V3) | here | Review [V3 plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md) (Tasks 1–7) |
| TTDD-004 | Implement Task 2A versioned manifests & deterministic ownership | Code | Package | M | Complete | here | `TTDDCore` + `TTDDPackage` + tests shipped on `main` (`c355b614`) |
| TTDD-010 | Complete and verify the Qwen 3.8 SSDAI source install (`4-bit` experts, `16-bit` PLE, `8-bit` rest) | Model | Conversion | L | In progress externally | TT conversion | Do not interrupt active conversion; verify final SSDAI receipt and reference runner |
| TTDD-011 | Capture routing traces and validate synchronized global slice-cache envelope | Measurement | MoE | M | Partial (TT traces done; fresh `--rest-8bit` blocked on TTDD-010) | here | TT traces proved 4-way slicing cuts straggler ratio `2.05× → 1.10×` (`~71–74 ms` SSD at 2,240 global slots); re-verify on `--rest-8bit` install |
| TTDD-012 | Measure Swift ring collectives under concurrent SSD and Metal load | Measurement | Transport | M | Complete | here | Loaded BI 2-hop ring measured `171.8 µs` per `10 KiB` all-reduce → `~16.8 ms/tok` for V3 uniform 96× `10 KiB` schedule |
| TTDD-016 | Benchmark lossless 4-way group-64 sliced experts (NVMe `544/816 KiB` + fused Metal Q4) | Measurement | Reshaping | M | Complete | here | [V3 Reshaping Benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md): `1.62 GiB/s` 4R NVMe (98.9% peak), `70.94 GiB/s` fused 10-expert Q4 GEMV |
| TTDD-014 | Task 2A.1: Close 5 `TTDDPackage` validation gaps + add V3 `SlicedExpertLayout` (`formatVersion = 2`) | Code | Package | S | Complete | here | Shipped on `main` (`e61371b8`); 30/30 Swift 6.4 tests green (`TTDDCoreTests` + `TTDDPackageTests`) |
| TTDD-015 | Fix `benchmark/ssd_bench.py` UBC write pollution & record Swift 1R/2R/4R NVMe baseline | Benchmark | Storage | S | Open | here | Write test files with `F_NOCACHE` and archive symmetric cold NVMe raw JSON for `544/816/2704 KiB` across `node1`–`node4` |
| TTDD-013 | Approve V3 architecture and authorize Task 2A.1 / 2B / Task 3–5 implementation | Decision | Architecture | S | Ready for review | owner | Review V3 design & reshaping benchmarks and authorize implementation |

## Published design evidence

| Item | State | Evidence |
| --- | --- | --- |
| Plan V3 lossless SSDAI reshaping & benchmarks | Complete | [V3 Benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md): `544/816 KiB` 4R NVMe `1.62 GiB/s`, fused 10-expert Q4 `70.94 GiB/s`, `1.10×` straggler ratio |
| Plan V2 empirical audit & 4-node benchmarks | Complete | [V2 Audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md): reverts `AUD-011`, loaded BI 2-hop ring (`171.8 µs`), M2 Q8 dense GEMV (`21.25 ms`), 8 GB swap probe |
| Clean-sheet architecture (V3) | Proposed | [V3 Design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md) |
| Staged implementation plan (V3) | Proposed | [V3 Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md) |
| Detailed coding blueprint (V3) | Complete | [V3 Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md) |
| Task 2A package foundations | Complete | [Package Format](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-package-format.md), `TTDDCore`, `TTDDPackage` (`swift test` green) |

## Retirement record

The former implementation remains unchanged under [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign). Its historical measurements are evidence, not current capability. The human-owned root README still needs an owner status update; agents may not edit it.
