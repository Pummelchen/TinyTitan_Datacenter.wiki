<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Closed decisions and tasks

Rows removed from the [Project Tracker](Project-Tracker) once they were closed. They are kept here so the decision and its evidence stay discoverable; the dated narrative is on [News](News) and the design documents under `docs/redesign/`.

## Closed execution tasks

| Order | Task | Progress | Closing evidence |
| ---: | --- | ---: | --- |
| **2** | Promote the eight dense stems to bf16 storage | **adopted as default (owner direction)** | Built, resealed and running side-by-side: 232 MiB subset, 289 `BF16` placements/node (+102.4 MiB), identity reseal validated against the unpatched digests, all inject sites wired, own frozen reference `[3709, 27, 91, 316, …]` (deterministic 2/2 × 4/4). Paired A/B: **bf16 slower in 3/3 pairs, median 107.45 vs 91.26 ms/token (−15 %)**, GDN/QSA/attnAR split. Peak 4,396–4,401 MiB (ceiling 5,222.4). Adopted as the default tree on all four nodes (`models/qwen38-flash-next-hybrid`, 289 `BF16` placements each); the Q8 install was preserved as `…-hybrid-q8` as a rollback; it was retired on 2026-12-16 (text weights removed; no rollback planned). ANE base+aux artifacts for the promoted digests are built; full-model ANE still blocked by the pre-existing M5-4 coverage gap Closed 2026-12-12: verified on the deployed tree — 289 `BF16` placements in `models/qwen38-flash-next-hybrid/node1/manifest.json`; Q8 rollback retired 2026-12-16 (text weights removed; shared tokenizer/vision sidecars remain) |
| **Done** | Complete and qualify live four-rank OpenAI `/v1/completions` service | **100%** | 41 focused tests and live idle/failure/recovery gates pass with zero swap |
| **Done** | Run the policy-compliant current-main integrated suite | **100%** | 445 behavioral passes on `684a3401` and re-run green on `eba753fa`; CPU-reference classes excluded by policy |
| **Done** | Localize and fix the third-token decode regression | **100%** | Root cause `c797802e` fused-router norm rounding; fixed in `eba753fa`; exact 5/5 EOS parity on all ranks, deterministic, zero swap |
| **Done** | Re-measure the fixed K=0 warmup-window baseline | **100%** | `a65d519f`: 2.392 tok/s, 47/47 steps, 4,070 MiB/node, zero swap, identical 64-token outputs, no I/O errors; harness regression test and four reports published (`558a2b5e`) |
| **Done** | Localize intermittent distributed `ioFailed(49)` | **100%** | Root-caused to sub-second bound-source loss (`present=0`) on fatal START. `2845feb2` retry passes 29 behavioral tests and four physical runs; run 4 naturally exercised START errno 49 and completed exact output with zero swap |
| **5** | Owner-managed MacBook model cleanup | **100% — scheduled** | Owner removes local model copies after the ≥20 tok/s result; no agent deletion  Closed 2026-12-12 by owner direction: no agent deletion of MacBook model copies |

## Closed decisions

