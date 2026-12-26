# TTDD Compute-Cache / SQLite Cache Ideas — Engine Audit & Ranked Impact

> **Status: IMPLEMENTED (2026-12-26)** — all nine active cache layers are implemented in commits `91d92845`, `ba5716f2`, `ddfb24e2`, `473efecd` (candidate `mistral-run/ttdd-opt` SHA-256 `b32242514965bad0749f60e4bbab3e54c78c8c9ed7d29d1c16c9e1dd5dcb5e60`) and exposed on the TTDD Monitor **v77** `c` cache hit-rate page (4 nodes × 9 ideas). Keys include token IDs + model/binary/tokenizer/template/engine fingerprint (`TTDD_NANO_QUALITY_LOSS_PCT`, `TTDD_NANO_KV_BITS`, MTP flag, world size, rank). Node-local only. Full report: `docs/redesign/2026-12-26-nine-sqlite-caches-and-monitor-cache-page.md`.
>
> **Qualification snapshot (0%, 8-bit KV, node1–node4):** cold 8,669-token prompt `238.4 s` → warm/persistent restart `18.1 s` with `cached_tokens=8576`; block-trie (4,096-token checkpoint) `41.8 s` with `cached_tokens=4096`; identical short request second hit `0.113 s` (exact response); tool-catalog + XGrammar hits persisted across restart; expert warm-preload `13/1`, expert hotness seed `32,269` hits; quantized trunk cache cut boot `9.62 → 6.59 s` (0%) and `9.83 → 6.60 s` (1%); **0 new swapouts** in final Stage B/final smoke; cache disk `4.18 / 16.00 GiB` per node.
>
> **Disk budget:** each node may use **up to 16 GB of disk space total for the cache (SQLite database + snapshot/blob files combined)**, with a single shared LRU/TTL eviction policy staying within that per-node quota.

## 1. Audit Method & Evidence Base

Reviewed source paths in `Sources/Mistral5Nano/`, `Sources/CLI/`, `Sources/Runtime/` and existing 4-node physical measurements:

- `NanoDistributedBackend` / `NanoMultiSessionEngine` / `NanoDistributedBackend+PrefixCache` — 40-block decode/prefill, TP4 raw-L2 ring, 32 GDP + 8 sparse-MQA blocks, 28 routed MoE blocks, L1/L2 expert caches, prefix snapshots (`pinnedPrefixMilestones = [2_048, 8_576]`, `maxPrefixSnapshots = 8`, in-memory only), 4-session continuous-four.
- `NanoSparseKVStore` — per-slot hot ring (`4,096` owned rows/rank after `295111b8`), `F_NOCACHE` SSD KV rows, replicated 2,048-row buffers, short-context snapshot capture/restore.
- `Mistral5NanoServeCommand` — request path: `encodeMediaAttachments` → `tokenizePrompt` → `XGrammarConstraintEngine.prepare` (lazy, per request) → continuous-four scheduler → live metrics.
- `Mistral5NanoVision.swift`, `PDFPageRenderer`, `VideoFrameSampler` — vision preprocessing and 30-layer tower.
- `NanoTrunkSlab` + `NanoInlineQ8Quantizer` — inline Group-64 Q8 trunk quantization at load for 1–5% tiers.
- Existing measurements:
  - 0% cold decode 256 tokens: **80.24 ms/token** = **~39.66 ms GPU BF16/MXFP4 execution** + **~40.6 ms** of 76 TP4 raw-L2 ring barriers and exposed multi-rank NVMe straggler wait; **6,016 cold SSD slices** touched; L1 holds only **2,184 / 14,336** experts (~15.2%).
  - `D = 4` real multi-session: **~5.5 synchronous cold NVMe reads per MoE block**, **39,319 reads / 256 steps** = **153.6 slices = 125.3 MiB/step/node** from ANS2 NVMe — directly on the physical random-read ceiling.
  - Direct API 0% cold vs warm 10,100-token prompt: `246.94 s` cold → **8,576 cached tokens** + 1,523 prefill `42.23 s`; 4 parallel all restored 8,576, 0 swapouts.
  - Real OpenCode CLI baseline `0%` ×2: S2 shared ~8,662-token system+tools prefix but had only 2,048 cached → **566.3 s** cold prefill (interleaved) vs S1 `3.3 s` cache hit; optimized 8,576 snapshot cut OpenCode prefill to **~4.7–7.5 s**.

