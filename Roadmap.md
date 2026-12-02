<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

TTDD has implemented substantial **Plan V3** machinery and a physical 48-layer runner. Numerical correctness and release qualification remain open. Read [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) before using the original milestone sequence below.

## Proposed V3 sequence

| Stage | Outcome | State |
| --- | --- | --- |
| Retirement | Complete former implementation preserved under `legacy/pre-redesign/` | Complete |
| V1/V2 Audits & Loaded Benchmarks | Reverted `AUD-011`, measured loaded BI 2-hop ring, M2 Q8/Q4 GEMV, symmetric NVMe, and 8 GB zero-swap limit | Complete |
| **V3 Lossless Reshaping Benchmarks** | Validated 4-way group-64 sliced experts (`192/192/128/128`): `1.62 GiB/s` 4R NVMe, `70.94 GiB/s` fused 10-expert Q4, `1.10×` straggler ratio, uniform `10 KiB` ring (`~48.8 ms` zero-SSD ceiling) | **Complete** |
| **Task 2A / 2A.1 Foundations** | `Core` & `Package` + close 5 validation gaps & add V3 `SlicedExpertLayout` (`formatVersion = 2`) | Complete (`e61371b8`) |
| **Task 1: Source & Routing Evidence** | Verified SSDAI (`4-bit` experts, `16-bit` PLE, `8-bit` rest), fixed `ssd_bench`, fresh global slice-cache traces | Complete (`c0580f21`) |
| **M2/M3-2: Reference & Packaging** | Metal oracles, strict packaging, four-node base/overlay distribution, and hash verification are complete. Repeated 32K parity remains open | **Distribution complete; parity open** |
| **M1/M4/M5 foundations** | TB4Net-only BI 2-hop transport, exact physical collectives, four-manifest startup, cache/NVMe/session/prefetch, checkpoint identity, and full-run/layer CLIs exist | **Transport and startup qualified; model correctness open** |
| **M4-2/M4-3: V3 Phase A Runtime** | Current `main` restores frozen TT prefix `3709,5513` on every rank after the GDN correction. Longer real-reference/layer gates, genuine 32K windows, zero swap, and sustained speed remain open | **Frozen prefix passes; no Phase A qualification** |
| **M5: V3 Phase B Prefetch/MTP & 10+ tok/s Gate** | Predictive prefetch and MTP draft loading/primitives exist; one rank-local ANE QSA projection is qualified. Real MTP, complete ANE prefill, and ≥10 tok/s remain open | **Partial implementation; release gate open** |

Read the [V3 reshaping benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md), [V3 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md), [V3 plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md), and [Project Tracker](Project-Tracker).

## Performance honesty

Live measurements establish a **`~48.8 ms/token` (~20.5 tok/s)** zero-SSD compute + network ceiling and **`~120–123 ms/token` (`~8.1–8.3 tok/s`)** demand-only Phase A projection using 4-way group-64 sliced experts on `41.48 GiB/node` disk (zero retraining, zero quality loss). Ten or more decode tok/s remains a gated Phase B target, not an achieved result. The observed two-step candidate measured 1.711 tok/s and diverged from the reference; it is not comparable to the sustained 32K target. Baseline `0d99dd7b` twice matched the frozen second token; B2 and both `beca7973` runs reproducibly diverged at token 2. Current `1016cf74` restores the frozen two-token prefix after the GDN decay/beta correction, measuring 1.426529 tok/s in a short diagnostic run with incomplete-window and nonzero-swap gates still open.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
