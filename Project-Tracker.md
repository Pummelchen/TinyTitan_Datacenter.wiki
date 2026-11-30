# TTDD Plan V3 — Milestone & Task Tracker

## Quick Orientation (Start Here)

| Document | Purpose |
| --- | --- |
| **[Plan V3 — Architecture Design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md)** | Authoritative V3 distributed design (4-way group-64 sliced experts, uniform `10 KiB` BI 2-hop ring, ≤ 3.8 GiB zero-swap) |
| **[Plan V3 — Implementation Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md)** | High-level staged roadmap (Tasks 1–7, Phase A `~8.2 tok/s` → Phase B `≥ 10.0 tok/s`) |
| **[Plan V3 — Detailed Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md)** | Exact Swift 6.4 targets, binary layouts, 32-byte wire header, Metal shaders, trap checklist & per-task acceptance gates |
| **[V3 Reshaping Benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md)** & **[V2 Empirical Audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md)** | Measured 4-node hardware evidence (NVMe `544/816 KiB` 4R, fused Metal Q4/Q8 GEMV, loaded Swift ring, 8 GB swap probe) |

**Target:** Qwen 3.8 Flash Next SSDAI (`4-bit` experts, `16-bit` FP16 PLE, `8-bit` rest) on 4× Mac mini M2 8 GB (`41.48 GiB/node` disk, `≤ 3.8 GiB/node` zero-swap RAM, `≥ 10.0 tok/s` single-stream decode at 32K).

**Current source revision:** `main` @ `d4695221`. **Operational gate:** maintenance mode is over. Node access and contained distribution are permitted after live ring/fan/Tailscale/Wi-Fi/memory/process readiness checks. All node files remain under `~/Downloads/TTDD`. Source code, builds, and tests live only in the MacBook local project folders; nodes contain only weights, M2 release binaries, benchmark scripts, and runtime/config files. V3 payload records use **16 KiB alignment**, not 4096 bytes. The 2026-11-30 live check confirmed all four nodes GUI-less, ring `1111`, default route on `en1`, and zero swap.

---

## Milestone Progress

| Milestone | Scope | Progress | Gate |
| --- | --- | --- | --- |
| **M0 — Foundations** | `Core`, `Package` (`formatVersion = 2`, `SlicedExpertLayout`) | **2 / 2 Done** | `swift test` 30/30 green (`e61371b8`) |
| **M1 — Containment & Transport** | Symlink containment, `Transport` BI 2-hop ring, `ssd_bench` fix | **4 / 4 Done** (`94123afb`) | 4-rank loopback bit-exact (37/37 green); 4-node 816 KiB NVMe `1.56–1.62 GiB/s` |
| **M2 — Metal Kernels & Reference** | `MetalBackend` inline Q8, fused 10-expert Q4, GDN/QSA/HC/PLE | **Reference Implemented; Real Model Parity Open** (`9dd8cb07`) | All 12 composed operators and the fixed-FP16 unsharded reference have scoped tests; real SSDAI/TT output parity and separate KV8 qualification remain open |
| **M3 — SSDAI Source & V3 Packer** | Verified SSDAI receipt/50-prompt TT check, `Packer` + UTC SHA-256 audit log | **Local Pack Done; Distribution In Progress** | Corrected base and BF16 MTP packages passed local strict/post-publication verification. Node2/node4 base payloads match all receipt SHA-256 hashes; strict `PackageLoader` validation is still pending. Node1/node3 and node1 reference-source staging are incomplete. No node is strictly verified yet |
| **M4 — 4-Node Runtime (Phase A)** | Global cache, NVMe, `SessionState`/telemetry, 1-layer gate, 48-layer 32K | **Runner Implemented; Transactional Review Open** (`21b53461` local) | Full runner exists locally on node4; restore/checkpoint atomicity fixes and fresh review are required before integration. Real layer, 48L, recovery, and zero-swap gates remain open |
| **M5 — CLI, Phase B & 10+ tok/s Gate** | `CLI`, predictive slice prefetch (B1), MTP-2/3 (B2), release qualification | **0.7 / 3** (`a4f1c2db`) | `ttdd` CLI (`info`, `metal-check`) & `PredictivePrefetcher` core done; Phase B wiring gated on M4 |
| **M6 — Post-Release & Cluster Scaling** | Dedicated switch LAN control plane, 8-node (+4 Mac minis) scaling study | **0 / 2 Planned** (`a55f63b7`) | Post-release optimization & scaling roadmap |