| # | Decision | Evidence |
| --- | --- | --- |
| **D3** | Act on any `tools/replay_cache_policies.py` policy verdict | **Unblocked** — 4-rank `.routes.bin` traces now exist under `benchmark-results/causal-512-p1` and `-p2`; a physical confirmation run is still required Closed 2026-12-12: the verdict landed — frequency/aging rejected in a same-binary paired A/B, LRU retained |
| **D7** | Re-measure current `main` (deployed `e5c9516d`, receipt `52e8b1b5`) on the nodes | Frozen 5/5 gate plus a complete decode ledger Closed 2026-12-12: re-measured — paired 11.31/11.37 tok/s at 3,392, the 128→32K curve, frozen gate exact on `e5c9516d` |
| **D10** | Root-cause the 32K `run failed: contextOverflow` on the deployed `e5c9516d` binary | Reproduce on a single rank, identify the bounded surface, then a 32K qualification run Closed 2026-12-12: root cause was the 32,768-token prompt leaving no room to generate; 32,640+128 runs 128/128 identical at 5.06 tok/s, 5.0 GiB, no new swap |
| **D11** | Clear node1's residual ~34 MiB swap before any gate | `allRanksWithinMemoryAndSwapLimits` must be true with `hostPagesSwappedOut: 0`, or the zero-swap gate cannot pass Closed 2026-12-12 by owner: swap from long test/media runs is cleared by a node reboot and is not a defect |
| **D1** | **Closed** — ticket buffer stays opt-in | Measured slower in 4/4 pairs on the `39c298d5`-fixed path (+2.24 to +7.16 ms/token) |
| **D2** | **Closed** — both switches rejected | Miss-wave: mixed on the final binary (+5.21 / −0.54 ms/token with a 5.2 ms candidate swing). Early miss-layer prefetch: +0.09 / −4.40 ms/token at 128 tokens and −0.11 / −0.18 at 512 tokens, both inside the control spread |
| **D4** | **Closed — discarded, not ported** | The stash's ticket-buffer wait path is superseded (ticket sync measured slower in 4/4 pairs) and its HC-norm kernel is unmeasured, so neither passes the retention rule. The stash is kept as history |
| **D5** | **Closed — defaults unified at 3,392** | `run`, `serve` and `ProductionRuntime` now default to the qualified 3,392 budget (4,070 slots); the old 2,880/3,700 defaults were never the measured configuration |
| **D6** | **Closed — retired** | `bin/ttdd-pp` hashes identically to `ttdd-dual-bcb0`; the documented Plan V4 artifact `0a8a8fc1…` is not that file, and the pipeline path is no longer a release candidate. The Plan V4 claim is retired rather than rebuilt |
| **D8** | **Closed — accepted risk (owner decision)** | The owner chose to keep the current node password. It remains in git history; the exposure is limited to the private cluster network. Revisit if the nodes are ever exposed |
| **D9** | **Closed (artifacts)** — promoted ANE sets regenerated | bf16 read path in both exporters (`93d30b3e`), base 15 + aux 2 models per rank stamped with the promoted digests and distributed; full-model ANE remains blocked by the pre-existing curated-set coverage gap (layer-0 HC-up missing), reproduced identically on Q8 → belongs to M5-4 |
| **D12** | **Closed — fixed, 0 failures** | The two QSA failures were a fixture gap (`0b95f6ee`). The four expert-slab `shortRead(835584)` were test isolation: `LZMESHSelection` defaulted to `~/Downloads/TTDD/lzmesh/rankN` for every package, so parity fixtures attached the production sidecar; the node sidecar is now only eligible for packages under the node root (`6c8e41f3`). The ten GDN-oracle assertions differed by exactly one Float16 ULP, below the flat 0.002 bound, so the comparison is now Float16-step-aware. The full suite then exposed 21 more red tests: 18 journal aborts from a required `TTDD_TEST_ROOT` (now defaults to the temp dir, which uncovered a real defect — a flipped key decoded to a default and re-encoded identically, so `readEnvelope` now requires a byte-exact canonical round trip), two ServeCommand expectations stale after the 256 K context change, and one runner assertion stale after growable KV8. Re-verified on `c949b8d4`: DistributedBackend, DistributedBackendAttention, DistributedObservation, LZMESHSelection, PersistentStateJournal, ServeCommand and DistributedProductionRunner — **70 tests, 0 failures**. No test is skipped. |

## Closed MTP subtasks

| Subtask | Progress | Why |
| --- | ---: | --- |
| M5-3.e — Real K=1 draft/acceptance correctness | **Closed — not pursued** | Warm acceptance 20/42 with exact output; L2 K=1 1.395 tok/s vs K=0 3.433. TT streaming evidence says MTP does not help; dropped by owner direction |
| M5-3.f — K=2–3 lossless acceptance | **Closed — not pursued** | K=2/K=3 preserved exact output but were slower than K=0 (23/79 and 23/118 accepted); dropped with MTP |

## Closed work items

| ID | Task | Progress | Why closed |
| --- | --- | ---: | --- |
| **M6-2** | Eight-node scaling investigation | **0%** | Closed 2026-12-12 by owner direction: study not pursued |

## Retired milestone tables

The milestone framework was retired on 2026-12-12: the tracker now lists open work only. The tables below are the milestone status and completed subtasks as they stood.

### Milestone Progress

| Milestone | Scope | Progress | Current gate |
| --- | --- | ---: | --- |
| **M0 — Foundations** | Core identity and V3 package contracts | **100%** | Done |
| **M1 — Containment & Transport** | Path safety, TB4Net, discovery, physical collectives | **100%** | Done |
| **M2 — Metal Kernels & Reference** | Twelve operators, reference parity, KV8 | **100%** | Done |
| **M3 — Source & V3 Packer** | Source receipt, packing, distribution, functional execution | **100%** | Done; local cleanup owner-managed |
| **M4 — Four-Node Phase A Runtime** | Cache/NVMe/state, layer/full runner, checkpoint/resume | **100%** | Done under Phase A gates |
| **M5 — CLI, Service, ANE, MTP & Release** | OpenAI endpoint, prefetch, MTP, ANE prefill, final 32K gate | **80%** | OpenAI service qualified (chat templates, reasoning split, distributed sampling); pipelined raw-L2 ring shipped (3.190 tok/s, +31.4%); placement decisions approved; prefetch rejected; remaining gaps are GPU/host dispatch and expert I/O. 20 tok/s unachieved |
| **M6 — Post-Release & Scaling** | LAN offload, 8-node study, vision input | **0%** | Planned |

