# Project Tracker

Current TTDD status: **Plan V2 proposed (2026-11-29)** after live four-node empirical audit and benchmarks. Source-independent Task 2A (`TTDDCore`, `TTDDPackage`) is implemented; model-dependent work remains gated on the verified Qwen 3.8 source install.

**Naming:** TT = TinyTitan (single Mac); TTDD = TinyTitan Datacenter.

## Current tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TTDD-001 | Define initial redesign requirements and measurable success criteria | Design | Product | M | Complete | here | Four M2 8 GB nodes, Thunderbolt ring, Qwen 3.8 hybrid, 32K, ≤ 3.8 GiB/node zero-swap, 10+ tok/s target |
| TTDD-002 | Propose clean-sheet TTDD architecture (V2) | Design | Architecture | L | Proposed (V2) | here | Review [V2 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v2.md) (reverts `AUD-011`, adopts BI 2-hop compact ring, buddy/full on-disk replication, phased prefetch/MTP) |
| TTDD-003 | Write staged implementation and verification plan (V2) | Planning | Engineering | M | Proposed (V2) | here | Review [V2 plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v2.md) (Tasks 1–7) |
| TTDD-004 | Implement Task 2A versioned manifests & deterministic ownership | Code | Package | M | Complete | here | `TTDDCore` + `TTDDPackage` + tests shipped on `main` (`c355b614`) |
| TTDD-010 | Complete and verify the Qwen 3.8 hybrid source install (`--bits 4 --rest-8bit`) | Model | Conversion | L | In progress externally | TT conversion | Do not interrupt active conversion; verify final SSDAI receipt and reference runner |
| TTDD-011 | Capture routing traces and prove cache-hit/straggler envelope | Measurement | MoE | M | Partial (TT traces done; fresh `--rest-8bit` blocked on TTDD-010) | here | TT traces proved 2.05× per-layer straggler penalty (135.8 ms LRU / 90.1 ms Belady OPT); re-verify on `--rest-8bit` install and quantify Phase B buddy replication |
| TTDD-012 | Measure Swift ring collectives under concurrent SSD and Metal load | Measurement | Transport | M | Complete | here | Live 4-node Swift BI 2-hop compact ring measured `18.63 ms` p50 / `19.64 ms` p99 loaded vs V1 `36.89 ms` |
| TTDD-014 | Task 2A.1: Close 5 `TTDDPackage` validation gaps + add `ExpertReplicationMode` & election | Code | Package | S | Open | here | Verify replica presence/agreement in `validateCluster`, reject overlapping/zero-length payload ranges, reject duplicate `RoutePlan` experts, harden `PackagePath` |
| TTDD-015 | Fix `benchmark/ssd_bench.py` UBC write pollution & record Swift 1R/2R NVMe baseline | Benchmark | Storage | S | Open | here | Write test files with `F_NOCACHE` and archive symmetric `1.78 GiB/s` (2R) raw JSON across `node1`–`node4` |
| TTDD-013 | Approve V2 architecture and authorize Task 2B / Task 3–5 implementation | Decision | Architecture | S | Ready for review | owner | Review [V2 audit & benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md) and approve V2 phases A → B → C |

## Published design evidence

| Item | State | Evidence |
| --- | --- | --- |
| Plan V2 empirical audit & 4-node benchmarks | Complete | [V2 Audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md): reverts `AUD-011`, proves 2.05× straggler penalty, measures Swift BI 2-hop ring & Metal GEMV |
| Loaded 4-node Swift Thunderbolt ring | Complete | V2 BI 2-hop compact ring: `18.63 ms` p50 / `19.64 ms` p99 loaded (vs V1 `36.89 ms` loaded / `90.15 ms` idle) |
| Live M2 Metal Q8/Q4 GEMV (`node1`) | Complete | `21.25 ms` dense + replicated + LM head (`8.87 ms` HC mixers, `1.76 ms` LM head) + `5.12–8.54 ms` routed Q4 |
| Corrected truly cold NVMe (all 4 nodes) | Complete | Symmetric `1.50–1.52 GiB/s` (1R), `1.77–1.79 GiB/s` (2R, `1.45 ms/expert`) on identical `APPLE SSD AP0256Z` |
| Real Qwen 3.8 trace cache & straggler model | Complete | At 480 slots/node: LRU `63.6%` → `135.8 ms` straggler SSD; Belady OPT `79.8%` → `90.1 ms` straggler SSD |
| 8 GB M2 zero-swap memory probe (`node1`) | Complete | `recommendedMaxWorkingSetSize = 5.333 GiB`; `4.50 GiB` incompressible Metal triggers `184.6 MiB` swap → ≤ 3.6–3.8 GiB target |
| Clean-sheet architecture (V2) | Proposed | [V2 Design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v2.md) |
| Staged implementation plan (V2) | Proposed | [V2 Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v2.md) |
| Task 2A package foundations | Complete | [Package Format](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-package-format.md), `TTDDCore`, `TTDDPackage` (`swift test` green) |

## Retirement record

The former implementation remains unchanged under [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign). Its historical measurements are evidence, not current capability. The human-owned root README still needs an owner status update; agents may not edit it.