---

## Task List (Sorted by Execution Order)

Every task ID links directly to its exact specification, file paths, binary/kernel contracts, and acceptance gate in the [Plan V3 Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md).

### M0 — Core & Package Foundations

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M0-1** | Core identity, ranks, SHA-256 digests, canonical JSON | `Core` | **Done** (`c355b614`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m0-1-core-identity--canonical-digest-primitives-core) |
| **M0-2** | Plan V3 `SlicedExpertLayout` (`192/192/128/128`), `formatVersion = 2`, 5 validation fixes | `Package` | **Done** (`e61371b8`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m0-2-plan-v3-package-contracts--validation-hardening-package) |

### M1 — Containment, Transport & NVMe Benchmark Fix *(Source-Independent — Ready Now)*

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M1-1** | Symlink-safe path containment under node root (`~/Downloads/TTDD`) | `Package` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-1-symlink-safe-path-containment-package) |
| **M1-2** | Direct-link TCP socket (`TCP_NODELAY`, 4 MiB buffers) & 32-byte `WireFrameHeader` | `Transport` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-2-direct-link-tcp-socket--wire-framing-transport) |
| **M1-3** | Uniform bidirectional 2-hop ring (`allReduceFP32`, `broadcast`, `allGather`, `globalArgmax`) | `Transport` | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-3-uniform-bidirectional-2-hop-ring-collectives-transport) |
| **M1-4** | Fix `ssd_bench.py` `F_NOCACHE` write pollution; archive V3 slice baselines and current full CPU/RAM/GPU/ANE/SSD/TB4 re-measurement | `benchmark/` | **Done** — [current report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-current-node-performance.md); 2R SSD preferred, qualified ANE ~6.7 TOPS, loaded ring ~16 ms | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-4-fix-cold-nvme-benchmark-benchmarkssd_benchpy) |

### M2 — Metal Kernels & Unsharded Reference *(24 GB MacBook)*

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M2-1** | Metal context, 16 KiB buffer pool & inline group-64 Q8 dense GEMV | `MetalBackend` | **Done** (`5a0ac126`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-1-metal-context--inline-group-64-q8-dense-gemv-metalbackend) |
| **M2-2** | Mandatory fused 10-expert sliced Q4 MoE kernels (`gate_up_swiglu` + `down_accum`) | `MetalBackend` | **Done** (`5a0ac126`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-2-mandatory-fused-10-expert-sliced-q4-moe-kernels-metalbackend) |
| **M2-3** | GDN/QSA/HC/PLE kernels & 32K parity | `MetalBackend` | **In Progress — Real Model Gate** (`9dd8cb07`): composed operators and fixed-FP16 unsharded reference are implemented with scoped tests. Capture same-source TT traces and run the fixed-FP16 reference on the 24 GB MacBook (Plan V3 TRAP 5); coding/node tests stay on the minis. Establish common raw-token captures and tolerances, prove real FP16 parity, then qualify KV8 separately | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-3-gdn-qsa-hc-ple-kernels--unsharded-32k-parity-metalbackend) |

### M3 — Verified SSDAI Source & V3 Reshaping Packer

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M3-1** | Freeze verified SSDAI source receipt (`4-bit` experts, `16-bit` PLE, `8-bit` rest), UTC SHA-256 checksums, 50-prompt TT check (`-ram 12`, 32K KV8) & `3.364 tok/s` baseline | `docs/`, `benchmark/` | **Done** (`c0580f21`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m3-1-freeze-verified-ssdai-source-receipt--routing-traces) |
| **M3-2** | Deterministic V3 reshaping packer, `SSDAIReader`, UTC SHA-256 audit log, strict `PackageLoader` & 4-node distribution | `Packer` | **In Progress — Distribution & Node Verification** — local corrected base/BF16 MTP packs passed; node2/node4 base payloads match receipt hashes (strict loader pending), node1/node3 transfers incomplete. Add `ttdd verify`, distribute base and BF16 MTP packages, then strictly verify each package, four-manifest cluster identity, and real functional loading/execution. Only after all four pass may MacBook packed outputs and original MTP source be deleted; verified base/derived SSDAI reference sources remain. No execution claim | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m3-2-deterministic-v3-reshaping-packer--strict-loader-packer) |

