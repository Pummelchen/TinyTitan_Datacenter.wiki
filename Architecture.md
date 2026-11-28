<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Architecture

> [!IMPORTANT]
> TTDD has a **proposed** clean-sheet architecture, not an approved or implemented engine. The previous implementation remains reference-only under `legacy/pre-redesign/`.

## Proposed hybrid decomposition

Every node participates in every layer. The design rejects a serial four-stage layer pipeline for single-stream throughput and avoids replicating the entire dense backbone on 8 GB nodes.

- **Dense operators:** column/head-sharded projections and row-parallel outputs, with 48 deterministic block-output collectives plus 36 GDN global-RMS sum-of-squares collectives per token.
- **Routed experts:** 128 whole experts per node per layer, local SSD records and Metal cache slots, identical replicated router decisions, and ordered slot reduction.
- **Expert exchange:** rotating reducer and sparse ring all-gather are candidates; loaded Swift measurements choose between them.
- **PLE:** four n-gram heads per node, a 5 KiB row all-gather, then replicated PLE projections so full-input nonlinear gating occurs before the layer body.
- **HC:** replicate small input-mix projections to avoid invalid late collectives; shard block-output contributions.
- **QSA:** shard 24 main query heads, pairwise KV ownership, and replicate the independent four-head indexer/selection path.
- **State:** all GDN, QSA, HC, and PLE state is slot-keyed, demand-grown, and included in checkpoints. Initial context is 32K.
- **Footprint:** 4 GiB physical footprint per node is a hard design gate for prefill and decode; sustained paging fails.

The complete dependency and correctness contract is in the [architecture design](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-distributed-engine-design.md).

## Measured basis

The 2026-11-28 [hardware baseline](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-four-node-baseline.md) confirms the node1–node2–node3–node4–node1 ring, approximately 35.2 Gb/s isolated tested-direction links, 0.23–0.31 ms median inference-sized TCP echo, and substantial M2 Metal bandwidth.

Cold expert-sized SSD reads are the tighter raw limit. The sum of isolated four-node rates is 4.7515 GiB/s against 1.23779 GiB/token for all-miss routing. SSD service within 100 ms therefore requires at least 61.6% aggregate hits and about 67.0% on the slowest balanced node, before GPU and network costs. This is why routing traces and loaded one-layer measurements are early gates.

## Audit status

Two review passes corrected HC/PLE/QSA dependencies, GDN global RMS normalization, shared-expert ordering, dense buffer width, expert dispatch, token completion, memory limits, and evidence labels. Read the [architecture audit](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-28-architecture-audit.md) before implementing the proposal.

## Historical references

The [retired handover](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/legacy/pre-redesign/docs/handover-tinytitan.md), runtime design notes, and wire protocols can provide lessons and measurements. They are not the new implementation base. TT may provide Qwen geometry and conversion/reference evidence; no TT dependency is proposed.
