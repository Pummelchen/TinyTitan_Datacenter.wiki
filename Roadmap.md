<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

TTDD is in clean-sheet design and measurement. The retired M0–M5 roadmap is historical and does not describe current capability.

## Proposed sequence

| Stage | Outcome | State |
| --- | --- | --- |
| Retirement | Complete former implementation preserved under `legacy/pre-redesign/` | Complete |
| Requirements | Four M2 8 GB nodes, Thunderbolt ring, Qwen 3.8 hybrid, 32K, 4 GiB/node footprint, 10+ tok/s target | Complete |
| Hardware baseline | Measured topology, TCP latency/throughput, cold expert-sized SSD reads, and Metal envelope | Complete |
| Architecture | Hybrid dense tensor/head sharding, disjoint expert SSD ownership, partitioned PLE table | Proposed |
| Source/routing evidence | Verified SSDAI install, reference outputs, owner balance, and cache-hit curves | Blocked on conversion |
| Loaded transport | Swift dense and expert collectives under concurrent SSD/Metal work | Open benchmark work |
| One-layer prototype | Real GDN/QSA/HC/PLE/MoE layer with correctness, memory, and 100 ms/token schedule gate | Not authorized |
| Full runtime | 48-layer prefill/decode, complete state, failure handling, optimization, and release qualification | Not authorized |

Read the [design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-distributed-engine-design.md), [implementation plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-implementation-plan.md), and [Project Tracker](Project-Tracker).

## Performance honesty

The measured ring reaches about 35.2 Gb/s per isolated tested direction, but cold SSD throughput implies at least 61.6% aggregate cache hits and about 67.0% on the slowest balanced node before SSD-only work can fit 100 ms/token. No Qwen cluster throughput has been measured. Ten or more decode tok/s remains a target with explicit kill gates, not a predicted or achieved result.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