## 2. Bottleneck Map — What Is Actually Expensive

| Bottleneck | Engine location / evidence | Why it is repeated | Cacheable? |
|---|---|---|---|
| **Prompt prefill of shared system/tools/agent context** | `NanoDistributedBackend.prefill`, `MistralContinuousFourScheduler` prefill chunks; OpenCode prompt ~8,668 tokens; cold ~180–228 s vs snapshot restore +96-token tail ~5–7 s | Every new session/restart repeats the same long prefix; current snapshots are in RAM only, fixed at 2,048/8,576, max 8, lost on reboot | **Yes — deterministic token-prefix KV state** |
| **Cold MoE expert NVMe reads / straggler wait** | `SynchronizedGlobalExpertCache`, `POSIXExpertVictimCache`, `PredictivePrefetcher`, `NVMeSliceReader`; 6,016 slices / 256 tok, D=4 ~125 MiB/step/node; ~40.6 ms/tok exposed | Long diverse generations and distinct sessions keep pulling cold experts from SSD; L1 covers ~15% experts; skipping prefill also skips prefill expert-cache warming | **Partly — expert warm-up lists/hotness metadata keyed by prefix/model**, not per-token activations |
| **Per-token GPU compute / ring barriers** | `gpu=39.66 ms/tok`, `76` TP4 barriers/token; kernels in `Sources/MetalBackend/Shaders.swift` | Every generated token performs 40 blocks plus MoE GEMVs and SP collectives | **No** (continuous fp activations; not a reusable discrete input) |
| **Vision preprocessing + 30-layer vision tower** | `Mistral5NanoVisionEncoder.encode(image/pdf/video)`: `VisionWeightStore(path:)` opened per call, `VisionImage.decode`/`resizeBicubic`, `PDFPageRenderer`, `VideoFrameSampler`, MPS tower | Same image/PDF page/video frames re-encoded on every request; no media cache | **Yes — media hash + params + vision-model fingerprint → embeddings/patches** |
| **Prompt tokenization / chat-template rendering** | `Mistral5NanoServeCommand.tokenizePrompt` → `Mistral5NanoTokenizer.encodeChat/encode`; called per request and again for prompt-cache breakpoints (`OpenAIServer`/`ProtocolAdapters`) | Same 8.7K-token system+tools prompt retokenized/re-rendered every request | **Yes — small SQLite cache** (CPU-only savings) |
| **XGrammar schema compilation / masks** | `XGrammarConstraintEngine.prepare` per constrained request; compiler already has `cachingEnabled: true, cacheSizeLimit: 64 MiB` inside the process | In-process repeats are already cached by XGrammar; only cold start/restarts/rare schemas pay full compile | **Partly — persistent cache saves restarts/cold schemas; lower priority than assumed** |
| **Inline Q8 trunk quantization at load** | `NanoTrunkSlab` calls `NanoInlineQ8Quantizer.quantizeBF16Matrix` on 1–5% tiers (2,198 MiB → 1,831.6 / 1,250.4 MiB) | Recomputed at every server boot/tier switch (startup only, not per token) | **Yes — pre-quantized slab artifact** |
| **Exact full-request repeats** | URL API / serving layer before model slot | Rare for live OpenCode (temperature 1.0, min_p, changing history/tool results); common for benchmarks/retries/FAQ | **Yes, but narrow opt-in** |
| **Per-token hidden activations / MoE GEMV outputs** | Every decode step | Continuous floats change every token/context; hashing+serialization per layer would cost more than compute | **No — reject** |

## 3. Updated Ranked List (sorted by performance impact)

