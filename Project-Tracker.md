# TTDD Plan V3 — Milestone & Task Tracker

## Quick Orientation (Start Here)

| Document | Purpose |
| --- | --- |
| **[Plan V3 — Architecture Design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md)** | Authoritative V3 distributed design (4-way group-64 sliced experts, uniform `10 KiB` BI 2-hop ring, ≤ 3.8 GiB zero-swap) |
| **[Plan V3 — Implementation Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md)** | High-level staged roadmap (Tasks 1–7, Phase A `~8.2 tok/s` → Phase B `≥ 10.0 tok/s`) |
| **[Plan V3 — Detailed Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md)** | Exact Swift 6.4 targets, binary layouts, 32-byte wire header, Metal shaders, trap checklist & per-task acceptance gates |
| **[V3 Reshaping Benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md)** & **[V2 Empirical Audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md)** | Measured 4-node hardware evidence (NVMe `544/816 KiB` 4R, fused Metal Q4/Q8 GEMV, loaded Swift ring, 8 GB swap probe) |

**Target:** Qwen 3.8 Flash Next SSDAI (`4-bit` experts, `16-bit` FP16 PLE, `8-bit` rest) on 4× Mac mini M2 8 GB (`41.48 GiB/node` disk, `≤ 3.8 GiB/node` zero-swap RAM, `≥ 10.0 tok/s` single-stream decode at 32K).

---

## Milestone Progress

| Milestone | Scope | Progress | Gate |
| --- | --- | --- | --- |
| **M0 — Foundations** | `TTDDCore`, `TTDDPackage` (`formatVersion = 2`, `SlicedExpertLayout`) | **2 / 2 Done** | `swift test` 30/30 green (`e61371b8`) |
| **M1 — Containment & Transport** | Symlink containment, `TTDDTransport` BI 2-hop ring, `ssd_bench` fix | **4 / 4 Done** (`94123afb`) | 4-rank loopback bit-exact (37/37 green); 4-node 816 KiB NVMe `1.56–1.62 GiB/s` |
| **M2 — Metal Kernels & Reference** | `TTDDMetal` inline Q8, fused 10-expert Q4, GDN/QSA/HC/PLE (24 GB MacBook) | **2.5 / 3 Core Done** (`5a0ac126`) | Inline Q8, 4-way sliced fused MoE, per-head GDN norm & HC match CPU oracle (41/41 green); 32K parity gated on M3-1 |
| **M3 — SSDAI Source & V3 Packer** | Verified SSDAI receipt/traces, `TTDDPacker` + strict `PackageLoader` | **0.5 / 2** (`3b77f52e`) | `TilePacker` bit-exact 4-node round-trip & strict `PackageLoader` green; real pack gated on M3-1 SSDAI |
| **M4 — 4-Node Runtime (Phase A)** | Synchronized global cache, 4R NVMe, 1-layer gate, 48-layer 32K prefill/decode | **0.5 / 3** (`3b77f52e`) | `GlobalExpertCache` (0-drift) & 4R `NVMeSliceReader` green; layer/48L runtime gated on M3-1 SSDAI |
| **M5 — CLI, Phase B & 10+ tok/s Gate** | `TTDDCLI`, predictive slice prefetch (B1), MTP-2/3 (B2), release qualification | **0.5 / 3** (`3b77f52e`) | `ttdd` CLI (`info`, `metal-check`) green; Phase B prefetch/MTP gated on M4 |

---

## Task List (Sorted by Execution Order)

Every task ID links directly to its exact specification, file paths, binary/kernel contracts, and acceptance gate in the [Plan V3 Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md).

### M0 — Core & Package Foundations

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M0-1** | Core identity, ranks, SHA-256 digests, canonical JSON | `TTDDCore` | **Done** (`c355b614`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m0-1-core-identity--canonical-digest-primitives-ttddcore) |
| **M0-2** | Plan V3 `SlicedExpertLayout` (`192/192/128/128`), `formatVersion = 2`, 5 validation fixes | `TTDDPackage` | **Done** (`e61371b8`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m0-2-plan-v3-package-contracts--validation-hardening-ttddpackage) |

### M1 — Containment, Transport & NVMe Benchmark Fix *(Source-Independent — Ready Now)*

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M1-1** | Symlink-safe path containment under node root (`~/Downloads/TTDD`) | `TTDDPackage` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-1-symlink-safe-path-containment-ttddpackage) |
| **M1-2** | Direct-link TCP socket (`TCP_NODELAY`, 4 MiB buffers) & 32-byte `WireFrameHeader` | `TTDDTransport` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-2-direct-link-tcp-socket--wire-framing-ttddtransport) |
| **M1-3** | Uniform bidirectional 2-hop ring (`allReduceFP32`, `broadcast`, `allGather`, `globalArgmax`) | `TTDDTransport` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-3-uniform-bidirectional-2-hop-ring-collectives-ttddtransport) |
| **M1-4** | Fix `benchmark/ssd_bench.py` `F_NOCACHE` write pollution & archive `544/816 KiB` 4R baseline | `benchmark/` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-4-fix-cold-nvme-benchmark-benchmarkssd_benchpy) |

