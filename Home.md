<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="180">

# TinyTitan Datacenter Wiki

> [!IMPORTANT]
> **Current state (2026-12-17)** — all four nodes run `ttdd` SHA-256 `57cf7cfde1dd4bfce424c812b638bfb0642d3d39ff13092303b9d7e92ca35373` (built from `81cb7dd0`) under the root LaunchDaemon and 60-second per-rank supervisor; the last `/ready` check returned 200. Source HEAD on `audit/2026-12-14` is [`4a133677`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/4a133677): tool-call history fix, Q8 rollback retirement, Vision ANE validation/fallback hardening, the 2026-12-16 API conformance/hardening/gap-closure/live-streaming/Qwen4 compatibility passes, the distributed XGrammar token-mask / live tool-item SSE pass, the opt-in Qwen Cloud gateway with first-class `preserve_thinking`, the [node1 LLM tooling prerequisites](Node1-LLM-Tooling) audit, the OpenAI/Anthropic API-reference gap scan, the optional node1 local-toolchain install, the Batch A/stateful API feature implementation, Qwen Cloud image/embedding provider routes, OpenAI background Responses/cancel, prompt-cache TTL enforcement, Anthropic context editing/on-demand and threshold compaction and OpenAI Responses standalone compaction/explicit trigger, stateless and chained context_management thresholds, and core Qwen Cloud-backed vector stores/file batches/filtered search and one-shot Responses file_search retrieval and local Qwen Cloud-backed web search. Vision ANE MLP is the default (Metal fallback); the deployed binary predates the Vision hardening and API commits. `ttdd-monitor` is v44.
>
> **Current assets (2026-12-16 cleanup)** — Q8 text weights are removed and no rollback is planned; only the shared tokenizer and vision sidecars remain under `models/qwen38-flash-next-hybrid-q8`. Node1 retains `release-tool-history-81cb7dd0` for compiling. Free space is 66 / 87 / 85 / 88 GiB on node1–node4. NTP is verified within ±4 ms on all four nodes and the MacBook.
>
> **Prior performance evidence (2026-12-13)**
> - **Single-Stream TP4 Decode:** **11.31–11.37 tok/s** default (**11.38 tok/s** paired peak) at the safe **3,392 budget (4,070 dual-stride 544/816 KiB slots/node)** with 2,500 µs BPF receive-spin (`62e00355`), **ticket-buffer sync** is **opt-in** on current `main` (`TTDD_TICKET_SYNC=1`); the `99b971ec` default-on adoption was reverted by `fa7fe46c` and re-adoption requires a fresh paired A/B on the `39c298d5` cache-flush-fixed path, exact 5/5 parity `[3709, 5513, 4961, 328, 248044]`, and zero new swap. [12 tok/s Campaign](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-decode-12tok-campaign.md) · [Host/Kernel/Ring Findings](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-09-host-kernel-ring-findings.md).
> - **Prefill-Only LZMESH — now the default (`a7b6bcc8`):** compressed PlanarZeroScatter + LZMESH during prefill, uncompressed planar during decode, resolving `~/Downloads/TTDD/lzmesh/rank<N>` and `~/Downloads/TTDD/lzmesh-raw/rank<N>`; `TTDD_EXPERT_LZMESH=0` opts out and `TTDD_LZMESH_PREFILL_ONLY=0` restores full-LZMESH decode. Frozen 5/5 gate exact on all ranks; on beat off in both paired runs (−67.5/−70.8 ms prefill, −0.87/−3.76 ms/token). [Experiments](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-post-lzmesh-experiments.md).
> - **Media & APIs:** **75/75** corpus files (hash-named 25 JPEG + 25 PDF + 25 MP4, `ab835d56`) pass through the Metal vision tower (GPU/CPU parity `1.08e-05`, **372.9 MiB peak** at the 1024 PDF raster); OpenAI Chat/Responses and Anthropic Messages endpoints are implemented (`02e5771a`). [Media Qualification](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-media-input-qualification.md).
> - **Transport & Policy:** Raw-L2 TB4Net stall recovery qualified (`7b828404`: 70/70 fresh starts, 100/100 duplex, 0 errors/retransmits/FEC). **MTP is dropped.** **`node1`** is nominated for builds (`TB4NetC` always `-O2`). Canonical user benchmark prompt: `"difference swift vs c++ in detail in 10 chapters"`.
> - **Reconciliation (2026-12-11):** the four undocumented 2026-12-09/10 commits are recorded in [Main state reconciliation](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-main-state-reconciliation.md), and their A/B verdicts in [Post-LZMESH experiments](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-post-lzmesh-experiments.md): ticket buffer slower in 4/4 pairs, miss-wave and early miss-layer prefetch rejected, causal profiler kept as a diagnostic.
> - **Promoted bf16 dense weights (2026-12-12):** all eight promoted stems (router, shared gate, HC inject, GDN a/b, PLE key, QSA indexer q/k) branch on storage precision and dispatch through the bf16 kernels, including the three fused projections. Deployed as the default `models/qwen38-flash-next-hybrid` on all four nodes (289 `BF16` placements/node, +102.4 MiB/node, peak 4,396–4,401 MiB, zero swap, deterministic promoted frozen sequence `[3709, 27, 91, 316, 52933, 91, 29, 837, 198, 262, 364, 803]`), the pure-Q8 text weights have since been retired (only the shared tokenizer and vision sidecars remain under `models/qwen38-flash-next-hybrid-q8`; no rollback is planned); the historical pure-Q8 sequence was `[3709, 5513, 4961, 328, 248044]`. Precision is a closed vocabulary at load and every inline-Q8 reader refuses a promoted record. [Design and gate](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-12-promoted-bf16-weights.md).
> - **Historical binary & promoted-BF16 performance (2026-12-13):** `bin/ttdd` was **`78beea4b`** at the time (receipt `2474056e`, built on `node1` from **`93dc1f0d`** with `-O2` `TB4NetC`), both frozen gates exact on 4/4 ranks with zero swap (`[3709, 27, 91, 316, 52933, 91, 29, 837, 198, 262, 364, 803]` promoted BF16 at 5,085–5,088 MiB peak; `[3709, 5513, 4961, 328, 248044]` pure Q8 at 4,987–4,989 MiB peak). With the POSIX `mmap` L2 victim cache (`L1=3,140` + `L2=760`), vectorized BF16 & fused Q8+BF16-tail kernels (`gdn` 28.73 → 17.99 ms/tok, `qsa` 13.16 → 7.75 ms/tok), short-context QSA `indexer_q` skip, validated AllReduce fast path, and router-norm startup prewarm, the 512-token canonical prompt (`"difference swift vs c++ in detail in 10 chapters"`) improves from **5.956 s → 5.371 s TTFT** (**5.885 s → 5.295 s prefill, 12.09 tok/s**) and **9.05 → 10.37–10.73 tok/s decode** (**10.93–11.07 tok/s** at `L1=3,160 + L2=920`) with zero reduction in quantization quality ([Speed Optimizations](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-13-promoted-bf16-speed-optimizations.md) · [Prompt TTFT Recording](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-prompt-ttft-recording.md)). The model is served as **`qwen3.8-flash-next`** (the `…-hybrid` ID is still accepted), with the card defaults enforced: temperature 1.0, top-p 0.95, top-k 20, `min_p` 0.0, `presence_penalty` 0.0, `frequency_penalty` 0.0, `repetition_penalty` 1.0, thinking on, preserve thinking on, effort `xhigh`.
> - **Plan V4 Multi-Stream Pipeline (`a1a6a1df`):** **51.73 aggregate decode tok/s** at `88` streams / `B=22`, exact 5/5 parity, `<= 5,107 MiB/node`, `0 B` new swap. [Plan V4 Report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-05-plan-v4-pipeline-50tok.md).

