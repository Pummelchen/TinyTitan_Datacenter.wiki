# TTDD Plan V3 — Milestone & Task Tracker

## Quick Orientation (Start Here)

| Document | Purpose |
| --- | --- |
| **[Plan V3 — Architecture Design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md)** | Authoritative V3 distributed design (4-way group-64 sliced experts, uniform `10 KiB` BI 2-hop ring, ≤ 3.8 GiB zero-swap) |
| **[Plan V3 — Implementation Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md)** | High-level staged roadmap (Tasks 1–7, Phase A `~8.2 tok/s` → Phase B `≥ 10.0 tok/s`) |
| **[Plan V3 — Detailed Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md)** | Exact Swift 6.4 targets, binary layouts, 32-byte wire header, Metal shaders, trap checklist & per-task acceptance gates |
| **[V3 Reshaping Benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md)** & **[V2 Empirical Audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md)** | Measured 4-node hardware evidence (NVMe `544/816 KiB`, fused Metal Q4/Q8 GEMV, loaded Swift ring, 8 GB swap probe) |

**Target:** Qwen 3.8 Flash Next SSDAI (`4-bit` experts, `16-bit` FP16 PLE, `8-bit` rest) on 4× Mac mini M2 8 GB (`41.48 GiB/node` base disk, `≤ 3.8 GiB/node` zero-swap RAM, `≥ 10.0 tok/s` single-stream decode at 32K).

**Current published source revision:** `main` @ `80250670`. All implementation uses `main`; no feature branches or worktrees. Source code, builds, and tests live only in MacBook local project folders. Nodes contain only weights, M2 release binaries, benchmark scripts, and runtime/config files under `~/Downloads/TTDD`. V3 payload records use **16 KiB alignment**, not 4096 bytes. The 2026-11-30 live check confirmed all four nodes GUI-less, ring `1111`, default route on `en1`, and zero swap.

**Percentage method:** percentages estimate completed implementation and acceptance gates, not elapsed time. Transferred bytes, synthetic tests, or local packing alone never establish real model correctness or throughput. A task reaches **100%** only when its complete gate is green.

---

## Milestone Progress

| Milestone | Scope | Progress | Gate |
| --- | --- | --- | --- |
| **M0 — Foundations** | `Core`, `Package` (`formatVersion = 2`, `SlicedExpertLayout`) | **100% — 2 / 2 Done** | `swift test` 30/30 green (`e61371b8`) |
| **M1 — Containment & Transport** | Symlink containment, `Transport` BI 2-hop ring, `ssd_bench` fix | **100% — 4 / 4 Done** (`94123afb`) | 4-rank loopback bit-exact (37/37 green); measured NVMe and loaded-ring reports published |
| **M2 — Metal Kernels & Reference** | `MetalBackend` inline Q8, fused 10-expert Q4, GDN/QSA/HC/PLE | **88%** | All 12 composed operators and fixed-FP16 unsharded reference have scoped tests; real SSDAI/TT parity and separate KV8 qualification remain open |
| **M3 — SSDAI Source & V3 Packer** | Verified SSDAI receipt/50-prompt TT check, `Packer`, distribution and node verification | **80%** | Local base/BF16 MTP packs passed. Node2/node4 base receipt hashes match; node1 base is full-size but unverified; node3 base is incomplete. Strict loader, MTP distribution, and functional gates remain |
| **M4 — 4-Node Runtime (Phase A)** | Global cache, NVMe, `SessionState`, 1-layer gate, 48-layer 32K | **55%** | Full serial tests passed (228, 4 skipped), but independent review found missing per-token embeddings, unbounded prefill/checkpoint memory, absent production composition, and distributed recovery gaps. Blocking fix round is active |
| **M5 — CLI, OpenAI API, ANE Prefill, Phase B & 10+ tok/s Gate** | `CLI`, runtime/service wiring, ANE prefill, predictive prefetch, MTP, release qualification | **34%** | Packing/info/Metal checks and prefetch/MTP primitives exist; verify/run/serve commands, ANE prefill, real wiring, endpoint qualification, and sustained throughput remain |
| **M6 — Post-Release & Cluster Scaling** | Dedicated switch LAN control plane, 8-node scaling study | **0% — Planned** | Starts after release qualification |

