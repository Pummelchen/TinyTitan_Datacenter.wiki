<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Architecture

> [!IMPORTANT]
> TTDD has a **proposed V2 clean-sheet architecture (2026-11-29)**, not an approved or implemented engine. Source-independent Task 2A manifest/ownership foundations exist in `TTDDCore` and `TTDDPackage`; the previous implementation remains reference-only under `legacy/pre-redesign/`.

## Proposed V2 hybrid decomposition

Every node participates in every layer. The design rejects a serial four-stage layer pipeline for single-stream throughput and avoids replicating the entire dense backbone on 8 GB nodes.

- **Dense operators (48 collectives/token):** column/head-sharded projections and row-parallel outputs with **48** deterministic 10 KiB block-output collectives per token. V1's `AUD-011` (which added 36 extra GDN scalar collectives) was **reverted** after checkpoint and Metal kernel verification confirmed `linear_attn.norm.weight` is strictly per-head `BF16 [128]`.
- **Bidirectional 2-hop compact ring collectives:** Both dense (`10 KiB`) and expert (`~25–30 KiB` owned-slots only) exchanges run simultaneously clockwise and counter-clockwise over the four direct Thunderbolt 4 links in **2 hops** (zero IP forwarding, bit-deterministic rank/slot reduction order).
- **Routed experts & straggler elimination:** Real Qwen 3.8 trace simulation proved that single-owner per-layer synchronous barriers impose a **~2.05× straggler SSD penalty**, bounding demand-only single-owner streaming below 10 tok/s even with a clairvoyant Belady OPT cache (~6.9 tok/s). V2 adds **on-disk buddy (2-copy, 57.3 GiB) or full (4-copy, 89.0 GiB) routed-expert replication** with **deterministic per-layer load-balanced evaluator election** (using ~180 GiB free SSD per node without adding RAM) plus phased **cross-layer predictive SSD prefetch** and **Qwen 3.8 MTP speculative decoding**.
- **PLE:** four n-gram heads per node (23.84 GiB/node), a 5 KiB bidirectional 2-hop row all-gather, then replicated PLE projections and dilated conv before layer 1's GDN body.
- **HC & QSA:** replicate small HC input-mix projections (evaluating 4-bit HC mixers for −303 MiB RAM and −4.3 ms/tok), shard 24 QSA query heads with pairwise KV ownership, and replicate the 4-head indexer while dropping raw indexer keys once 4-token blocks are pooled (−96 MiB/node).
- **Embedding & LM head:** stream `embed_tokens` on demand from SSD (−161 MiB/node) and shard `lm_head` across 4 nodes (`1.76 ms` measured on M2).
- **Footprint:** tightened to **≤ 3.6–3.8 GiB/node** zero-swap physical footprint after live 8 GB macOS 27.2.1 probing showed swap triggers at 4.5 GiB of incompressible Metal buffers.

Read the complete [V2 architecture design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v2.md) and [V2 empirical audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md).

## V2 measured basis (2026-11-29)

Live measurements collected across `node1`–`node4` (all hardware-identical `Mac14,3` M2 8 GB with `APPLE SSD AP0256Z`):

- **Native Swift 4-node Thunderbolt ring (loaded under concurrent SSD + Metal):** V2 full-token comm (48 dense BI + 48 compact 30 KiB expert BI + embed/PLE/argmax) measured **`18.63 ms` p50 / `19.64 ms` p99** (only +0.54 ms vs idle `18.09 ms`), cutting V1's schedule (`36.89 ms` loaded / `90.15 ms` idle) by 2×–5×.
- **M2 Metal Q8/Q4 GEMV (`node1`):** `21.25 ms` dense + replicated + LM head (`8.87 ms` HC mixers, `6.37 ms` GDN, `2.22 ms` QSA, `1.76 ms` LM head) plus `5.12 ms` avg / `8.54 ms` straggler routed Q4 experts (~`35–39 ms` total loaded GPU including ~15% loaded memory contention and non-GEMV ops).
- **Corrected truly cold NVMe (`F_NOCACHE` write & read):** All four drives are symmetric at **`1.50–1.52 GiB/s` (1R)** and **`1.77–1.79 GiB/s` (2R, `1.45 ms/expert`)**, correcting V1 `ssd_bench.py`'s UBC write-pollution artifact (1.02–1.75 GiB/s).
- **Zero-SSD compute + network ceiling:** **`~54.6 ms/token` (`~18.3 tok/s`)**, leaving `~45.4 ms/token` for exposed SSD under the 100 ms/token gate.

## Historical references

The [V1 design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-distributed-engine-design.md), [V1 audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-architecture-audit.md), and [retired handover](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/legacy/pre-redesign/docs/handover-tinytitan.md) remain preserved for history and prior art.