### Task List

Every task ID retains its specification in the [V3 coding blueprint](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-11-29-coding-plan-v3.md).

#### M0 — Core & Package Foundations

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M0-1** | Core identity, ranks, SHA-256, canonical JSON | **100%** | Done (`c355b614`) |
| **M0-2** | `SlicedExpertLayout`, formatVersion 2, validation | **100%** | Done (`e61371b8`) |

#### M1 — Containment, Transport & NVMe Foundations

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M1-1** | Symlink-safe node-root containment | **100%** | Done (`94123afb`) |
| **M1-2** | TB4Net message channel, import, frame contract | **100%** | Done; immutable source/provenance and native targets verified |
| **M1-3** | Uniform bidirectional 2-hop collectives | **100%** | Exact physical outputs and measured ledgers pass |
| **M1-4** | Cold SSD benchmark and hardware evidence | **100%** | Current node-performance report accepted |
| **M1-5** | Fail-closed Thunderbolt interface/topology/peer validation | **100%** | Live `tb4-check` passes on all ranks |

#### M2 — Metal Kernels, Reference & KV8

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M2-1** | Metal context and inline group-64 Q8 GEMV | **100%** | Done (`5a0ac126`) |
| **M2-2** | Fused ten-expert sliced Q4 MoE | **100%** | Done (`5a0ac126`) |
| **M2-3** | GDN/QSA/HC/PLE, unsharded reference, KV8 | **100%** | Exact 5/5 EOS parity; KV8 3/3 on node1 (`7788c4ac`) |

##### M2-3 gate breakdown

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

#### M3 — Verified SSDAI Source & V3 Packer

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M3-1** | Frozen SSDAI receipt and TT reference baseline | **100%** | Done (`c0580f21`) |
| **M3-2** | Deterministic packer, strict loader, distribution, functional verification | **100%** | All 32 base +16 BF16 overlay files verified; real execution and parity pass |

##### M3-2 gate breakdown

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

#### M4 — Four-Node Distributed Runtime & Phase A

| ID | Task | Progress | Status / evidence |
| --- | --- | ---: | --- |
| **M4-1** | Global cache, NVMe, 32K state, checkpoints, telemetry | **100%** | Qualified zero-swap execution and bounded checkpoints |
| **M4-2** | One-layer GDN/QSA/MoE/TB4Net hybrid gate | **100%** | All layers covered by exact EOS parity; loaded timing ledger published |
| **M4-3** | Full 48-layer Phase A, prefill, checkpoint/restore | **100%** | 2.789 tok/s K=0, 3,391 MiB/node, zero swap, live journal resume |

##### M4 gate breakdown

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

#### M5 — CLI, OpenAI Service, ANE Prefill & Phase B

| ID | Task | Progress | Status / remaining gate |
| --- | --- | ---: | --- |
| **M5-1** | Unified CLI, deployment, ledgers, OpenAI endpoint | **100% for service scope** | 41 focused tests and live four-rank completion/failure/recovery pass; final current-main release build remains under M5-3.g |
| **M5-2** | Predictive SSD prefetch | **100% — investigated, rejected** | Same-binary A/B: depth 6 slower in both pairs (mean −0.1076 tok/s). 17,484 predictions produced **0 scheduled reads** because predicted routes are already resident and misses are unpredicted. Demand-only stays |
| **M5-3** | MTP execution and final ≥20 tok/s qualification | **75% — MTP dropped** | K=0 now **3.433 tok/s** on the deployed 2,880-slot L2 release (exact, zero swap). **MTP is dropped**: TT streaming evidence shows no benefit and L2 K=1 measures 1.395 tok/s (20/42) vs 3.433 K=0. The remaining work is the distribution-overhead path in the TT-gap plan |
| **M5-4** | Distributed prefill with exact owner-approved Metal exemptions | **85%** | Four-rank pipeline loads 15/15; all narrow placement decisions approved. Hybrid hot-path correctness, composed GDN/QSA/shared/routed integration, and 32K gates remain open |

##### M5-1 — CLI, deployment, and service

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

