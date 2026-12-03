<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Architecture

> [!IMPORTANT]
> TTDD implements the **V3 clean-sheet architecture**, including a physical 48-layer TB4Net runner, four-manifest startup, checkpoint/resume, qualified OpenAI serving, GPU MTP execution, and Metal I/O. M0–M4 are complete; exact five-token EOS parity is restored by `eba753fa` and reproduced by deployed `9676ca14`. The current fixed-main K=0 ledger (`a65d519f`, 256-token prompt) measures **2.392 warmup-excluded tok/s** at **4,070 MiB/node** with zero swap and a complete 47-step window; the **2.789 tok/s / 3,391 MiB** ledger is pre-fix history. The intermittent source-loss START failure is root-caused and physically recovered (`2845feb2`). M5 remains open for effective MTP acceleration (matched 2,240-slot K=0 is 2.273/2.386 tok/s versus K=1 1.083, K=2 1.055, K=3 0.912), production prefill integration, and sustained 32K ≥20 tok/s qualification. HC-down alone uses the owner-approved Metal exemption; other prefill projections remain ANE-only. The artifact pipeline loads 15/15 artifacts on every rank with strict placement and digest checks; prefill-only HC-MLP-up/router substitution passes frozen-tolerance integration and 268/268 policy RuntimeTests on `fcbb8ac0`, while the other hot paths remain open. See [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md).

## Proposed V3 hybrid decomposition (Lossless SSDAI Reshaping)

Every node participates in every layer on the confirmed SSDAI source layout (`4-bit` group-64 routed experts, `16-bit` FP16 PLE n-gram table, `8-bit` group-64 everything else quantized, `BF16` norms/convs):

- **4-Way Group-64 Sliced Routed & Shared Experts (`192/192/128/128` rotated):** Every routed expert (`640` intermediate channels = `10 × 64` groups) and shared expert is sliced strictly on existing group-64 boundaries across all 4 nodes (`rot = (layer + expert) % 4`) with **zero re-quantization, zero quality loss, and zero disk duplication** (`41.48 GiB/node` total disk). Because SwiGLU is element-wise, zero intermediate communication is needed between `gate`/`up` and `down`.
- **Synchronized Global Expert Cache + 4-Reader Parallel Slice Streaming:** All 4 nodes cache `1/4` of the exact same `~2,035–2,345` global experts (`1.31–1.51 GiB/node`). Every miss is read in parallel by all 4 SSDs (`544 KiB` or `816 KiB` 16 KiB-aligned records at `1.62 GiB/s` 4R = 98.9% of full NVMe speed), cutting the real-trace per-layer straggler ratio from **`2.05×` down to `1.10×`** (`135.8 ms → ~71–74 ms` exposed SSD).
- **Mandatory Fused 10-Expert Metal Q4 GEMV + Metal-Native Packing:** Evaluates all 10 active local slices in one Metal grid (`70.94 GiB/s`, `~4.6 ms/tok` vs `8.54 ms` whole-expert straggler) with row-interleaved `gate`+`up` and inline group-64 `weight+scale+bias` tiles.
- **Uniform `10 KiB` Bidirectional 2-Hop Ring Protocol:** Eliminates all sparse-slot expert exchange and rotating-reducer logic. Every layer executes **two identical `10 KiB` FP32 bidirectional 2-hop all-reduces** (one for GDN/QSA block output with local per-head `[128]` GDN RMSNorm; one for fused routed+shared MoE block output), totaling **`~16.8 ms/token`** loaded across 99 tiny collectives.
- **PLE, HC, QSA, Embedding, LM Head:** Four PLE heads/node (`5 KiB` BI 2-hop gather), replicated HC mixers (`1/HC` pre-folded), QSA 6 query heads/node + pairwise KV + pooled-only indexer (drops raw keys on finalized 4-token blocks, −96 MiB), on-demand SSD `embed_tokens` (−161 MiB), and sharded 8-bit `lm_head` (`1.76 ms`).
- **Footprint:** **≤ 5,120 MiB (5,368,709,120 bytes)/node** with zero host swap before/after and zero new pages swapped out. The current fixed-main K=0 ledger measures **4,070 MiB/node** with zero swap; the historical pre-fix K=0 baseline measured 3,391 MiB/node, and MTP K=1 measured **3,355.9 MiB/node** with zero swap. Final sustained 32K resource qualification remains in M5.

Read the complete [V3 architecture design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md) and [V3 reshaping benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md).

## Production transport and current qualification

Production uses explicitly bound TB4Net UDP channels with CRC32C, XOR FEC, selective NACK/ARQ, SHA-256 integrity, bounded lifecycle, and exact sender/cluster/sequence/layer/hop/length checks. Legacy TCP is removed. Physical exact-output collective tests and latency/throughput ledgers are published; these do not prove model correctness.

The physical 48-layer runner has a raw-token CLI, shared prefill/decode cache wiring, coordinated abort, whole-run watchdog, checkpoint identity, live journal recovery, and cross-rank resource reports. The persistent four-rank OpenAI service is qualified, and real GPU MTP K=1 preserves the fixed target sequence; useful warm-context acceptance remains unmeasured. Metal Fast Resource Loading streams expert slices through `MTLIOCommandQueue`. Fourteen linear stages have zero-mismatch ANE evidence, with artifact-index loading and a fail-closed backend hook implemented. HC-down uses the owner-approved Metal exemption; shared-expert DOWN and nonlinear/state graphs remain open. Production prefill integration is not complete. See [four-node evidence](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-four-node-qualification.md).

## V3 empirical basis and projections (2026-11-29)

- **Zero-SSD compute + network ceiling:** **`~48.8 ms/token` (`~20.5 tok/s`)** (`~32 ms` loaded Metal GPU + `~16.8 ms` loaded uniform `10 KiB` BI 2-hop ring), leaving `~51.2 ms/token` for exposed SSD under the 100 ms/token gate.
- **V3 Phase A (demand-only LRU, `1.44 GiB/node` = 2,240 global experts, `41.5 GiB` disk):** **`~120–123 ms/token` (`~8.1–8.3 tok/s`)** before any prefetch or MTP.
- **V3 Phase B (+ ~35% predictive slice prefetch):** **`~96 ms/token` (`10.4 tok/s`) projected**, not measured. BF16 and Q4 MTP artifacts and real K=1 execution exist, but no useful fixed-decode acceptance has been demonstrated; predictive prefetch is disabled after measured contention.

## Historical references

The [V2 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v2.md), [V2 audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md), [V1 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-distributed-engine-design.md), and [retired handover](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/legacy/pre-redesign/docs/handover-tinytitan.md) remain preserved for history and prior art.
