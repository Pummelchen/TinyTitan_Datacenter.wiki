# TTDD Plan V3 — Milestone & Task Tracker

- **Canonical user benchmark prompt:** `"difference swift vs c++ in detail in 10 chapters"`
- **Build policy (`7d451618`):** `node1` is nominated for builds (`tools/build_m2_release.py`); `TB4NetC` must always be compiled with `-O2`.
- **Current source:** `main` as of 2026-12-12 (promotion landing `332a3df7`…`9fbcd7d7`) completes the **promoted-bf16 dispatch layer** for all eight promoted dense stems and makes misreads fail closed; no package is patched and no promoted cluster is gated — see the [promoted bf16 page](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-12-promoted-bf16-weights.md). Prior: `main` [`e79eb123`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/e79eb123) (2026-12-10) adds the 4-rank cache-policy replay tool, NVMe readiness-wave dispatch, and early miss-layer prefetch on top of `631ab835` (causal profiler), `39c298d5` (AGX cache-flush fix), and `fa7fe46c` (ticket-buffer sync rework). These four commits had no documentation until the [main state reconciliation](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-main-state-reconciliation.md); `TTDD_CAUSAL_PROFILE` is an opt-in diagnostic whose overhead sits below the control spread; `TTDD_MISS_WAVE` and `TTDD_MISS_EARLY_PF` are opt-in and **rejected** — see [post-LZMESH experiments](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-post-lzmesh-experiments.md). `main` [`a7b6bcc8`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/a7b6bcc8) makes **prefill-only LZMESH the default expert path** (`TTDD_EXPERT_LZMESH=0` opts out); the frozen gate is exact on all four ranks and LZMESH-on won both paired comparisons (−67.5/−70.8 ms prefill, −0.87/−3.76 ms/token). `main` [`81867e18`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/81867e18) merges `lzmesh_prefill` into `main` (opt-in `TTDD_EXPERT_LZMESH=1` + `TTDD_LZMESH_PREFILL_ONLY=1` uses compressed PlanarZeroScatter + LZMESH for prefill for −9.5% to −9.7% TTFT and uncompressed raw planar for decode so decode pays no decompression penalty; [prefill-only report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-09-lzmesh-prefill-only.md)). **Ticket-buffer sync is opt-in on current `main`** (`TTDD_TICKET_SYNC=1`): the measured default-on adoption at [`99b971ec`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/99b971ec) (paired 9.780 vs 9.652 and 9.806 vs 9.765 tok/s, TTFT improved in both, frozen 5/5 exact) was reverted by `fa7fe46c` without a measurement, and re-adoption needs a fresh paired A/B on the `39c298d5` cache-flush-fixed path. `main` [`3d731e2d`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/3d731e2d) records ring/kernel/fusion findings and drops MTP. `ab835d56` replaces the media corpus with the new hash-named fixtures. Earlier: `main` [`554535d6`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/554535d6) adds GPU multimodal input: the committed 75-file `media_test/` corpus passes **75/75** through the Metal (MPS) vision tower (GPU/CPU max |diff| 1.08e-05, 486 MiB peak), with the pinned 333-tensor Qwen 3.8 vision sidecar and the serving fixes (capabilities, 128 KiB body bug, AVFoundation fallback). [Media qualification](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-media-input-qualification.md). `main` [`24ca72ff`](https://github.com/Pummelchen/TinyTitan_Datacenter/commit/24ca72ff) adds fast-audit-only per-layer miss counters with a red/green regression and passing release build; no physical model run was taken. Two loopback/non-finite executor tests remain to be investigated. `ef64d808` conclusively rejects a separate speculative-router Metal queue after paired losses of 10.24/5.76 ms/token. `811e60e6` rejects asynchronous Metal completion-handler harvesting after mixed paired results (−0.26/+0.21 ms/token). `43aafe6a` records 55-token GPU trace attribution and rejects a 3,648-slot cache after paired losses of 3.05/4.76 ms/token. `72c92625` adds opt-in Metal command-buffer labels and excludes serving-callback backpressure with a 1.857 µs/token node1 proxy measurement. The qualified decode result remains the paired, exact-output 2,500 µs BPF receive-spin default from `62e00355`: **11.31–11.37 tok/s** at the 3,392-slot budget (paired candidate peak **11.38**), with reduced ring waits and slightly lower TTFT. The active **12 tok/s** target remains open. Earlier pinned single-stream and Plan V4 evidence remains in the [single-stream ledger](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-06-single-stream-10tok-campaign.md), [Plan V4 report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-05-plan-v4-pipeline-50tok.md), and [current campaign](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-decode-12tok-campaign.md).
- **Latest model-prompt qualification (`62e00355`):** the Swift/C++ prompt retains exact response SHA-256 and zero new swap at the 3,392-slot budget. The 2,500 µs default measures 88.42/87.94 ms/token (11.31/11.37 tok/s); paired spin candidates improve 96.08→88.92 and 96.09→87.88 ms/token. Paired TTFT improves 2.2113→2.1886 and 2.2042→2.1792 s. The 12 tok/s target is not yet met. Earlier long-generation and serving-test evidence remains in the [qualification report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-swift-cpp-qualification.md); candidate decisions and test evidence are in the [campaign ledger](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-decode-12tok-campaign.md).
- **Latest stall/recovery qualification (`7b828404`):** exact full ring matrix, 100/100 duplex, 70/70 fresh starts with zero control retries, and C 8×1 GiB SHA-256/zero recovery. Default FP16 old/new p50 improves 13.205 µs reduce and 46.457 µs gather; FP32 improves 47.937/43.413 µs. Large 1–4 MiB p50 falls to ~6.2–6.6/23.8–26.7 ms with zero recovery. Two production K=0 pairs from that revision reverse direction (+0.112/−0.697 tok/s), so that revision made no model-speed claim. The later `62e00355` spin-default A/B is recorded separately above. [Report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-tb4net-stall-recovery.md).
- **Previous transport verification (`50f08e01`):** bounded, FEC-stripe-aligned bulk windows keep the 1 MiB and 4 MiB ring matrix exact with **zero retransmits/FEC/errors**; 100/100 synchronized duplex starts and 70/70 fresh production starts pass. Three fresh-start retries were pre-launch SSH failures with no partial ring started. C and Swift both pass all eight directed 1 GiB streams with exact SHA-256 (C zero recovery; Swift 132 recovered retries). Six clean interleaved old/new 10 KiB pairs show mixed directions (+2.385 µs reduce, +0.802 µs gather mean), with no material regression. [Report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-07-tb4net-verification.md).
- **C/Swift saturation history and current rerun:** earlier `63bf93c1` evidence records C/Swift streaming and the then-open 100-round timeout. The current rerun closes that ring gate and replaces the Swift startup sleep with post-BPF-open receiver readiness. [History and rerun](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-07-tb4net-saturation-verification.md).
- **Deployed node executable:** `8013d80617daf2eba4545efd6224ae290ddb0ce388b3a1b6be0e212e29163f10` (receipt commit `189339fc`, gate `gate-8013d806b` exact on all four ranks, **per-request watchdog disabled by default**, C `-O2 -mcpu=apple-m2`). Previous: `02aa1899…` (receipt commit `5351d2ff`, built 2026-12-11 16:41 on node1, release `-O -target-cpu apple-m2 -warnings-as-errors` with C `-O2 -mcpu=apple-m2`), deployed to `bin/ttdd` on `node1`–`node4` after the frozen gate `gate-02aa1899` returned `[3709, 5513, 4961, 328, 248044]` on all four ranks; the previous `ec369820…` build is preserved as `bin/ttdd-ec369820`, release `-O -target-cpu apple-m2 -warnings-as-errors`, C/C++ `-O2 -mcpu=apple-m2`) at `~/Downloads/TTDD/bin/ttdd` on `node1`–`node4`. It is **not** covered by any recorded qualification run; the frozen 5/5 gate, miss-wave and Class B evidence all belong to `fa5d4627…`. A 32K attempt on the new binary ended in `run failed: contextOverflow`, and node1 carries ~34 MiB of pre-existing swap, so resource gates report `allRanksWithinMemoryAndSwapLimits: false` with `hostPagesSwappedOut: 0`. A **candidate** release built from `5351d2ff` on 2026-12-11 16:41 is staged on node1 only as `bin/ttdd-02aa1899` (sha256 `02aa1899253d515fd2af353c6956fdbb7eb238e04f638e3e03527fb38736c989`, receipt `ttdd-02aa1899.build-receipt.json`: Swift `-O -target-cpu apple-m2 -warnings-as-errors`, C `-O2 -mcpu=apple-m2` effective, C++ configured but the package has no C++ translation units); it is **not deployed and not gated**. Earlier deployments are preserved on every node as `bin/ttdd-a7b6bcc8` (`3825eb50…`) and `bin/ttdd-e79eb123` (`b2edbe08…`); the 2,880-slot release `e0782185…` is retired history. Other binaries in `bin/`: `ttdd-bench` (`0037bf02…`), `ttdd-dual-bcb0` (`ac778443…`), `ttdd-lzmesh-po` (`7be7b16e…`), and `ttdd-pp`, which hashes identically to `ttdd-dual-bcb0` — the documented Plan V4 artifact `0a8a8fc1…` is **not** the file at `bin/ttdd-pp`. Campaign binaries such as `ttdd-bpf-spin-default` remain node-local under `.runtime/verify-tb4net-reliability/`.
- **Authoritative details:** [main state reconciliation (2026-12-11)](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-main-state-reconciliation.md) and [current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md).
- **Transport recovery (`051f6a43`).** Candidate `747d86d4…` passed two four-rank ring benchmarks and exact 5/5 model parity on all ranks. It is staged in each node’s `.runtime` directory. [Physical qualification](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/051f6a43/docs/redesign/2026-12-07-tb4net-layer-probe.md#late-peer-qualification).
- **Historical changes:** [News](News).

M0–M4 are **100% complete** under their recorded Phase A gates. M5 is active. The final target remains sustained **≥20.0 decode tok/s at 32K**, with verified correctness, zero swap, and ≤5,222.4 MiB (5,476,083,302 bytes) physical footprint on every node in the same configuration.

## Current qualified evidence

| Evidence | Result |
| --- | --- |
| 32K decode | Deployed `0106a8e9` at 3,392: **5.06 tok/s** slowest rank, 128/128 tokens identical on 4/4 ranks, peak **4,998–5,000 MiB**, 0 new pages swapped out (node2 65.8 MiB pre-existing swap). First correct 32K qualification; the earlier `contextOverflow` was a 32,768-token prompt with no room to generate |
| K=0 decode | Deployed `8013d806…` serve measures **10.70 tok/s at 128 tokens (93.44 ms/token)**, TTFT **2,040.69 ms** cold and **1,003.44 ms** warm. **11.31–11.37 tok/s** (paired candidate peak 11.38) single-stream TP4 on the 128-token Swift/C++ prompt at the 3,392 budget (4,070 dual-stride slots/node), 2,500 µs BPF receive-spin default, exact response SHA-256, zero new swap. The deployed `3825eb50…` binary measures **89.84–89.96 ms/token (11.12–11.13 tok/s)** at the same workload with LZMESH on. The **2.392 warmup-excluded tok/s** ledger on `a65d519f` (256-token prompt, 47/47 steps, identical 64-token outputs) is a historical baseline, as is the 2.789 tok/s pre-fix ledger |
| K=0 resources | **4,070 MiB/node** maximum (4,267,920,960 bytes), `0 B` swap, zero new swap-out pages in the current ledger; 3,391 MiB is pre-fix history |
| GPU / NVMe / L2 ring | **98.2 / 84.1 / ~42 ms/tok** (decode-only; L2 channel ~0.44 ms/collective) |
| Reference parity | **5/5 exact tokens through EOS**: `[3709,5513,4961,328,248044]` re-pinned on `eba753fa`. Historical caveat: between `c797802e` and `eba753fa` the distributed decode diverged at token 3; earlier passing figures came from pre-fusion binaries, and `QUALIFIED` never asserted token identity |
| KV8 | 3/3 tests; cosine >0.9999, exact tested argmax, 102 MiB/node at 32K |
| Checkpoint/recovery | Live four-rank journal checkpoint/resume, bit-identical continuation, zero swap |
| Integrated suite | `eba753fa`: 445 behavioral tests executed, 0 behavioral failures on node4 (`test-bundles/hcfix-verify`); CPU-reference and MacBook-only inventory classes excluded by policy |
| TB4Net verification | `7b828404`: TB4NetTests **55 executed / 2 skipped / 0 failures**, TB4NetSwift **23/23**, Transport **22/22 default and FP32**. Full 8 B–4 MiB matrix, 100 duplex, 70 fresh starts, and C 8×1 GiB are exact with zero recovery. [Current stall/recovery report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-tb4net-stall-recovery.md) |
| MTP resources / acceptance | Warm K=1 on `a65d519f`: **20/42 accepted (47.6%)**, exact 64-token K=0 output, 47/47 steps, **1.894 tok/s at 1,536 cache slots**, max **4,302,196,336 bytes (~4,103 MiB)/node**, zero swap (`dfa9eee9`). The matched 2,240-slot sweep is complete: K=0 2.273/2.386, K=1 1.083 (20/42), K=2 1.055 (23/79), K=3 0.912 (23/118), all exact/zero-swap; K=0 is fastest and no MTP acceleration is shown |
| OpenAI service | **Qualified** at `684a3401`: 41 focused tests plus live non-stream/SSE/chat, idle survival, failure 500/503, restart HTTP 200, zero swap |
| Chat template + reasoning | **Implemented and gated** at `e62883f7`: `reasoning_effort`/`enable_thinking`/`chat_template_kwargs` reach the Qwen template, `reasoning_content` is split on the upstream `</think>|(?=<tool_call>)` markers (and starts in the scratchpad when the template prefills `<think>`), Responses/Anthropic drop it, and the model is advertised as `qwen3.8-flash-next` with the legacy ID still accepted |
| Sampling | **Implemented and gated** at `7883ca52`: per-rank local top-k, fixed-width ring all-gather, stateless seeded SplitMix64 draw so all four ranks agree; kind-2 control frame carries the parameters to ranks 1-3; temperature 0 keeps the exact argmax path the frozen gate measures. Card defaults 1.0 / 0.95 / 20 enforced, 107.9 vs 109.5 ms/token |
| ANE prefill | 18 direct linear stages pass; GDN A/B pass on every rank; 15/15 production artifacts load. **Owner approved all narrow Metal exemptions on 2026-12-04** for composed GDN/QSA, shared/routed DOWN, RMSNorm, HC SiLU-scale, SwiGLU, routing softmax, GDN recurrence, QSA score/selection/state, and PLE-row state. HC-up/router/shared gate/up/routed gate/up stay ANE. **GDN-only attention hybrid integrated (`9fccc0f5`)**: ANE hcAttnUp composes inside the GDN HC block on node4+node1 with fail-closed/state-invariance evidence; the same composition in QSA drifted scores past the frozen `.qsaScore` tolerance, so QSA keeps full-Metal HC by owner decision. 32K gates remain open |

## Specification links

| Document | Purpose |
| --- | --- |
| [V3 architecture](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-distributed-engine-design-v3.md) | Four-way sliced experts, TB4Net BI 2-hop ring, memory model |
| [V3 implementation plan](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-implementation-plan-v3.md) | Staged Phase A/B roadmap |
| [V3 coding blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md) | Task anchors, formats, kernels, and acceptance gates |
| [Capability inventory](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-04-capability-inventory.md) | Per-node and cluster capabilities versus the 20–25 tok/s budget |
| [TT vs TTDD gap](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-04-ttdd-vs-tt-gap.md) | Why four M2s lose to one M3, and the ranked path to 10 then 20 tok/s |
| [20 tok/s hunt](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-04-20tok-hunt.md) | Consolidated verified gains, rejected experiments, per-layer budget, remaining decisions |
| [Handover prompt](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-04-handover-prompt.md) | Start-here brief for the next AI: rules, state, evidence, commands |
| [Current status](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-02-current-status.md) | Current evidence and operational boundaries |

Percentages estimate completed implementation and acceptance gates, not elapsed time. A task reaches 100% only when its complete scoped gate is green. Historical measurements and retired code are evidence, not current claims.

## Next Execution Sequence

Start at the first incomplete gate. Only explicitly authorized disjoint work may overlap.

| Order | Current task | Progress | Required evidence to close |
| ---: | --- | ---: | --- |
| **Done** | Complete and qualify live four-rank OpenAI `/v1/completions` service | **100%** | 41 focused tests and live idle/failure/recovery gates pass with zero swap |
| **Done** | Run the policy-compliant current-main integrated suite | **100%** | 445 behavioral passes on `684a3401` and re-run green on `eba753fa`; CPU-reference classes excluded by policy |
| **Done** | Localize and fix the third-token decode regression | **100%** | Root cause `c797802e` fused-router norm rounding; fixed in `eba753fa`; exact 5/5 EOS parity on all ranks, deterministic, zero swap |
| **Done** | Re-measure the fixed K=0 warmup-window baseline | **100%** | `a65d519f`: 2.392 tok/s, 47/47 steps, 4,070 MiB/node, zero swap, identical 64-token outputs, no I/O errors; harness regression test and four reports published (`558a2b5e`) |
| **2** | Promote the eight dense stems to bf16 storage | **adopted as default (owner direction)** | Built, resealed and running side-by-side: 232 MiB subset, 289 `BF16` placements/node (+102.4 MiB), identity reseal validated against the unpatched digests, all inject sites wired, own frozen reference `[3709, 27, 91, 316, …]` (deterministic 2/2 × 4/4). Paired A/B: **bf16 slower in 3/3 pairs, median 107.45 vs 91.26 ms/token (−15 %)**, GDN/QSA/attnAR split. Peak 4,396–4,401 MiB (ceiling 5,222.4). Adopted as the default tree on all four nodes (`models/qwen38-flash-next-hybrid`, 289 `BF16` placements each); the Q8 install is preserved as `…-hybrid-q8` and is one rename away for rollback. ANE base+aux artifacts for the promoted digests are built; full-model ANE still blocked by the pre-existing M5-4 coverage gap |
| **1** | Reduce GPU/NVMe/ring/host overhead and overlap Metal I/O | **80%** | Pipelined L2 shipped: 3.190 tok/s (+31.4% vs UDP), exact gate, zero swap; collective 0.766 → ~0.44 ms. QSA attribution: sparse attention 23.0 ms is the GPU hotspot. Parallel indexer (no gain) and two-pass sparse attention (parity failure at token 2) were rejected. Remaining: bit-exact sparse-attention work, CB/GPU 165.8 ms, expert NVMe 84.1 ms |
| **Dropped** | Establish useful MTP acceleration | **Dropped** | Per owner direction (`3d731e2d`): no TT or TTDD Mac run showed speedup; every K=1/K=2/K=3 configuration was slower than K=0. Code and historical measurements remain, but MTP is no longer an open target |
| **Done** | Localize intermittent distributed `ioFailed(49)` | **100%** | Root-caused to sub-second bound-source loss (`present=0`) on fatal START. `2845feb2` retry passes 29 behavioral tests and four physical runs; run 4 naturally exercised START errno 49 and completed exact output with zero swap |
| **3** | Generate/deploy/integrate all required ANE prefill partitions | **85%** | Four-rank pipeline loads 15/15; owner approved all narrow Metal exemptions on 2026-12-04. GDN attention hybrid is integrated (`9fccc0f5`); remaining hybrid/composed hot paths: routed gate/up interception, shared composed path, then 32K gates. No CPU compute, tolerance changes, or blanket fallback is permitted |
| **4** | Final release qualification | **0%** | Pipelined-L2 release `fc9d218c` is deployed and attested (3.190 tok/s, exact gate, zero swap). Remaining: reduce GPU/host dispatch (165.8 ms), amortize expert I/O (84.1 ms), L2 channel ~42 ms. 20 tok/s unachieved but **not ring-bound** |
| **5** | Owner-managed MacBook model cleanup | **100% — scheduled** | Owner removes local model copies after the ≥20 tok/s result; no agent deletion |
| **6** | Post-release M6 work | **0%** | LAN control-plane, 8-node study, and vision-input investigation after release |

## Open decisions (2026-12-11)

Recorded by the [main state reconciliation](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-11-main-state-reconciliation.md). None of these has evidence yet, and none may be presented as adopted.

| # | Decision | Evidence required |
| --- | --- | --- |
| **D1** | **Closed** — ticket buffer stays opt-in | Measured slower in 4/4 pairs on the `39c298d5`-fixed path (+2.24 to +7.16 ms/token) |
| **D2** | **Closed** — both switches rejected | Miss-wave: mixed on the final binary (+5.21 / −0.54 ms/token with a 5.2 ms candidate swing). Early miss-layer prefetch: +0.09 / −4.40 ms/token at 128 tokens and −0.11 / −0.18 at 512 tokens, both inside the control spread |
| **D3** | Act on any `tools/replay_cache_policies.py` policy verdict | **Unblocked** — 4-rank `.routes.bin` traces now exist under `benchmark-results/causal-512-p1` and `-p2`; a physical confirmation run is still required |
| **D4** | **Closed — discarded, not ported** | The stash's ticket-buffer wait path is superseded (ticket sync measured slower in 4/4 pairs) and its HC-norm kernel is unmeasured, so neither passes the retention rule. The stash is kept as history |
| **D5** | **Closed — defaults unified at 3,392** | `run`, `serve` and `ProductionRuntime` now default to the qualified 3,392 budget (4,070 slots); the old 2,880/3,700 defaults were never the measured configuration |
| **D6** | **Closed — retired** | `bin/ttdd-pp` hashes identically to `ttdd-dual-bcb0`; the documented Plan V4 artifact `0a8a8fc1…` is not that file, and the pipeline path is no longer a release candidate. The Plan V4 claim is retired rather than rebuilt |
| **D7** | Re-measure current `main` (deployed `ec369820…`, source `34c5f8e7`) on the nodes | Frozen 5/5 gate plus a complete decode ledger |
| **D8** | **Closed — accepted risk (owner decision)** | The owner chose to keep the current node password. It remains in git history; the exposure is limited to the private cluster network. Revisit if the nodes are ever exposed |
| **D9** | **Closed (artifacts)** — promoted ANE sets regenerated | bf16 read path in both exporters (`93d30b3e`), base 15 + aux 2 models per rank stamped with the promoted digests and distributed; full-model ANE remains blocked by the pre-existing curated-set coverage gap (layer-0 HC-up missing), reproduced identically on Q8 → belongs to M5-4 |
| **D10** | Root-cause the 32K `run failed: contextOverflow` on the deployed `ec369820…` binary | Reproduce on a single rank, identify the bounded surface, then a 32K qualification run |
| **D11** | Clear node1's residual ~34 MiB swap before any gate | `allRanksWithinMemoryAndSwapLimits` must be true with `hostPagesSwappedOut: 0`, or the zero-swap gate cannot pass |
| **D12** | **Closed — fixed, 0 failures** | The two QSA failures were a fixture gap (`0b95f6ee`). The four expert-slab `shortRead(835584)` were test isolation: `LZMESHSelection` defaulted to `~/Downloads/TTDD/lzmesh/rankN` for every package, so parity fixtures attached the production sidecar; the node sidecar is now only eligible for packages under the node root (`6c8e41f3`). The ten GDN-oracle assertions differed by exactly one Float16 ULP, below the flat 0.002 bound, so the comparison is now Float16-step-aware. The full suite then exposed 21 more red tests: 18 journal aborts from a required `TTDD_TEST_ROOT` (now defaults to the temp dir, which uncovered a real defect — a flipped key decoded to a default and re-encoded identically, so `readEnvelope` now requires a byte-exact canonical round trip), two ServeCommand expectations stale after the 256 K context change, and one runner assertion stale after growable KV8. Re-verified on `c949b8d4`: DistributedBackend, DistributedBackendAttention, DistributedObservation, LZMESHSelection, PersistentStateJournal, ServeCommand and DistributedProductionRunner — **70 tests, 0 failures**. No test is skipped. |

## Milestone Progress

| Milestone | Scope | Progress | Current gate |
| --- | --- | ---: | --- |
| **M0 — Foundations** | Core identity and V3 package contracts | **100%** | Done |
| **M1 — Containment & Transport** | Path safety, TB4Net, discovery, physical collectives | **100%** | Done |
| **M2 — Metal Kernels & Reference** | Twelve operators, reference parity, KV8 | **100%** | Done |
| **M3 — Source & V3 Packer** | Source receipt, packing, distribution, functional execution | **100%** | Done; local cleanup owner-managed |
| **M4 — Four-Node Phase A Runtime** | Cache/NVMe/state, layer/full runner, checkpoint/resume | **100%** | Done under Phase A gates |
| **M5 — CLI, Service, ANE, MTP & Release** | OpenAI endpoint, prefetch, MTP, ANE prefill, final 32K gate | **80%** | OpenAI service qualified; pipelined raw-L2 ring shipped (3.190 tok/s, +31.4%); placement decisions approved; prefetch rejected; remaining gaps are GPU/host dispatch and expert I/O. 20 tok/s unachieved |
| **M6 — Post-Release & Scaling** | LAN offload, 8-node study, vision input | **0%** | Planned |

## Task List

Every task ID retains its specification in the [V3 coding blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md).

### M0 — Core & Package Foundations

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M0-1** | Core identity, ranks, SHA-256, canonical JSON | **100%** | Done (`c355b614`) |
| **M0-2** | `SlicedExpertLayout`, formatVersion 2, validation | **100%** | Done (`e61371b8`) |

### M1 — Containment, Transport & NVMe Foundations

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M1-1** | Symlink-safe node-root containment | **100%** | Done (`94123afb`) |
| **M1-2** | TB4Net message channel, import, frame contract | **100%** | Done; immutable source/provenance and native targets verified |
| **M1-3** | Uniform bidirectional 2-hop collectives | **100%** | Exact physical outputs and measured ledgers pass |
| **M1-4** | Cold SSD benchmark and hardware evidence | **100%** | Current node-performance report accepted |
| **M1-5** | Fail-closed Thunderbolt interface/topology/peer validation | **100%** | Live `tb4-check` passes on all ranks |

### M2 — Metal Kernels, Reference & KV8

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M2-1** | Metal context and inline group-64 Q8 GEMV | **100%** | Done (`5a0ac126`) |
| **M2-2** | Fused ten-expert sliced Q4 MoE | **100%** | Done (`5a0ac126`) |
| **M2-3** | GDN/QSA/HC/PLE, unsharded reference, KV8 | **100%** | Exact 5/5 EOS parity; KV8 3/3 on node1 (`7788c4ac`) |

#### M2-3 gate breakdown

| Subtask | Progress | Closing evidence |
| --- | ---: | --- |
| M2-3.a — Twelve composed operators and synthetic oracles | **100%** | Implemented and tested |
| M2-3.b — Token semantics and transactional prefill | **100%** | Boundary/rollback regressions pass |
| M2-3.c — Capture instrumentation and manifests | **100%** | Bounded JSONL, exact discrete decisions |
| M2-3.d — Common comparator and tolerances | **100%** | Fail-closed comparison implemented |
| M2-3.e — Real same-source FP16 parity | **100%** | 5/5 exact tokens through EOS |
| M2-3.f — Separate KV8 qualification | **100%** | Reconstruction, tested parity, 32K memory savings |
| M2-3.g — Corrected reference capture | **100%** | Owner-authorized 164 GB source capture completed |
| M2-3.h — Reference build provenance/containment | **100%** | Hardened at `1016cf74`; 6/6 builder tests |
| M2-3.i — Tensor-window lifecycle/performance | **100%** | Memoized mappings and `POSIX_MADV_RANDOM` validated during capture |

### M3 — Verified SSDAI Source & V3 Packer

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M3-1** | Frozen SSDAI receipt and TT reference baseline | **100%** | Done (`c0580f21`) |
| **M3-2** | Deterministic packer, strict loader, distribution, functional verification | **100%** | All 32 base +16 BF16 overlay files verified; real execution and parity pass |

#### M3-2 gate breakdown

| Subtask | Progress | Closing evidence |
| --- | ---: | --- |
| M3-2.a — Deterministic four-package base packer | **100%** | Local strict/post-publication verification |
| M3-2.b — Base-bound BF16 overlay format/CLI | **100%** | Strict loader and cluster validation |
| M3-2.c — Four real MTP overlays | **100%** | Exact 31-tensor BF16 equality |
| M3-2.d — Strict verification CLI | **100%** | Approved at `80250670` |
| M3-2.e — Base distribution | **100%** | All four complete |
| M3-2.f — Base hashes/cluster verification | **100%** | All 32 source-file hashes match |
| M3-2.g — Overlay deployment/verification | **100%** | All 16 overlay hashes and base identities match |
| M3-2.h — Functional package/execution checks | **100%** | Real K=0/K=1 execution and exact EOS parity |
| M3-2.i — MacBook cleanup | **100%** | Closed as owner-managed after ≥20 tok/s; no agent action |

### M4 — Four-Node Distributed Runtime & Phase A

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M4-1** | Global cache, NVMe, 32K state, checkpoints, telemetry | **100%** | Qualified zero-swap execution and bounded checkpoints |
| **M4-2** | One-layer GDN/QSA/MoE/TB4Net hybrid gate | **100%** | All layers covered by exact EOS parity; loaded timing ledger published |
| **M4-3** | Full 48-layer Phase A, prefill, checkpoint/restore | **100%** | 2.789 tok/s K=0, 3,391 MiB/node, zero swap, live journal resume |

#### M4 gate breakdown

| Subtask group | Progress | Closing evidence |
| --- | ---: | --- |
| M4-1.a — Cache/NVMe/session foundations | **100%** | Shared production cache and readers |
| M4-1.b — Bounded checkpoint representation | **100%** | Capacity-scale checkpoint 11,959,198 B |
| M4-1.c — Transactional restore/identity validation | **100%** | Rollback, malformed-state, and identity tests pass |
| M4-1.d — Footprint and zero-swap measurement | **100%** | 3,391 MiB/node, zero swap in qualified Phase A ledger |
| M4-2.a — Distributed layer executor/backend | **100%** | Production composition and focused oracles |
| M4-2.b — GDN/QSA real-reference correctness | **100%** | Exact 5/5 EOS parity |
| M4-2.c — Loaded timing ledger | **100%** | GPU/NVMe/ring breakdown published |
| M4-2.d — Exact routed activations | **100%** | Rotated-slice reconstruction validated |
| M4-2.e — Raw routed gate/up observation | **100%** | Raw FP32 provider path and comparison available |
| M4-2.f — Complete PLE observation | **100%** | Exact discrete decisions and required capture surfaces |
| M4-2.g — Sequential sparse-capture inputs | **100%** | Sequential state preserved; sparse skipping rejected |
| M4-3.a–c — Token, prefill, production composition | **100%** | Real execution and regression tests |
| M4-3.d — Coordinated abort/barrier/recovery | **100%** | Live coordinated checkpoint/resume |
| M4-3.e — Integrated suite/review | **100% for `1016cf74`** | 382 passed, 4 skipped; fresh final-main suite remains in release gate |
| M4-3.f — Reference parity and recovery | **100%** | Exact EOS parity plus bit-identical journal continuation |
| M4-3.g — Zero-swap Phase A timing | **100%** | 2.789 tok/s qualified ledger |
| M4-3.h–l — CLI/startup/rollback/prefill/identity | **100%** | Implemented and physically verified |
| M4-3.m — Whole-run watchdog | **100%** | `fecc16d6`; 10/10 gate tests |
| M4-3.n — Journal restore/recovery CLI | **100%** | Live four-rank `--resume-from-journal` |
| M4-3.o — Qualification failure enforcement | **100%** | `--require-qualification` fails closed |
| M4-3.p — Full-run/batch test coverage | **100%** | Node-side focused and bundle tests pass |

### M5 — CLI, OpenAI Service, ANE Prefill & Phase B

| ID | Task | Progress | Status / remaining gate |
| --- | --- | ---: | --- |
| **M5-1** | Unified CLI, deployment, ledgers, OpenAI endpoint | **100% for service scope** | 41 focused tests and live four-rank completion/failure/recovery pass; final current-main release build remains under M5-3.g |
| **M5-2** | Predictive SSD prefetch | **100% — investigated, rejected** | Same-binary A/B: depth 6 slower in both pairs (mean −0.1076 tok/s). 17,484 predictions produced **0 scheduled reads** because predicted routes are already resident and misses are unpredicted. Demand-only stays |
| **M5-3** | MTP execution and final ≥20 tok/s qualification | **75% — MTP dropped** | K=0 now **3.433 tok/s** on the deployed 2,880-slot L2 release (exact, zero swap). **MTP is dropped**: TT streaming evidence shows no benefit and L2 K=1 measures 1.395 tok/s (20/42) vs 3.433 K=0. The remaining work is the distribution-overhead path in the TT-gap plan |
| **M5-4** | Distributed prefill with exact owner-approved Metal exemptions | **85%** | Four-rank pipeline loads 15/15; all narrow placement decisions approved. Hybrid hot-path correctness, composed GDN/QSA/shared/routed integration, and 32K gates remain open |

#### M5-1 — CLI, deployment, and service

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-1.a — Existing info/reference/pack commands | **100%** | Preserve compatibility |
| M5-1.b — Strict verify command | **100%** | Published and verified |
| M5-1.c — Reviewed M2 release builder/receipt | **100%** | Approved production flags |
| M5-1.d — Integrated M2 build/deployment | **100% for deployed L2 `e0782185`** | Receipt `a036d869`/hash match on all four nodes; exact 5/5 gate and 3.433 tok/s K=0 ledger at 2,880 slots |
| M5-1.e — Run/run-layer/benchmark/timing ledgers | **100%** | Physical commands and resource ledgers exist |
| M5-1.f — OpenAI-compatible cluster endpoint | **100%** | 41 focused tests plus live `/v1/completions`, chat/SSE, idle, failure, and recovery gates pass |
| M5-1.f1 — HTTP listener/lifecycle | **100%** | Listener and loopback tests pass |
| M5-1.f2 — Tokenizer/chat input/detokenization | **100%** | Qwen tokenizer encode/decode implemented |
| M5-1.f3 — Models/completions/SSE/errors | **100%** | Serialized HTTP/SSE implementation and tests exist |
| M5-1.f4 — Four-rank distribution/serialized sessions | **100%** | Persistent rank protocol implemented (`59c05f57`) |

#### M5-2 — Predictive prefetch

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-2.a — Predictive prefetch core | **100%** | Synthetic contracts pass |
| M5-2.b — Runner/NVMe wiring | **100%** | Shared production cache wiring exists |
| M5-2.c — Output invariance/memory qualification | **100% — not adopted** | Enabled-prefetch arm preserved exact 64-token output and zero swap; disqualifying factor is speed, not correctness |
| M5-2.d — Paired loaded performance | **100% — rejected** | Both same-binary pairs slower (−0.1486, −0.0666 tok/s); expert load unchanged because 0 of 17,484 predictions were misses |

#### M5-3 — MTP and final qualification

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-3.a — Original BF16 source receipt | **100%** | Original hash-bound and unchanged |
| M5-3.b — Overlay format/loader/CLI | **100%** | Strict base-bound format verified |
| M5-3.c — Local overlay generation/equality | **100%** | Four exact overlays generated |
| M5-3.d — Four-node overlay verification | **100%** | BF16 and Q4 artifacts deployed |
| M5-3.e — Real K=1 draft/acceptance correctness | **Closed — not pursued** | Warm acceptance 20/42 with exact output; L2 K=1 1.395 tok/s vs K=0 3.433. TT streaming evidence says MTP does not help; dropped by owner direction |
| M5-3.f — K=2–3 lossless acceptance | **Closed — not pursued** | K=2/K=3 preserved exact output but were slower than K=0 (23/79 and 23/118 accepted); dropped with MTP |
| M5-3.g — Sustained ≥20 tok/s release qualification | **0% — unachieved, not ring-bound** | Measured 420.7 ms/token: CB/GPU 165.8 (98.2 GPU + 67.5 host), expert NVMe 84.1, current UDP ring adapter 82.7, other 88.1. Required L2 dual-channel ring does 2-hop at 1-hop speed (~77 tok/s capability). Next: replace UDP adapter with the L2 core, cut GPU/host dispatch, amortize expert I/O. 32K correctness, ≤5,222.4 MiB/node, zero swap remain separately measurable ([cost model](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-04-decode-cost-model.md)) |

#### M5-4 — Required ANE-only prefill

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-4.a — Fixed-shape graph partition/state-flow design | **40%** | Named QSA/GDN/HC/MoE stages exist; complete PLE/streamed-MoE/state-flow coverage |
| M5-4.b — Core ML generation/conversion/runtime | **70%** | Rebuilt four-rank packages load 15/15; HC-MLP-up/router, shared gate/up, and the GDN attention hybrid (ANE hcAttnUp) interception are wired; packed-expert DOWN and nonlinear/state artifacts plus routed gate/up and shared composed hot paths remain |
| M5-4.c — Proven operation placement | **85%** | Eighteen direct linear stages prove ANE `ios16.linear`, including routed gate/up; GDN A/B pass direct numerical and strict loading on every rank. Owner approved all narrow Metal exemptions on 2026-12-04; composed integration and 32K remain open |
| M5-4.d — FP16 parity/determinism/discrete decisions | **65%** | HC/router, shared gate/up, and GDN attention-hybrid tests pass on node4+node1 (two-step parity, fail-closed, no state mutation); HC-down/QSA use owner-approved exact Metal paths; routed/composed parity, distributed traces, and complete decisions remain |
| M5-4.e — Loaded 32K latency/memory | **0%** | All four nodes, zero swap, ≤5,222.4 MiB/node, complete workload |

### M6 — Post-Release & Cluster Scaling

| ID | Task | Progress | Gate |
| --- | --- | ---: | --- |
| **M6-1** | Dedicated-switch LAN control-plane offload | **0%** | Planned post-release measurement |
| **M6-2** | Eight-node scaling investigation | **0%** | Quantitative go/no-go study |
| **M6-3** | Vision input for Qwen 3.8 Flash Next | **100% for images/PDF/video on the TP serving path** | 75/75 JPEG/PDF/MP4 on the Metal (MPS) tower, GPU/CPU max |diff| 1.08e-05, 486 MiB peak, pinned 333-tensor sidecar (sha256 `6eb9e554…`), four-rank `serve` turns for image/PDF/video with the model identifying the subject, and `ttdd media-check`/`tools/media_matrix.sh` for reproduction. This is a source/candidate qualification; production `bin/ttdd` attestation remains M5-3.g. OpenAI Responses and Anthropic Messages surfaces are implemented (`02e5771a`), with tools accepted but not executed; media turns remain prefill-bound. Remaining follow-ups (not correctness blockers): reference-logit parity against the upstream tower, warm-sidecar/Metal Trace performance, ANE media placement decision, and media on the pipeline (`serve-pipeline`) path. [Qualification](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-media-input-qualification.md) |

## Active diagnostics

| Diagnostic | Progress | Current evidence / next step |
| --- | ---: | --- |
| Swift UDP/TCP hardware controls | **Complete; all links and size profiles green** | `29e2b265` adds the probes; `92fba6f7` adds configurable payloads and the size matrix. Final runs verify 100/100 small UDP/TCP, 8 KiB medium UDP, 1 MiB medium TCP, and exact 16 MiB chunked UDP / 16 MiB TCP on all four links. A maximum 65,507-byte UDP datagram returns `EMSGSIZE`; large UDP correctly uses 8 KiB chunks. Watchdog and undersized-input review is clean |
| Inline burst FIFO corruption | **C physical gate passed** | Node2 received 32 ascending IDs from node1 with an eight-message queue. Swift queue and BPF regressions passed on node4. |
| Post-reboot raw-L2 outage | **Raw frame delivery verified again** | The independent vendor and Swift probes passed. The earlier capture outage remains unexplained. [Evidence](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/051f6a43/docs/redesign/2026-12-07-tb4net-layer-probe.md#late-peer-qualification). |
| Inline handshake with a late peer | **Fixed and physically qualified** | Original C timed out. The new probe passed 3/3 with the receiver started after the first write. Two staggered 120-round ring benchmarks passed, followed by exact model parity. |
| Bulk-window overflow and synchronized startup | **Resolved (`50f08e01`)** | Whole-stripe bounded windows remove 1–4 MiB recovery storms; indexed credit rejects stale advancement. Explicit stdin readiness plus DONE barriers replace sleep masking. Full payload, 100 duplex, 70 fresh-start, C/Swift 1 GiB, and paired 10 KiB gates are recorded in the current report. |
| Swift test transport late-peer retry | **Qualified on all eight directed links** | `8020ec70`: both Swift probes retry autonomously. Four delayed ping runs passed; eight delayed 1 MiB transfers matched SHA-256. Node4 passed all 23 transport tests. Swift collectives remain open. [Report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/8020ec70/docs/redesign/2026-12-07-tb4net-layer-probe.md#swift-late-peer-qualification) |
| C adapter loopback suite | **Eight baseline failures open** | Both `92fba6f7` and the candidate passed 24/32. Investigate close/error mapping, duplicate bind, header rejection mutating caller buffers, and loopback recovery/benchmark fixtures. |
| Distributed transport failure localization | **100% — root-caused and physically recovered** | `2845feb2`: fatal START source loss (`present=0`) is retried with condition wait, close/deadline checks, and unchanged errno mappings. Four physical runs complete exact output/zero swap; run 4 naturally logged START errno 49 + `present=0` and still completed. A later `EHOSTUNREACH(65)` route-loss case now has a dedicated red/green recovery test; 30 behavioral tests pass |
| Third-token decode regression | **100% — resolved** | `eba753fa` removed the fused-router norm rounding; exact 5/5 EOS parity re-pinned with the fix writeup and 60+ node artifacts under `benchmark/results/2026-12-03/` |
| Pinned-TT first-draft capture | **95% — attribution resolved** | Real validated golden (`TTMTPCapture`, reduced TT install, bit-exact shared `target_hidden` from the fixed decode). Extended v2 capture (`3a81a5e8`) adds TT-side `collapsed`/`normalized_embedding`/`projected_embedding`: `collapsed` matches, `normalized_embedding` is bit-identical, and TTDD's `projected_embedding` reproduces original BF16 W·x to 0.00048 whereas the TT golden deviates by 0.058 (xW-vs-Wx order accounts for none of it) → the prefc divergence belongs to the reduced TT sidecar's dense MTP projections, not TTDD. Both drafts still miss `5513`; acceptance is now tested via warm long-context K=1 rather than this golden |
| HC-down ANE numerical parity | **100% — owner decision applied** | Combined [W_hi|W_res] fails 3/2560 attn + 1/2560 mlp vs both FP64 and Metal oracles; stream-partition worse (23/14), 3-way identical → ANE internal FP16 accumulation. **Owner decision (`c9ef0455`): HC-down runs on Metal (exact parity); all other prefill projections remain ANE-only.** Integration plan `cff633dd`; backend registry hook + fail-closed lookup `988d3483` |
| Composed GDN/QSA ANE parity | **100% characterized — Metal placement approved** | `6d2c786a`: direct residual projections pass, composed GDN/QSA fail frozen tolerances; split-K worsens every stage. On 2026-12-04 the owner approved the exact composed GDN three-projection and QSA six-projection Metal paths plus QSA score/selection/state. Composed correctness and 32K remain open. **Attention hybrid resolved (`9fccc0f5`, `ane-attention-hybrid.json`): ANE hcAttnUp passes composed GDN but violates frozen `.qsaScore` in QSA (selections exact, score delta 0.01285 vs bound 0.00226) — owner approved GDN-only hybrid on 2026-12-04** |
| Routed-expert Q4 projections | **75% — gate/up direct-qualified, DOWN Metal approved** | `4609e6ff`: gate/up each pass 0/1,536 with deterministic partials; DOWN failed ANE placement and is now explicitly Metal-approved. Exact routes, composed execution, and hot paths remain unqualified |
| HC SiLU-scale placement | **100% measured — Metal placement approved** | Fixed `[128,320]` probe fails ANE placement at `ios16.mul`; owner approved the exact production SiLU-scale Metal path on 2026-12-04. No CPU compute or blanket exemption |
| GDN auxiliary A/B projections | **100% for direct numerical + loading scopes** | Every rank passes 0/96 per stage with deterministic partials and strict 2/2 registry loading (`ane-gdn-aux-all-ranks.json`). Composed GDN and hot-path integration remain unqualified |
| Shared-expert ANE parity | **85% — gate/up integrated, DOWN Metal approved** | `5fd0e6d5` gate/up passes composed integration; shared-DOWN failed ANE placement and is now explicitly Metal-approved. Whole `[2560,640]` DOWN assembly passes exact shard-equality tests. Composed and 32K gates remain open |
| Nonlinear/state ANE placement | **100% measured — Metal placements approved** | RMSNorm, SwiGLU, softmax, and state probes are CPU-assigned. On 2026-12-04 the owner approved the exact named Metal graphs for RMSNorm, HC SiLU-scale, SwiGLU, routing softmax, GDN recurrence, QSA score/selection/state, and PLE-row state. No blanket fallback |

## Current optimization ledger

| Area | Current evidence | Next discriminator |
| --- | --- | --- |
| Fixed K=0 baseline | **2.392 warmup-excluded tok/s**, 47/47 steps, 4,070 MiB/node, zero swap (`a65d519f`) | Use this complete-window ledger for paired A/B; the 2.789/2.244 figures are not the current baseline |
| Pipelined raw-L2 transport | **Shipped and deployed** | BPF/EtherType `0x88B5`, hardcoded NIC MACs, no TCP/UDP on the ring. START+DATA pipelining, DONE integrity, deadline-bounded START retry. Collective 0.766 → ~0.44 ms; **3.190 tok/s** production, 4,072 MiB/node, zero swap (`ad5d6b5f`) |
| Decode cost model | **20 tok/s unachieved; ring is capable** | Post-L2: CB wall 165.8 (GPU 98.2, host 67.5, 156.5 waits), expert NVMe 84.1, L2 channel ~42, other 88.1. Next: cut GPU/host dispatch and amortize expert I/O |
| QSA CB merge | **Rejected** | GPU index copies + async pre-attention commit: exact output but 3.259 vs 3.433 tok/s; extra dispatches cost more than one wait |
| Ring/CB wakeup attempts | **Rejected** | Mutex spin p50 843–917µs; atomic lock-free spin 840–915µs (p95 3.6ms); shared-event CB wait saves only 19µs/CB (~3ms/token). None adopted (`c2a3e3a7`) |
| Expert-I/O floor | **Measured; 10 tok/s not reachable parity-safe** | 22,034 hits / 8,206 misses (72.9%), ~89 MB/node/token, 74 ms; per-rank skew 0.6%. Need ≈82% hits (≤59.5 MB) for 50 ms. Q4 store compresses only 1.080× (zstd-19) / 1.003× (lz4), insufficient. Q2/smaller set breaks parity (`a7ed65d9`) |
| TT-gap distribution path | **New top priority** | TT 4-bit 125B = 5.5 tok/s on one M3; TTDD = 3.433 on 4×M2. Ranked: ring tail 76–81→30–35 ms, host waits 67→20–25, expert-I/O overlap 73–77→40–50, replicated HC/router/PLE 10–20, GPU kernels ~20. Target 10 tok/s first, then 20–25 (`093d1335`) |
| QSA phase attribution | **Sparse attention is the hotspot** | Diagnostic split: sparse attention **23.0** ms/token; pooled score 7.2; out projection 3.1; select 0.1. Parallel indexer score gave no gain; two-pass sparse attention reached 5.0–5.7 tok/s but diverged at token 2 of the 64-token ledger (FP32 reassociation) and was reverted. Any rewrite must be bit-exact, validated by the 64-token ledger (`9330e9da`) |
| Cache policy (frequency/aging vs LRU) | **Rejected — LRU retained** | Same-binary paired A/B at 2,240 slots: `experts.load` improved in both pairs (−0.228 s, −0.365 s/64 tokens) but tok/s improved only in one (−0.054, +0.291). LRU's own span (0.149 tok/s) exceeds the first delta; strict rule rejects. Candidate code reverted (`beb6b6d7`) |
| Decode step attribution | **Cache load + ring tail dominate** | Per-step wall (sums to decode time): `cacheLoad` 84–88 ms/token, `qsa` 46, `moeAllReduce` 39–44, `gdn` 42, `attentionAllReduce` 37, `routerTop10` 33, `routedQ4Partial` 31. In-situ ring matches benchmark p95, not p50. A mutex-based busy-spin regressed ring p50 2× and was reverted (`f9a361d1`) |
| GPU kernel headroom | Pure GEMV math ~18–20 ms/token at 67–90 GiB/s; measured GPU 98.2 ms | Gap is dispatch/round-trip and non-GEMV kernels (QSA score 30.2, GDN 28.6). Dispatch merging helps but cannot close 8× |
| Cache reservation | **Rejected and reverted** | Correctness qualified (29 focused tests + lifecycle review), but A/B direction reverses: old 2.294/2.414/2.393 versus new 2.398/2.259 tok/s; paired deltas +1.86% / −6.02%. No performance credit (`cache-ab-r2-summary.json`) |
| Cache capacity (2,240 vs 3,200) | **3,200 rejected** | 7-run A/B on `b6c8f12b`: all B−A deltas negative (mean −0.1571 tok/s) despite lower `experts.load`; 3,200 adds 765 MiB/node without throughput (`cache-capacity-ab-b6c8-1796356876-report.md`) |
| Cache capacity refinement | **Adopted 2,880** | 2,240→2,560: +0.279 tok/s; 2,560→2,720: +0.247; 2,720→2,880: +0.094. Every pair improved `experts.load` too; exact output, zero swap, 4,584 MiB/node. Release `e0782185` (`a036d869`); 3,200 remains rejected |
| MTP Q4 storage | Q4/BF16 produce identical draft tokens; 26.3 ms/draft | Do not investigate Q4 first; compare BF16 forward conventions with TT |
| MTP acceptance / acceleration | **Matched sweep complete; K=0 fastest** | 2,240 slots: K=0 2.273/2.386 tok/s; K=1 1.083 (20/42); K=2 1.055 (23/79); K=3 0.912 (23/118). Exact outputs, complete windows, zero swap. No speculative-K acceleration; next lever is cache/verification overhead, not deeper drafts |
| GPU | 128.8 ms/tok in qualified K=0 run | Remaining CB synchronization and host marshaling |
| NVMe | 92.0 ms/tok with Metal I/O | Overlap with shared-expert GPU and reduce rank skew |
| TB4Net | 80.9 ms/tok isolated ring schedule | Separate intrinsic ring time from rank-stall waiting |
| Prefetch | Disabled after contention | No current throughput credit |

Retain only changes with reproducible paired release improvements, invariant outputs, and no correctness/resource regression. The 20+ tok/s target is not achieved.