##### M5-2 — Predictive prefetch

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-2.a — Predictive prefetch core | **100%** | Synthetic contracts pass |
| M5-2.b — Runner/NVMe wiring | **100%** | Shared production cache wiring exists |
| M5-2.c — Output invariance/memory qualification | **100% — not adopted** | Enabled-prefetch arm preserved exact 64-token output and zero swap; disqualifying factor is speed, not correctness |
| M5-2.d — Paired loaded performance | **100% — rejected** | Both same-binary pairs slower (−0.1486, −0.0666 tok/s); expert load unchanged because 0 of 17,484 predictions were misses |

##### M5-3 — MTP and final qualification

Closed subtasks are archived on [Closed decisions](Closed-Decisions).

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-3.a — Original BF16 source receipt | **100%** | Original hash-bound and unchanged |
| M5-3.b — Overlay format/loader/CLI | **100%** | Strict base-bound format verified |
| M5-3.c — Local overlay generation/equality | **100%** | Four exact overlays generated |
| M5-3.d — Four-node overlay verification | **100%** | BF16 and Q4 artifacts deployed |
| M5-3.g — Sustained ≥20 tok/s release qualification | **0% — unachieved, not ring-bound** | Measured 420.7 ms/token: CB/GPU 165.8 (98.2 GPU + 67.5 host), expert NVMe 84.1, current UDP ring adapter 82.7, other 88.1. Required L2 dual-channel ring does 2-hop at 1-hop speed (~77 tok/s capability). Next: replace UDP adapter with the L2 core, cut GPU/host dispatch, amortize expert I/O. 32K correctness, ≤5,222.4 MiB/node, zero swap remain separately measurable ([cost model](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-04-decode-cost-model.md)) |

##### M5-4 — Required ANE-only prefill

| Subtask | Progress | Required to close |
| --- | ---: | --- |
| M5-4.a — Fixed-shape graph partition/state-flow design | **40%** | Named QSA/GDN/HC/MoE stages exist; complete PLE/streamed-MoE/state-flow coverage |
| M5-4.b — Core ML generation/conversion/runtime | **70%** | Rebuilt four-rank packages load 15/15; HC-MLP-up/router, shared gate/up, and the GDN attention hybrid (ANE hcAttnUp) interception are wired; packed-expert DOWN and nonlinear/state artifacts plus routed gate/up and shared composed hot paths remain |
| M5-4.c — Proven operation placement | **85%** | Eighteen direct linear stages prove ANE `ios16.linear`, including routed gate/up; GDN A/B pass direct numerical and strict loading on every rank. Owner approved all narrow Metal exemptions on 2026-12-04; composed integration and 32K remain open |
| M5-4.d — FP16 parity/determinism/discrete decisions | **65%** | HC/router, shared gate/up, and GDN attention-hybrid tests pass on node4+node1 (two-step parity, fail-closed, no state mutation); HC-down/QSA use owner-approved exact Metal paths; routed/composed parity, distributed traces, and complete decisions remain |
| M5-4.e — Loaded 32K latency/memory | **0%** | All four nodes, zero swap, ≤5,222.4 MiB/node, complete workload |

#### M6 — Post-Release & Cluster Scaling

| ID | Task | Progress | Gate |
| --- | --- | ---: | --- |
| **M6-1** | Dedicated-switch LAN control-plane offload | **0%** | Planned post-release measurement |
| **M6-2** | Eight-node scaling investigation | **0%** | Quantitative go/no-go study |
| **M6-3** | Vision input for Qwen 3.8 Flash Next | **100% for images/PDF/video on the TP serving path** | 75/75 JPEG/PDF/MP4 on the Metal (MPS) tower, GPU/CPU max |diff| 1.08e-05, **372.9 MiB peak** at the 1024-px PDF raster (`TTDD_PDF_PAGE_EDGE`, 512…2048) with video frames decoded at 2x their share of the pixel budget, pinned 333-tensor sidecar (sha256 `6eb9e554…`), four-rank `serve` turns for image/PDF/video with the model identifying the subject, and `ttdd media-check`/`tools/media_matrix.sh` for reproduction. This is a source/candidate qualification; production `bin/ttdd` attestation remains M5-3.g. OpenAI Responses and Anthropic Messages surfaces are implemented (`02e5771a`), with tools accepted but not executed; media turns remain prefill-bound. Remaining follow-ups (not correctness blockers): reference-logit parity against the upstream tower, warm-sidecar/Metal Trace performance, ANE media placement decision, and media on the pipeline (`serve-pipeline`) path. [Qualification](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/main/docs/redesign/2026-12-08-media-input-qualification.md) |
