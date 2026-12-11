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
- **Synchronized global expert cache (`1.31–1.51 GiB/node`):** `~2,035–2,345` global sliced experts cached within the **≤ 5,120 MiB (5,368,709,120 bytes)** zero-swap limit. The `a65d519f` ledger (2.392 warmup-excluded tok/s, 4,070 MiB/node, zero swap, complete 47-step window) is a historical baseline, not the current result; `eba753fa`/`9676ca14` restore exact five-token parity. The current qualified single-stream TP4 result is **11.31–11.37 tok/s** at the `3,392` budget (`4,070` dual-stride slots/node). Final sustained 32K qualification remains open, and the 2.789 tok/s / 3,391 MiB ledger is pre-fix history.

---

## Out of Scope for First Release

Multi-model generalization, audio towers, training, continuous batching, and 262K context are deferred until Qwen 3.8 Flash Next passes all V3 32K correctness, zero-swap memory, and ≥ 20.0 tok/s performance gates. **Vision input is no longer deferred:** images, PDF, and video are implemented and qualified 75/75 on the Metal vision tower.
