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
| M5-1 — CLI & OpenAI service | Unified commands, telemetry, persistent four-rank HTTP/SSE, chat templates with the reasoning split, distributed sampling, live failure/recovery | **100% — service scope qualified** |
| M5-2 — Predictive prefetch | Implemented, measured, and rejected: 17,484 predictions produced 0 scheduled reads and both pairs were slower. Two new opt-in switches (`TTDD_MISS_WAVE`, `TTDD_MISS_EARLY_PF`) exist on `main` and are **unmeasured** | **100% — rejected; new switches unmeasured** |
| M5-3 — MTP & final qualification | **MTP dropped.** Current qualified single-stream TP4 decode is **11.31–11.37 tok/s** at the 3,392 budget (4,070 dual-stride slots/node). The deployed `ec369820…` binary built from `34c5f8e7` has **not** been re-measured (a 32K attempt returned `contextOverflow`). Gaps: GPU/host dispatch, expert I/O, ring tail | **75% — 20 tok/s unachieved, not ring-bound** |
| M5-4 — Hybrid prefill integration | Four-rank pipeline loads 15/15 artifacts; device placement is unrestricted; composed GDN/QSA/shared/routed integration and 32K gates remain | **85% — implementation and 32K gates remain** |
| Mistral 5 Nano zero-swap unified engine & 1M/vision/URL API parity (2026-12-20..23) | `ttdd serve --engine mistral` on `NanoDistributedBackend`: `14.00–14.19 tok/s` warm decode (`0` swap), 1M context, Pixtral vision/PDF/video, XGrammar/logprobs, SSE prefill keepalive + lockstep disconnect, TB4 auto-cable discovery, `ttdd-monitor v73` | **100% — online production service (`:8089`)** |
| **Phase 1A Plan — Nano Single-Session `K = 0` `>15 tok/s` & Long-Context (`S0`–`S5`)** | [Phase 1A Single-Session Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-23-nano-phase1-single-session-plan.md): 4-rank `[NANO-PROF]`/`Swapins` (`S0`), async Rank-0 SSE (`S1`), CPU AMX `SpecRouter` + CB coalescing (`S2`), non-polluting prefill L1 + LBA prefetch (`S3`), overlapped hot/cold `>16K` DCP (`S4`), `ttdd-test` promotion (`S5`) | **Planned — Stage 1 (`>15 tok/s`)** |
| **Phase 1B Plan — Clean-Sheet TTDD Drafting Engine (MTP v2 `20–26+ tok/s`, `D0`–`D3`)** | [Clean-Sheet MTP v2 Drafting Engine Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-23-nano-drafting-engine-mtp-v2-plan.md): TP4-sharded `mtp_linear` + `expertSlab`-mounted `mtp_experts.bin` + `24.5 MiB` shortlist `lm_head` (`T_draft(3) ≤ 13.5 ms`), `batch2..4` causal verify + in-SRAM checkpointed GDP zero-replay rollback (`T_verify(4) ≤ 84 ms`), single-hop lossless `min_p` rejection sampler + adaptive `K` gate | **Planned — Stage 2 (`20–26+ tok/s` single-session)** |
| **Phase 2 Plan — Nano 4-Session Continuous Batching (`M1`–`M5`)** | [Phase 2 Four-Session Plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-23-nano-phase2-four-session-plan.md): 4-slot `NanoSessionSlot[0..3]` `<4,342 MiB` `IOGPU` (`M1`), reuses Phase 1B `batch2..4` BF16 GEMM + `uniqueExperts` MXFP4 with adaptive `MTP v2` (`D = 1..2`) ↔ `K = 0` (`D = 3..4`) scheduling (`M2`–`M4`), `D = 1,2,4` qualification (`M5`) | **Planned — Stage 3 (after Phase 1B)** |
| M6-3 — Vision input | 75/75 JPEG/PDF/MP4 on the Metal tower, GPU/CPU parity 1.08e-05, four-rank serving turns | **Qualified — media on the pipeline path and reference-logit parity remain follow-ups** |
| M6 — Post-release | LAN control plane, eight-node study | **0% — planned** |

## M5 execution order

1. **Benchmark cache and verification overhead by paired A/B.** The matched 2,240-slot sweep is complete: K=0 is fastest at 2.273/2.386 tok/s versus K=1 1.083, K=2 1.055, and K=3 0.912. Keep only reproducible output-invariant wins; keep the resolved reduced-sidecar pre-FC investigation closed.
2. **Optimize by paired A/B.** Reduce measured GPU, NVMe, ring, and host overheads only through reproducible, output-invariant, zero-swap wins. The transient source-loss START failure is root-caused and physically recovered (`2845feb2`).
3. **Complete M5-4 integration.** Choose device placement by measured performance and correctness, then pass composed/discrete correctness followed by distributed 32K gates. Device placement is unrestricted.
4. **Pipelined raw L2 is shipped and deployed** (`fc9d218c`, 3.190 tok/s; 2.969 post-reboot). The QSA split attributes 23.0 ms/token to sparse attention; indexer-score parallelism gave no gain and a two-pass sparse rewrite failed token parity. The measured expert-NVMe floor (78–84 ms/token) caps decode at ~11.9–12.8 tok/s even with a free host/GPU, so **≥20 tok/s requires a model/hardware/architecture decision**, not another kernel tweak. Qualify 32K correctness with zero swap and ≤5,222.4 MiB/node separately.

## Performance honesty

The current qualified single-stream TP4 result is **11.31–11.37 tok/s** (paired candidate peak 11.38) at the 3,392 budget (4,070 dual-stride slots/node), with exact five-token parity and zero new swap. The 2.392 tok/s K=0 ledger on `a65d519f`, the recorded 2.789 tok/s measurement, and the interim 1.886/2.215 tok/s points are historical baselines. Historical projections and isolated hardware ceilings are not achieved end-to-end throughput. **MTP is dropped**: the matched-cache sweep (K=0 2.273/2.386, K=1 1.083, K=2 1.055, K=3 0.912 tok/s) shows no acceleration. The deployed `ec369820…` binary built from `34c5f8e7` has **not** been re-measured; see the [main state reconciliation](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-main-state-reconciliation.md) and the [promoted bf16 page](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-12-promoted-bf16-weights.md).

**TT** means single-Mac TinyTitan. **TTDD** means TinyTitan Datacenter.
