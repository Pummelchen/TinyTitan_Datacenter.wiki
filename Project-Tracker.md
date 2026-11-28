# Project Tracker

Current TTDD work is design and hardware characterization. The old DC/Q tasks belong to the retired implementation. No replacement engine implementation is authorized yet.

**Naming:** TT = TinyTitan (single Mac); TTDD = TinyTitan Datacenter.

## Current tasks

| ID | Task | Type | Area | Size | Status | Owner | Next step |
| --- | --- | --- | --- | --- | --- | --- | --- |
| TTDD-001 | Define initial redesign requirements and measurable success criteria | Design | Product | M | Complete | here | Four M2 8 GB nodes, Thunderbolt ring, Qwen 3.8 hybrid, 32K, 4 GiB/node footprint, and 10+ tok/s target are recorded |
| TTDD-002 | Propose a clean-sheet TTDD architecture | Design | Architecture | L | Proposed | here | Review the hybrid dense/expert/PLE design and its early stop gates; no architecture is approved yet |
| TTDD-003 | Write the staged implementation and verification plan | Planning | Engineering | M | Proposed | here | Review the seven-task plan; engine implementation needs separate authorization |
| TTDD-010 | Complete and verify the Qwen 3.8 hybrid source install | Model | Conversion | L | In progress externally | TT conversion | Do not interrupt the active conversion; verify the final SSDAI receipt and establish a working reference runner |
| TTDD-011 | Capture routing traces and prove the required cache-hit/locality envelope | Measurement | MoE | M | Blocked | here | After TTDD-010, measure owner balance and hit curves against the 61.6% aggregate and 67.0% slow-node SSD-only thresholds |
| TTDD-012 | Measure Swift ring collectives under concurrent SSD and Metal load | Measurement | Transport | M | Open | here | Implement benchmark-only dense all-reduce and both expert exchanges; record loaded median/p95/p99 and revise the schedule if needed |
| TTDD-013 | Review the proposed architecture and authorize one real hybrid-layer prototype | Decision | Architecture | S | Blocked | owner | Review after TTDD-011/012; do not build a full engine before the 100 ms/token path is credible |

## Published design evidence

| Item | State | Evidence |
| --- | --- | --- |
| Four-node hardware and ring inventory | Complete | [Baseline](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-four-node-baseline.md) |
| Thunderbolt isolated-link throughput | Complete | 35.20–35.37 Gb/s in the tested direction; no loaded/bidirectional claim |
| Inference-sized TCP echo | Complete | Roughly 0.23–0.31 ms median for 5–100 KiB on isolated links |
| Cold expert-sized SSD reads | Complete | 0.98–1.75 GiB/s one reader; 1.02–1.61 GiB/s four readers; disjoint offset sets and request latency recorded |
| Metal memory/submission envelope | Complete | 83.93–86.16 GiB/s copy; 21–22 µs empty submit/wait |
| Architecture audit | Complete | [Audit record](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-architecture-audit.md): 12 findings corrected, including both HC transition pairs, GDN global RMS, shared-expert order, and complete token loop |
| Clean-sheet architecture | Proposed | [Design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-distributed-engine-design.md) |
| Implementation plan | Proposed | [Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-implementation-plan.md) |

## Retirement record

The former implementation remains unchanged under [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign). Its historical measurements are evidence, not current capability. The human-owned root README still needs an owner status update; agents may not edit it.