| Rank | Cache idea | Impact | Effort / risk | What it saves | Storage / notes |
|---:|---|---|---|---|---|
| **1** | **Persistent token-prefix KV snapshot cache** (SQLite index + node-local SSD blobs) | ★★★★★ **Highest** | Medium / moderate | Eliminates repeated 8.6K-token agent-system prefill: **180–228 s → ~5–7 s**; survives restarts/tier reboots (prime ~228 s × 6 tiers); hits every new session sharing prefix | ~22 MiB/rank per 8,576-token snapshot + small index; key = chained token-block hashes + model/binary/KV/quality/MTP/rank fingerprint; verify token IDs + checksum; LRU/TTL within 16 GB |
| **2** | **Block-level prefix trie / multi-checkpoint snapshots** | ★★★★ High | Medium-high / moderate | Longest-common-prefix reuse at ~512–1,024-token block boundaries for variable system/tool catalogs, multi-turn histories, partial prompt reuse | Same blobs/schema as #1; SQLite parent→child hash chain; bounds storage via single 16 GB LRU |
| **3** | **Expert warm-preload metadata per prefix hash** | ★★★★ High (decode preservation) | Low-medium / low | Restores the prefill-loaded topical expert set into L1/L2 when prefill is skipped; protects decode throughput after snapshot restore | Tiny rows: `(prefix_hash, model_fp, layer/block → top expert IDs/frequencies)`; async prefetch only; no correctness risk |
| **4** | **Persistent expert hotness / LRU seed cache** | ★★★ Medium-high | Low / low | Warms L1/L2/L2-victim with measured hot experts after restart/eviction; reduces cold first-request 6,016-slice NVMe demand | SQLite table of expert IDs/frequencies per block, updated from telemetry; prefetch hints only |
| **5** | **Tokenization / chat-template / rendered-prompt cache** | ★★ Low-medium | Low / low | Avoids re-tokenizing/re-rendering the repeated ~8.7K system+tools prompt and breakpoint lookups; cleaner canonical token IDs for prefix keys | Small SQLite rows: `template+tools+messages hash → token_ids / rendered fragments`; CPU-only savings |
| **6** | **XGrammar compiled grammar / mask cache** | ★★ Low-medium | Low-medium / low | Saves cold/restart/rare-schema compilation; **note** `Grammar.Compiler` already caches 64 MiB in-process, so live repeated schemas are partially covered | SQLite BLOB keyed schema hash + tokenizer/model fingerprint; measure actual cold compile time before prioritizing |
| **7** | **Pre-quantized trunk / preprocessing weight cache** | ★★ Low-medium | Medium / low | Cuts 1–5% tier load time by reusing inline Q8-quantized trunk slab; **no per-token speedup** | File/SQLite metadata keyed model package hash + quality profile + binary fingerprint; startup/tier-switch only |
| **8** | **Exact deterministic response cache** | ★★ Low for live agents, high for repeats | Low / medium | Milliseconds instead of minutes for identical `temperature=0`/seeded benchmark, retry, or FAQ requests | Canonical full-request hash (token IDs, tools, sampling, grammar, media hashes, engine fingerprint); protocol-native replay; low hit for OpenCode temp=1 sessions |
| **9** | **Tool-catalog normalization/rendering cache** | ★★ Low | Low / low | Avoids re-normalizing/validating large tool JSON (overlaps #5; OpenCode repeats ~87 tools) | Key = canonical tool schema hash; fold into #5 unless profiling shows tool prep cost |

### Do Later (deferred — not relevant for now)

| Cache idea | Status / reason | Notes |
|---|---|---|
| **Vision embedding + media preprocessing cache** | **Do later — vision is not relevant for now** | Skips `VisionImage` decode/resize, PDF rasterization, video frame sampling, and 30-layer vision tower on repeated media. When revisited: key = `media_sha256 + media pipeline params + vision sidecar hash`; store projected rows/decoded normalized patches; BLOB/file with LRU. |
| **Remote media fetch cache** | **Do later — deferred with vision/media** | Avoids re-downloading repeated HTTP(S) image/PDF/video URLs; key = URL + ETag/Last-Modified + TTL; privacy/size checks. |

### Rejected (not doing)

| Cache idea | Verdict / reason | Notes |
|---|---|---|
| **Semantic / nearest-prompt FAQ cache** | **Rejected** | Only safe for a controlled, approved FAQ corpus; invalid/risky for code/tool agents where similar-looking prompts need different answers. No runtime speed claim for OpenCode. |
| **Per-layer activation / MoE GEMV output cache keyed by input hash** | **Rejected** | Continuous floating-point activations change every token/context; hashing + serialization + SQLite I/O per layer/token costs more than the ~ms/token compute and risks numeric drift. KV/prefix snapshots (#1–#2) are the correct state cache. |

## 4. Why #1–#4 Dominate

The 4×M2 8 GB engine is bounded by two repeating costs:
1. **Prompt prefill** on long repeated agent system/tools prefixes (seconds to minutes per session/restart).
2. **Cold expert NVMe traffic + straggler wait** during decode (roughly half of 0% decode token time, and worse at D=2..4 because unrelated sessions raise the expert union per MoE block).

Persistent prefix snapshots (#1–#2) remove the prefill bottleneck; expert warm lists/hotness (#3–#4) keep the decode bottleneck from getting worse when prefill is skipped. They are complementary: a persistent prefix snapshot without #3/#4 can restore KV state while the expert cache is still cold.

Vision caching is deferred to **Do Later** (vision is not relevant for now), though when media returns it remains the largest *per-hit* compute saver (30-layer tower + preprocessing is far heavier than tokenization/grammar). Tokenization (#5) and XGrammar (#6) are cheap secondary wins; exact response caching (#8) is workload-narrow.

## 5. Audit Notes & Constraints

- **SQLite vs blobs:** use SQLite (WAL, `synchronous=NORMAL`) for indexes/metadata/small blobs; use node-local files + SQLite index for large snapshot blobs (~22 MiB/rank) to avoid multi-GB SQLite WAL/rewrite overhead. Enforce one shared **16 GB/node** quota across both.
- **Fingerprints are mandatory:** model package hash, binary commit, tokenizer/chat-template version, tool-schema hash, `TTDD_NANO_QUALITY_LOSS_PCT`, `TTDD_NANO_KV_BITS`, MTP flag, world size, rank. A 0% snapshot or BF16 KV blob must never be served to a 2% / 4-bit / MTP request.
- **Hit validation:** store token IDs (or verify chained hashes + length) and a checksum; verify before restore; fall back to compute on mismatch/corruption.
- **No ring traffic for cache I/O:** each node restores its own rank-local shard from local SSD; cache writes happen asynchronously off the model loop.
- **Privacy:** prompts/responses/media may contain source code, credentials, or personal data; opt-in/versioned cache with retention/redaction policy.
- **Rejected direction:** hashing continuous per-layer activations or MoE GEMV outputs to SQLite is counterproductive on TTDD’s ~ms/token compute path and risks numeric drift.

## 6. Suggested Implementation Order

1. Persistent KV prefix snapshot cache (#1) — extend existing `NanoPrefixCacheSnapshot` capture/restore with a SQLite index + SSD blobs, plus cache hit/bytes/time-saved live metrics.
2. Block-level prefix trie (#2) — chain snapshots at block hashes for arbitrary longest-prefix matches.
3. Expert warm-preload metadata (#3) + persistent expert hotness (#4) — captured alongside snapshots.
4. Tokenization/template cache (#5), XGrammar persistence (#6), pre-quantized weight cache (#7), tool-catalog render cache (#9).
5. Optional exact response cache (#8) for deterministic/benchmark/FAQ cases.
6. **Deferred (Do Later):** vision embedding/media preprocessing cache and remote media fetch cache (vision not relevant for now).
7. **Rejected:** semantic/nearest-prompt FAQ cache and per-layer activation/MoE GEMV cache.

## 2026-12-26 — prompt/template cache gap closure

Follow-up implemented all prompt-layer gaps identified in the four-layer review:
piecewise tokenization cache (`tokseg-v1` per message/tool/system/user segment), cached
rendered tool instruction block (`toolrender-v1`), chat-template frame/settings token cache,
runtime-measured exact TTDD system-prompt milestone on all ranks, per-prompt exact
end-of-system/tools pinned snapshot capture, honored client prompt-cache breakpoint
positions/TTLs (`applyPromptCacheTTL`/`applyPromptCacheBreakpoints` in Mistral serve),
self-contained snapshot limit raised to 16,384 tokens (override
`TTDD_NANO_MAX_SELF_CONTAINED_TOKENS`), optional dense checkpoint stride
(`TTDD_CACHE_DENSE_BLOCK_TOKENS`, default off), and prompt-layout guidance.
See `docs/redesign/2026-12-26-prompt-template-cache-gaps-closed.md`.

## 2026-12-26 — Mistral 5 Nano cache report closure

Closed the second cache report plus the earlier SQLite/file correctness findings:
cross-rank fail-closed prefix restore agreement; WAL autocheckpoint disabled + passive
checkpoint; async hotness flush and coalesced background metrics writes; POSIX atomic
`O_EXCL` temp + `fsync` + rename blob writes with SHA-256 + 16 KiB padding for streaming
snapshots and startup orphan sweep; enriched `ttdd-cache-v2` fingerprint (rank/world/model
manifest digest/executable tag/tokenizer content digest/template/loss/KV/MTP); optional
resident pinned expert mode (`TTDD_NANO_RESIDENT_EXPERTS=auto|1|0`); hotness-weighted
prewarm extra-slot allocation; self-contained snapshot cap default 16,384 (opt-in up to
131,072) + dense checkpoint env. Audited report items A, C2, D and bug checks 2–5 as already
implemented/correct. See `docs/redesign/2026-12-26-mistral5nano-cache-report-closure.md`.

Follow-up (2026-12-26): added per-layer miss-latency weighted expert prefetch budgets
(`NanoExpertResidency.waitReady` telemetry + `adaptivePrefetchBudget`, used by temporal and
SpecRouter lookahead) and completed the resident pinned expert bypass (fixed physical slots,
direct descriptor offsets for routed decode/prefill/verify, no LRU/Clock-LFU/eviction/NVMe
on the hot path; auto-selects only when physical/available memory and Metal maxBufferLength
exceed local routed+MTP shard + reserves).

## Remaining cache audit findings closed (2026-12-26, commit `2550a4a3`)

Closed all still-valid findings from the cache audit at `85dfb8b1`:

- Deterministic lockstep chunk boundaries (no node-local SSD `contains` in single-stream/scheduler);
  fill fail-closed restore agreement, full snapshot geometry validation, poison-key discard and
  atomic target/slot/MTP reset, contained worker restore errors.
- Engine fingerprint `ttdd-cache-v3` with canonical resolved `NanoQualityLossProfile` (all overrides,
  shard/MTP flags, model manifest, tokenizer, template, binary, rank/world).
- Bounded RAM LRU of metadata-only snapshots (end-of-prompt/cancel/slot-release) while self-contained
  KV stays SSD-only; configured-slot baseline; slot-0 MTP never bare-reset on mismatch.
- Store: transactional replace/stat truth, leak-free blobs, quota counts token IDs + purges expired +
  protects pinned/trunk classes, phantom-row pruning, sliding TTL, persisted `createdAt`, schema
  `user_version=2`, real `actualBytes`, operational/lastError, `F_NOCACHE` reads, coalesced metrics.
- Snapshot codec v3 little-endian arrays + SHA-256; buffered writes; truncated/corrupt bounds.
- `expert_warm` numeric block order, full candidates + L2 restage, honest staged/loaded metrics,
  snapshot-tied TTL and orphan cleanup. Trunk cache `TTDDTRK1` SHA-256 + source file identity key.
- Hotness v2 decayed ratios, token-weighted prefill vs decode, real L1 outcomes, no router-prior
  displacement. Exact-response replay reports zero historical cache-write/read counters; single-flight
  coalescing and `pc=` removal.
- Grammar vocab length-prefix + builder/wire versions + regex NSCache; tool-catalog fail-closed key.
- Monitor v79 (`8312944c05c5ec7c0f488e3c70fea764f0d859bf93c59bcddbd726c95ccab252`) LIVE/DISABLED/STALE
  freshness, custom cache metrics env paths, `actualBytes`, `--view cache` help/error, width fit.
- Full prefix-chained/delta SSD checkpoints beyond the bounded self-contained cap and raw-L2 mask
  broadcast remain documented future work. See
  `docs/redesign/2026-12-26-cache-audit-remaining-fixes.md`.