---

## Task List (Sorted by Execution Order)

Every task ID links to its specification and acceptance gate in the [Plan V3 Coding Blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md).

### M0 — Core & Package Foundations

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M0-1** | Core identity, ranks, SHA-256 digests, canonical JSON | `Core` | **100%** | **Done** (`c355b614`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m0-1-core-identity--canonical-digest-primitives-core) |
| **M0-2** | Plan V3 `SlicedExpertLayout`, `formatVersion = 2`, validation fixes | `Package` | **100%** | **Done** (`e61371b8`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m0-2-plan-v3-package-contracts--validation-hardening-package) |

### M1 — Containment, Transport & NVMe Benchmark Fix

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M1-1** | Symlink-safe path containment under node root | `Package` | **100%** | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-1-symlink-safe-path-containment-package) |
| **M1-2** | Direct-link TCP socket and 32-byte `WireFrameHeader` | `Transport` | **100%** | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-2-direct-link-tcp-socket--wire-framing-transport) |
| **M1-3** | Uniform bidirectional 2-hop ring collectives | `Transport` | **100%** | **Done** (`94123afb`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m1-3-uniform-bidirectional-2-hop-ring-collectives-transport) |
| **M1-4** | Fix cold SSD benchmark; archive full node performance evidence | `benchmark/` | **100%** | **Done** — 2R SSD preferred, qualified ANE ~6.7 TOPS, loaded ring ~16 ms | [Current report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-current-node-performance.md) |

### M2 — Metal Kernels & Unsharded Reference

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M2-1** | Metal context, buffer pool, inline group-64 Q8 dense GEMV | `MetalBackend` | **100%** | **Done** (`5a0ac126`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-1-metal-context--inline-group-64-q8-dense-gemv-metalbackend) |
| **M2-2** | Fused 10-expert sliced Q4 MoE kernels | `MetalBackend` | **100%** | **Done** (`5a0ac126`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-2-mandatory-fused-10-expert-sliced-q4-moe-kernels-metalbackend) |
| **M2-3** | GDN/QSA/HC/PLE kernels and 32K parity | `MetalBackend` | **65%** | **In Progress:** operators/reference implemented; common raw-token FP16 captures, comparator/tolerances, real 32K parity, and separate KV8 qualification remain. Reference execution uses the 24 GB MacBook per TRAP 5 | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m2-3-gdn-qsa-hc-ple-kernels--unsharded-32k-parity-metalbackend) |

### M3 — Verified SSDAI Source & V3 Reshaping Packer

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M3-1** | Freeze verified SSDAI receipt, TT 50-prompt check, and `3.364 tok/s` M3 reference baseline | `docs/`, `benchmark/` | **100%** | **Done** (`c0580f21`) | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m3-1-freeze-verified-ssdai-source-receipt--routing-traces) |
| **M3-2** | Deterministic packer, strict loader, base/MTP distribution, and functional node verification | `Packer` | **60%** | **In Progress:** local packs passed; node2/node4 base hashes match, node1 base awaits hashes, node3 base is incomplete, MTP distribution is partial. Add `ttdd verify`; then prove all manifests, hashes, coverage, and real functional execution. Local packed outputs/original MTP may be deleted only after every node passes | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m3-2-deterministic-v3-reshaping-packer--strict-loader-packer) |

#### M3-2 Per-Node Weight Package Sync

Live byte snapshot, 2026-11-30. Percentages are received bytes / complete local package bytes; **100% transfer does not imply hash or functional approval**.

| Node | Base Transfer | Base SHA-256 | MTP Transfer | MTP SHA-256 | Functional Gate |
| --- | ---: | --- | ---: | --- | --- |
| node1 | **100.00%** | Pending strict/full hash run | **0.00% — local overlay verified; deployment pending** | Pending | Pending |
| node2 | **100.00%** | Receipt payload hashes passed; strict loader pending | **0.00% — local overlay verified; deployment pending** | Pending | Pending |
| node3 | **73.75%** | Pending | **0.00% — local overlay verified; deployment pending** | Pending | Pending |
| node4 | **100.00%** | Receipt payload hashes passed; strict loader pending | **0.00% — local overlay verified; deployment pending** | Pending | Pending |