### M2 — Metal Kernels & Unsharded Reference *(24 GB MacBook)*

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M2-1** | Metal context, 16 KiB buffer pool & inline group-64 Q8 dense GEMV | `TTDDMetal` | **Done** (`5a0ac126`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-1-metal-context--inline-group-64-q8-dense-gemv-ttddmetal) |
| **M2-2** | Mandatory fused 10-expert sliced Q4 MoE kernels (`gate_up_swiglu` + `down_accum`) | `TTDDMetal` | **Done** (`5a0ac126`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-2-mandatory-fused-10-expert-sliced-q4-moe-kernels-ttddmetal) |
| **M2-3** | GDN (per-head `[128]` norm), QSA (pooled-only indexer), HC, PLE kernels & 32K parity | `TTDDMetal` | Core Done (`5a0ac126`) *(32K parity gated on M3-1)* | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-3-gdn-qsa-hc-ple-kernels--unsharded-32k-parity-ttddmetal) |

### M3 — Verified SSDAI Source & V3 Reshaping Packer

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M3-1** | Freeze verified SSDAI source receipt (`4-bit` experts, `16-bit` PLE, `8-bit` rest) & 32K traces | `docs/`, `benchmark/` | Blocked on TT conversion | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m3-1-freeze-verified-ssdai-source-receipt--routing-traces) |
| **M3-2** | Deterministic V3 reshaping packer (`41.48 GiB/node`) & strict `PackageLoader` | `TTDDPacker` | Core Done (`3b77f52e`) *(real pack gated on M3-1)* | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m3-2-deterministic-v3-reshaping-packer--strict-loader-ttddpacker) |

### M4 — 4-Node Distributed Runtime & Phase A *(Target: ~8.2 tok/s Demand-Only)*

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M4-1** | Synchronized global expert cache (`2,035–2,345` slots), 4R `F_NOCACHE` NVMe streamer, 32K state | `TTDDRuntime` | Core Done (`3b77f52e`) *(SessionState & 32K gated on M3-1)* | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-1-synchronized-global-expert-cache--4-reader-nvme-streamer-ttddruntime) |
| **M4-2** | One-layer hybrid gate (GDN + QSA + 4-way sliced MoE, 2 CBs + 2× `10 KiB` ring) | `TTDDRuntime` | Pending M4-1 | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-2-one-layer-hybrid-gate-gdn--qsa--4-way-sliced-moe-ttddruntime) |
| **M4-3** | Full 48-layer Phase A runtime, chunked 32K prefill, full-state checkpoint/restore | `TTDDRuntime` | Pending M4-2 | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-3-full-48-layer-phase-a-runtime-32k-prefill--checkpointing-ttddruntime) |

### M5 — CLI, Phase B Prefetch/MTP & 10+ tok/s Release Qualification

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M5-1** | Unified CLI (`pack`, `bench-ring`, `bench-nvme`, `run-layer`, `run`) & timing ledgers | `TTDDCLI` | Scaffold Done (`3b77f52e`) *(run/pack gated on M3-M4)* | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-1-unified-cli--cluster-diagnostics-ttddcli) |
| **M5-2** | Phase B1: Cross-layer predictive SSD slice prefetch (target ≥ 35% hidden → ≥ `10.4 tok/s`) | `TTDDRuntime` | Pending M5-1 | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-2-phase-b1--cross-layer-predictive-ssd-prefetch-ttddruntime) |
| **M5-3** | Phase B2: Qwen 3.8 MTP-2/3 speculative decoding & final `≥ 10.0 tok/s` release qualification | `TTDDRuntime` | Pending M5-2 | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-3-phase-b2--qwen-38-mtp-speculative-decoding--10-toks-gate-ttddruntime) |

### M6 — Post-Release & Cluster Scaling

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M6-1** | Dedicated switch LAN control plane: connect all 4 Mac mini LAN ports to a switch and offload admin/SSH/telemetry traffic off the TB4 ring | Infra / `TTDDTransport` | Planned (Post-Release) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m6-1-dedicated-switch-lan-control-plane-offload-admin-traffic-from-tb4-ring) |
| **M6-2** | 8-node cluster scaling investigation: model & benchmark speed, RAM/NVMe, and collective benefits of adding 4 more Mac minis | `docs/redesign/`, `benchmark/` | Planned (Post-Release) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m6-2-8-node-cluster-scaling-investigation-4-mac-minis) |
