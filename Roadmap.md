<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

TTDD is in clean-sheet **Plan V3** design and empirical verification. The retired M0–M5 roadmap is historical and does not describe current capability.

## Proposed V3 sequence

| Stage | Outcome | State |
| --- | --- | --- |
| Retirement | Complete former implementation preserved under `legacy/pre-redesign/` | Complete |
| V1/V2 Audits & Loaded Benchmarks | Reverted `AUD-011`, measured loaded BI 2-hop ring, M2 Q8/Q4 GEMV, symmetric NVMe, and 8 GB zero-swap limit | Complete |
| **V3 Lossless Reshaping Benchmarks** | Validated 4-way group-64 sliced experts (`192/192/128/128`): `1.62 GiB/s` 4R NVMe, `70.94 GiB/s` fused 10-expert Q4, `1.10×` straggler ratio, uniform `10 KiB` ring (`~48.8 ms` zero-SSD ceiling) | **Complete** |
| **Task 2A / 2A.1 Foundations** | `TTDDCore` & `TTDDPackage` + close 5 validation gaps & add V3 `SlicedExpertLayout` (`formatVersion = 2`) | Complete (`e61371b8`) |
| **Task 1: Source & Routing Evidence** | Verified SSDAI (`4-bit` experts, `16-bit` PLE, `8-bit` rest), fixed `ssd_bench`, fresh global slice-cache traces | Complete (`c0580f21`) |
| **M2/M3-2: Reference & Packaging** | Metal kernel oracles done; **four real V3 packages locally verified**. TTDD unsharded 32K parity is next. Node distribution remains blocked by maintenance mode | **M3-2 local complete; M2-3 next** |
| **M1/M4/M5 foundations** | BI 2-hop transport, cache/NVMe/session/prefetch components, and small CLI exist with synthetic tests | Implemented; integration gates open |
| **M4-2/M4-3: V3 Phase A Runtime** | Real one-layer GDN/QSA/sliced-MoE gate, then 48-layer 32K prefill/decode (`~8.1–8.3 tok/s` projected, ≤ 3.8 GiB zero-swap) | Pending M2 parity + M3-2 packages |
| **M5: V3 Phase B Prefetch/MTP & 10+ tok/s Gate** | Measure ~35% cross-layer predictive slice prefetch; full ≥ 10.0 tok/s correctness + zero-swap release qualification. Separate 31-tensor BF16 MTP source exists; converter and execution are open | Pending Phase A; B2 converter/execution open |

Read the [V3 reshaping benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md), [V3 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md), [V3 plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md), and [Project Tracker](Project-Tracker).

## Performance honesty

Live measurements establish a **`~48.8 ms/token` (~20.5 tok/s)** zero-SSD compute + network ceiling and **`~120–123 ms/token` (`~8.1–8.3 tok/s`)** demand-only Phase A projection using 4-way group-64 sliced experts on `41.48 GiB/node` disk (zero retraining, zero quality loss). Ten or more decode tok/s remains a gated Phase B target (requiring ~35% predictive slice prefetch and/or MTP-2/3), not an achieved result.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