### M4 — 4-Node Distributed Runtime & Phase A

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M4-1** | Synchronized cache, `F_NOCACHE` NVMe, 32K state, checkpoint and memory telemetry | `Runtime` | **80%** | **Review Fix In Progress:** local rollback/validation passed, but the checkpoint representation duplicates expert/session data through JSON/base64 and cannot meet the real memory envelope. Replace it with bounded, nonduplicated state and prove capacity-scale behavior | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-1-synchronized-global-expert-cache--4-reader-nvme-streamer-runtime) |
| **M4-2** | One-layer GDN/QSA hybrid gate with sliced MoE and ring collectives | `Runtime` | **50%** | **Implemented; Real Gate Pending:** requires approved runner, verified packages, and real M2-3 references | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-2-one-layer-hybrid-gate-gdn--qsa--4-way-sliced-moe-runtime) |
| **M4-3** | Full 48-layer Phase A, chunked 32K prefill, checkpoint/restore | `Runtime` | **30%** | **Blocking Review Fixes:** embed every token, bound prefill results/checkpoints, implement production backend composition and distributed abort/recovery, validate checkpoint identity/consistency, and stop on terminal final-prefill output. Real 48L gates remain | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m4-3-full-48-layer-phase-a-runtime-32k-prefill--checkpointing-runtime) |

### M5 — CLI, OpenAI API, ANE Prefill, Phase B & 10+ tok/s Qualification

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M5-1** | Unified `verify`/`pack`/`bench`/`run` CLI, M2 deployment, timing ledgers, and OpenAI-compatible endpoint | `CLI` | **60%** | **In Progress:** reviewed M2 builder and strict `ttdd verify` are published (`80250670`), with 10/10 focused and 238-test/4-skipped full-suite evidence. Node verification, final integrated rebuild/deployment, real run/serve commands, and endpoint validation remain | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-1-unified-cli--cluster-diagnostics-cli) |
| **M5-2** | Phase B1 cross-layer predictive SSD prefetch | `Runtime` | **40%** | **Core Implemented:** real wiring, output invariance, memory gate, and paired loaded benchmarks remain | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-2-phase-b1--cross-layer-predictive-ssd-prefetch-runtime) |
| **M5-3** | Phase B2 BF16 MTP and final ≥10 tok/s qualification | `Runtime` | **35%** | **Overlay Redesign In Progress:** original MTP is 5.214 GB total and must not be deployed as another full model per node. Base-bound BF16 MTP-only overlays are being built/tested; real draft execution, K=2–3, lossless acceptance, and sustained 32K qualification remain. `phaseB2Ready=false` | [Report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-30-mtp-integration-report.md) |
| **M5-4** | Required ANE distributed prefill for all GDN/QSA/HC/PLE and streamed-MoE stages | `Runtime` | **0%** | **Required, Not Implemented:** fixed-shape ANE graph partitions, bounded 32K chunks, exact discrete/FP16 parity, proven ANE assignment on every graph, and ≤3.8 GiB zero-swap loaded measurements remain. Metal prefill does not satisfy this gate | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m5-4-ane-distributed-prefill-required) |

### M6 — Post-Release & Cluster Scaling

| ID | Task | Target | Progress | Status | Spec & Gate |
| --- | --- | --- | --- | --- | --- |
| **M6-1** | Dedicated switch LAN control plane | Infra / `Transport` | **0%** | Planned post-release | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m6-1-dedicated-switch-lan-control-plane-offload-admin-traffic-from-tb4-ring) |
| **M6-2** | 8-node cluster scaling investigation | `docs/redesign/`, `benchmark/` | **0%** | Planned post-release | [Details](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md#m6-2-8-node-cluster-scaling-investigation-4-mac-minis) |
