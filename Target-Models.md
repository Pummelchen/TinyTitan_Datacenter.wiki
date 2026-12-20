<img src="https://raw.githubusercontent.com/Pummelchen/TinyTitan_Datacenter/main/TinyTitanDatacenter.png" alt="TinyTitan Datacenter" height="34">

# Target Models (Plan V3)

TTDD Plan V3 targets a single flagship model family for its first release: **Qwen 3.8 Flash Next 125B-A6B**, delivered in verified **SSDAI** format from sister project **TT**.

---

## Primary Target: Qwen 3.8 Flash Next 125B-A6B (SSDAI Hybrid)

### Delivered SSDAI Precision Layout (`bits: 4, rest_8bit: true`)

| Tensor Family | Source Precision | Group Size | Notes |
| --- | --- | ---: | --- |
| Routed experts (`switch_mlp.{gate,up,down}_proj`) | **4-bit affine** | 64 | `512` experts/layer × `48` layers, `640` intermediate width (`2,768,896 B` whole) |
| PLE n-gram table (`ngram_table.bin`) | **16-bit FP16** | — | `16` prime-sized heads, `320,001,446 × 160` = `95.37 GiB` total |
| Dense backbone (`GDN`, `QSA`, `HC`, `PLE proj`, `indexer`, `router`, `shared_expert`, `embed_tokens`, `lm_head`) | **8-bit affine** | 64 | Copied directly with zero re-quantization in V3 baseline |
| Norms, `conv1d`, `A_log`, `dt_bias` | **BF16** | — | `linear_attn.norm.weight` verified `BF16 [128]` (per V-head) |
| MTP draft head (`mtp.*`) | BF16, preserved | 31 | Verified source and four base-bound BF16 overlays are deployed. Real GPU K=1 execution and 1.32 GiB Q4 expert overlays exist; Q4 is exonerated. **MTP is dropped** — every measured K=1/K=2/K=3 configuration was slower than K=0 — and the code, overlays, and historical measurements remain. |

### Verified Architecture Geometry

- **Layers:** `48` total (`36` Gated DeltaNet `GDN` + `12` Query-Sparse Attention `QSA` every 4th layer; `PLE` at layer `1`).
- **Hidden / Hyper-Connection width:** `D = 2560`, `HC = 4` streams (`HC_DIM = 10240`), `97` low-rank HC input mixers (`10240 → 320 → 10240`).
- **GDN:** `16` K-heads, `48` V-heads, `DK = DV = 128`, `conv1d` kernel `4`, **per-head `[128]` RMSNorm**.
- **QSA:** `24` query heads, `2` KV heads, `HEAD_DIM = 256` (`N_ROT = 64`), `4` independent indexer heads (`INDEXER_DIM = 128`, `INDEXER_RATIO = 4`, `INDEXER_BUDGET = 2048`).
- **MoE:** `512` routed experts/layer, `top-10`, intermediate width `640` (`10 × 64` groups), `1` shared expert (`640 × 2560`) with scalar sigmoid gate.
- **Vocabulary:** Untied `embed_tokens` and `lm_head` over `248,320` tokens.
- **Initial context:** `32K` tokens (demand-grown KV8 + pooled-only FP16 indexer + sharded FP32 GDN + PLE conv = `0.250 GiB/node`).

### Plan V3 Per-Node Footprint (4× Mac mini M2 8 GB)

- **Disk per node (`41.48 GiB`):** `15.84 GiB` 4-way sliced routed experts (`544`/`816 KiB` 16 KiB-aligned records) + `23.84 GiB` PLE table (4 heads) + `1.79 GiB` dense/embed/LM head.
- **Resident RAM floor (`2.287 GiB`):** `1.637 GiB` weights (`embed_tokens` streamed from SSD) + `0.250 GiB` 32K state + `0.400 GiB` scratch/network/staging.
- **Synchronized global expert cache (`1.31–1.51 GiB/node`):** `~2,035–2,345` global sliced experts cached within the **≤ 5,222.4 MiB (5,476,083,302 bytes)** zero-swap limit. The `a65d519f` ledger (2.392 warmup-excluded tok/s, 4,070 MiB/node, zero swap, complete 47-step window) is a historical baseline, not the current result; `eba753fa` restores exact five-token parity. The current qualified single-stream TP4 result is **11.31–11.37 tok/s** at the `3,392` budget (`4,070` dual-stride slots/node). Final sustained 32K qualification remains open, and the 2.789 tok/s / 3,391 MiB ledger is pre-fix history.

---

## Additional serving target: Mistral 5 Nano (2026-12-19/20)

Mistral 5 Nano is now a second serving target, alongside Qwen 3.8 Flash Next, on the same four-node TP4 ring.

- 95.2B total / 6.7B active; 40 blocks: 32 GDP (rank-3 Householder) and 8 sparseMQA; 28 MoE blocks with 512 experts/top-10 in native MXFP4 records, 4 dense clamped-FFN blocks and 8 no-FFN blocks; 4-stream wide residual; hidden 3072; context 1,048,576.
- Precision: BF16 trunk/KV, FP32 accumulation, native MXFP4 routed experts, no KV quantization; FP16 ring wire.
- Serving: `ttdd serve --engine mistral`; **default is the unified Qwen-residency zero-swap engine (`NanoDistributedBackend`)** (`NanoTrunkSlab` `2,292.5 MiB` `F_NOCACHE` + `SynchronizedGlobalExpertCache` `expertSlab` + `F_NOCACHE` `NVMeSliceReader` + `NanoSparseKVStore` + cross-layer `specRouter` lookahead + 2-wave MXFP4 + 4-token-tiled `B=256` prefill + default-on prefix cache). Opt-in `--mistral-serving parallel-eight` batches up to 8 concurrent requests.
- Verified zero-swap & parity (`8817949b`, `ttdd` `dce6f567…`): **40-block `maxTok0Diff == 0.0`**, **`maxChunkVsSingle == 0.0`**, **`0` bytes** post-init `MTLBuffer` allocation; exact **11,497-token** owner fixture runs at **`24.17 tok/s` (`475.76 s`)** prefill (**4.17×** faster than legacy zero-swap) and **`5.00 tok/s`** decode (`4.87–5.97 tok/s` short-context) with **`0` `vm_stat` `Swapouts` and `0.00 MB` new swap across all four 8 GB nodes** (`node1`–`node4`), including live HTTP serving (`8089`).
- Fixed serving sampling: temperature 1.0, top_p 1.0, min_p 0.005 (executed via a bit-exact `2 KiB` distributed `min_p` ring gather); client overrides ignored and logged.
- Monitor (`v67`, `a46a5940…`): single **`Cost USD`** row switches internally between Qwen 3.8 and Mistral 5 Nano pricing ($0.105 input, $0.300 output, $0.0125 cache read, $0.105 cache write per 1M tokens) based on the active served LLM, with full Nano prefix-cache `Cache Read` / `Cache Write` / `Cache Hit %` reporting; `r` resets rolling usage.

See the [unified Nano engine & Monitor v67 report](https://github.com/Pummelchen/TinyTitan_Datacenter/blob/audit/2026-12-14/docs/redesign/2026-12-20-nano-qwen-engine-unification.md).

## Out of Scope for First Release

Mistral 5 Nano is now an additional serving target with its own integration; general multi-model expansion, audio towers, training, and 262K context remain deferred until Qwen 3.8 Flash Next passes all V3 32K correctness, zero-swap memory, and ≥ 20.0 tok/s performance gates. **Vision input is no longer deferred:** images, PDF, and video are implemented and qualified 75/75 on the Metal vision tower.
