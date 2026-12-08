<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Roadmap

Read [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) and the [Project Tracker](Project-Tracker) for exact evidence and subtask progress.

## Current sequence

| Stage | Outcome | State |
| --- | --- | --- |
| Former implementation | Preserved under `legacy/pre-redesign/` for reference only | **Complete** |
| M0 — Foundations | Core identities and V3 package contracts | **100%** |
| M1 — Containment & Transport | TB4Net-only production ring, discovery, physical collectives, hardware ledgers | **100%** |
| M2 — Metal & Reference | Twelve composed operators, exact five-token EOS parity, KV8 qualification | **100%** |
| M3 — Source & Packaging | Verified SSDAI, deterministic packages, four-node base/BF16/Q4 deployment | **100%** |
| M4 — Phase A Runtime | Qualified K=0 execution, zero swap, checkpoint/resume; 2.789 tok/s / 3,391 MiB is a pre-fix ledger | **100%** |
| M5-1 — CLI & OpenAI service | Unified commands, telemetry, persistent four-rank HTTP/SSE, live failure/recovery | **100% — service scope qualified** |
| M5-2 — Predictive prefetch | Implemented, but disabled after measured contention | **60% — not part of current performance claim** |
| M5-3 — MTP & final qualification | Pipelined raw-L2 with 2,880-slot cache deployed; K=0 now **3.433 tok/s** (exact, zero swap). Prior MTP sweep: K=1 1.083, K=2 1.055, K=3 0.912. Gaps: GPU/host dispatch, expert I/O | **72% — 20 tok/s unachieved, not ring-bound** |
| M5-4 — Hybrid prefill integration | Four-rank pipeline loads 15/15 artifacts; all narrow Metal exemptions approved; composed GDN/QSA/shared/routed integration and 32K gates remain | **85% — implementation and 32K gates remain** |
| M6-3 — Vision input | 75/75 JPEG/PDF/MP4 on the Metal tower, GPU/CPU parity 1.08e-05, four-rank serving turns | **Qualified — media on the pipeline path and reference-logit parity remain follow-ups** |
| M6 — Post-release | LAN control plane, eight-node study | **0% — planned** |

## M5 execution order

1. **Benchmark cache and verification overhead by paired A/B.** The matched 2,240-slot sweep is complete: K=0 is fastest at 2.273/2.386 tok/s versus K=1 1.083, K=2 1.055, and K=3 0.912. Keep only reproducible output-invariant wins; keep the resolved reduced-sidecar pre-FC investigation closed.
2. **Optimize by paired A/B.** Reduce measured GPU, NVMe, ring, and host overheads only through reproducible, output-invariant, zero-swap wins. The transient source-loss START failure is root-caused and physically recovered (`2845feb2`).
3. **Complete M5-4 integration.** Implement the approved hybrid placements through the fail-closed registry and pass composed/discrete correctness followed by distributed 32K gates. All narrow Metal exemptions are approved; no CPU compute, tolerance changes, blanket fallback, or decode/MTP ANE is permitted.
4. **Pipelined raw L2 is shipped and deployed** (`fc9d218c`, 3.190 tok/s; 2.969 post-reboot). The QSA split attributes 23.0 ms/token to sparse attention; indexer-score parallelism gave no gain and a two-pass sparse rewrite failed token parity. The measured expert-NVMe floor (78–84 ms/token) caps decode at ~11.9–12.8 tok/s even with a free host/GPU, so **≥20 tok/s requires a model/hardware/architecture decision**, not another kernel tweak. Qualify 32K correctness with zero swap and ≤5,120 MiB/node separately.

## Performance honesty

The current fixed-main K=0 baseline is **2.392 warmup-excluded tok/s** at a 256-token prompt, with 47/47 measured steps, 4,070 MiB/node, and zero swap. The recorded **2.789 tok/s** measurement and interim 1.886/2.215 tok/s points are historical/pre-baseline. Historical projections and isolated hardware ceilings are not achieved end-to-end throughput. Warm K=1 acceptance is 20/42 (47.6%), but its 1.894 tok/s used 1,536 cache slots versus K=0's 2,240. The matched-cache sweep is complete and shows no useful MTP acceleration; K=0 is fastest.

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