### M4 — 4-Node Distributed Runtime & Phase A *(Target: ~8.2 tok/s Demand-Only)*

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M4-1** | Synchronized global expert cache (`2,035–2,345` slots), `F_NOCACHE` NVMe streamer, 32K `SessionState`, `Checkpoint` & swap/footprint telemetry | `Runtime` | **Implemented; Review Fix In Progress** (`9dd8cb07`, node4 `21b53461`): cache-byte rollback, bounded QSA state, and demand-growth adapters are present; transactional restore and exhaustive cache-checkpoint validation are being fixed test-first. Real zero-swap gate pending | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-1-synchronized-global-expert-cache--4-reader-nvme-streamer-runtime) |
| **M4-2** | One-layer hybrid gate (GDN + QSA + 4-way sliced MoE, 2 CBs + 2× `10 KiB` ring) | `Runtime` | **Implemented; Real Gate Pending** (node4 `21b53461`): requires approved runner, strictly verified packages, and real M2-3 reference captures | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-2-one-layer-hybrid-gate-gdn--qsa--4-way-sliced-moe-runtime) |
| **M4-3** | Full 48-layer Phase A runtime, chunked 32K prefill, full-state checkpoint/restore | `Runtime` | **Implemented; Not Yet Approved** (node4 `21b53461`): bounded transactional prefill and BF16 MTP adapters exist; restore fixes, combined tests, real 48L parity, recovery, and zero-swap evidence remain | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-3-full-48-layer-phase-a-runtime-32k-prefill--checkpointing-runtime) |

### M5 — CLI, Phase B Prefetch/MTP & 10+ tok/s Release Qualification

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M5-1** | Unified CLI (`verify`, `pack`, `bench-ring`, `bench-nvme`, `run-layer`, `run`) & timing ledgers | `CLI` | **In Progress** — `info`, `metal-check`, and packing exist; add strict local/cluster `verify`, then wire real layer/run commands after M2–M4 gates | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-1-unified-cli--cluster-diagnostics-cli) |
| **M5-2** | Phase B1: Cross-layer predictive SSD slice prefetch (target ≥ 35% hidden → ≥ `10.4 tok/s`) | `Runtime` | Core Done (`a4f1c2db`) *(wiring & bench gated on M4-3)* | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-2-phase-b1--cross-layer-predictive-ssd-prefetch-runtime) |
| **M5-3** | Phase B2: Qwen 3.8 MTP speculative decoding & final release qualification | `Runtime` | **Source Integrated & Packed; Execution Open** — verified 1,110-tensor BF16 clone and four local `present_packed` packages (46.5655–46.5658 GiB/node) complete; node distribution and functional verification pending. Implement official draft state/dataflow at K=1 before K=2–3. `phaseB2Ready=false`; no speed claim | [Report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-30-mtp-integration-report.md) |

### M6 — Post-Release & Cluster Scaling

| ID | Task | Target | Status | Spec & Gate |
| --- | --- | --- | --- | --- |
| **M6-1** | Dedicated switch LAN control plane: connect all 4 Mac mini LAN ports to a switch and offload admin/SSH/telemetry traffic off the TB4 ring | Infra / `Transport` | Planned (Post-Release) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m6-1-dedicated-switch-lan-control-plane-offload-admin-traffic-from-tb4-ring) |
| **M6-2** | 8-node cluster scaling investigation: model & benchmark speed, RAM/NVMe, and collective benefits of adding 4 more Mac minis | `docs/redesign/`, `benchmark/` | Planned (Post-Release) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m6-2-8-node-cluster-scaling-investigation-4-mac-minis) |
