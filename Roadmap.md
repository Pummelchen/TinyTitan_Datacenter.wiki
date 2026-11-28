<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

TTDD is in clean-sheet **Plan V2** design and empirical verification. The retired M0–M5 roadmap is historical and does not describe current capability.

## Proposed V2 sequence

| Stage | Outcome | State |
| --- | --- | --- |
| Retirement | Complete former implementation preserved under `legacy/pre-redesign/` | Complete |
| V1 Baseline & Audit | Initial hardware characterization and V1 design review | Complete (superseded by V2) |
| **V2 Audit & Loaded Benchmarks** | Reverted `AUD-011`, measured loaded Swift BI 2-hop ring (`18.6 ms`), M2 Q8/Q4 Metal GEMV (`21.3 + 8.5 ms`), symmetric cold 2R NVMe (`1.78 GiB/s`), 8 GB swap limit, and trace straggler penalty | **Complete** |
| **Task 2A / 2A.1 Foundations** | `TTDDCore` & `TTDDPackage` manifests/ownership + close 5 validation gaps & add `ExpertReplicationMode` | 2A Complete / 2A.1 Open |
| **Task 1: Source & Routing Evidence** | Verified `--bits 4 --rest-8bit` SSDAI install, fixed `ssd_bench`, fresh routing/straggler traces | Blocked on TT conversion |
| **Task 2B–5: Phase A Core Runtime** | Deterministic packer, 24 GB MacBook unsharded reference, production BI 2-hop transport, 1-layer & 48-layer distributed runtime (`~5.2 tok/s` correctness milestone) | Pending V2 approval |
| **Task 6: Phase B Straggler Elimination** | On-disk buddy/full expert replication + deterministic load-balanced evaluator election (`~8.1–8.5 tok/s`, ≤ 3.8 GiB zero-swap, 32K prefill/decode) | Pending V2 approval |
| **Task 7: Phase C Latency Hiding & 10+ tok/s Gate** | Cross-layer predictive SSD prefetch and/or Qwen 3.8 MTP speculative decoding; full 10+ tok/s correctness + zero-swap release qualification | Pending V2 approval |

Read the [V2 audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md), [V2 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v2.md), [V2 plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v2.md), and [Project Tracker](Project-Tracker).

## Performance honesty

Live 4-node measurements show the compute + V2 network floor is **`~54.6 ms/token` (~18.3 tok/s)**, leaving `~45.4 ms/token` for exposed SSD under the 100 ms/token gate. Demand-only single-owner streaming cannot meet 10 tok/s due to the 2.05× per-layer straggler penalty (`~136 ms` LRU / `~90 ms` Belady OPT). Ten or more decode tok/s remains a gated target dependent on Phase B straggler elimination plus Phase C prefetch/MTP, not an achieved result.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