**TTDD** means **TinyTitan Datacenter**, this distributed-computing project. **TT** means **TinyTitan**, the separate single-Mac sister project. Use these names and abbreviations for all new work.

## Current repository

- [`docs/redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/docs/redesign) contains the current **V3** documents:
  - [Current four-node performance report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-current-node-performance.md) — fresh repeated CPU/RAM/GPU/ANE/SSD/TB4 measurements, qualified ANE plans, loaded ring contention, thermals, and raw results.
  - [Plan V3 lossless SSDAI reshaping & benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v3-reshaping-benchmarks.md) — 4-way group-64 tensor-sliced routed & shared experts (`192/192/128/128` rotated, zero re-quantization), live `node1` `544/816 KiB` 4R NVMe (`1.62 GiB/s`), live fused 10-expert Metal Q4 GEMV (`70.94 GiB/s`), and real trace straggler reduction (`2.05× → 1.10×`).
  - [Proposed distributed engine architecture (V3)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md)
  - [Staged implementation plan (V3)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md)
  - [Detailed coding blueprint (V3)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md) — step-by-step Swift 6.4 targets, binary layouts, 32-byte wire header, Metal shaders, and milestone gates.
  - [Plan V2 empirical audit and four-node benchmarks](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-plan-v2-audit-and-benchmarks.md) — foundational 4-node ring, Metal Q8 dense GEMV, symmetric NVMe, and 8 GB swap measurements carried forward into V3.
  - [Package format foundations](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-package-format.md) (Task 2A)
- [`Sources/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/Sources) contains `Core`, `Package`, `Transport`, `TB4NetC`, `TB4Net`, `MetalBackend`, `Packer`, `Runtime`, and `CLI` (Swift 6.4, macOS 26, warnings as errors). The physical runner has exact short-reference parity and qualified zero-swap Phase A execution; sustained 32K ≥20 tok/s remains open.
- [`legacy/pre-redesign/`](https://github.com/Pummelchen/TinyTitan_Datacenter/tree/main/legacy/pre-redesign) contains the retired former implementation, unchanged in its original relative layout.

The root README is maintained by the human owner and may still describe the historical engine. The repository redesign documents and this wiki describe the current project state.

## What retirement means

The archived code is available for reference experiments and design lessons. It is not the current product and does not receive feature, optimization, or routine maintenance work. Historical performance figures and milestones are evidence from that implementation, not claims about a replacement.

## Current planning

| Page | Purpose |
| --- | --- |
| [Roadmap](Roadmap) | Current implementation and qualification sequence; projected rates are not achieved results |
| [Current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) | Authoritative physical-run, A/B, test, and remaining-gate state |
| [Project Tracker](Project-Tracker) | Current V3 tasks, completed benchmarks, and open validation work |
| [Architecture](Architecture) | V3 proposed architecture and empirical measurements |
| [News](News) | Dated record, including the retired implementation's measurements |
| [Testbed](Testbed) | Hardware and toolchain information |
| [Glossary](Glossary) | Historical terminology |

## Related

| | |
| --- | --- |
| TTDD source | [Pummelchen/TinyTitan_Datacenter](https://github.com/Pummelchen/TinyTitan_Datacenter) |
| TT source | [Pummelchen/TinyTitan](https://github.com/Pummelchen/TinyTitan) |
| Licence | MIT — [LICENSE](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/LICENSE) |
